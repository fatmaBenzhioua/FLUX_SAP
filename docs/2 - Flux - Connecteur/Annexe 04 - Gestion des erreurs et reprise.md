---
page_id: "5826084927"
title: Annexe 04 - Gestion des erreurs et reprise
---

[[_TOC_]]

---

# 1. Vue d'ensemble

Cette annexe spécifie la **gestion des erreurs et le mécanisme de reprise standardisés** pour tous les modes d'échange (Fichier, Message, API) entre les connecteurs d'applications et la couche d'échange de données.

Cette spécification est **générique et universelle**, applicable à tous les connecteurs.

!!! info "Périmètre"
    **Scope** : Gestion des erreurs et reprise pour tous les modes d'échange (Fichier, Message, API).

    **Stratégie** : Retry avec backoff exponentiel, isolation des erreurs, traçabilité complète.

---

# 2. Principes généraux

## 2.1 Stratégie de gestion des erreurs

* **Isolation** : Les erreurs sur un segment/fragment/message n'impactent pas les autres
* **Traçabilité** : Toutes les erreurs sont loggées avec contexte complet
* **Reprise** : Mécanisme de reprise automatique avec backoff exponentiel
* **Notification** : Alertes en cas d'échec répété

## 2.2 Types d'erreurs

* **Erreurs temporaires** : Réseau, timeout, indisponibilité temporaire → Retry automatique
* **Erreurs de configuration** : Configuration incorrecte → Erreur permanente, pas de retry
* **Erreurs de données** : Données invalides → Log et continuation si possible
* **Erreurs système** : Panne système → Retry avec backoff

---

# 3. États standardisés

## 3.1 Machine à états

Chaque élément traité (segment, fragment, message, requête) suit une machine à états standardisée :

```mermaid
stateDiagram-v2
    [*] --> PENDING
    PENDING --> IN_PROGRESS
    IN_PROGRESS --> SUCCESS
    IN_PROGRESS --> FAILED
    FAILED --> RETRY
    RETRY --> IN_PROGRESS
    FAILED --> ABANDONED
    SUCCESS --> [*]
```

## 3.2 Description des états

| État | Description | Badge |
|------|-------------|-------|
| `PENDING` | Élément en attente de traitement | ![PENDING][status-grey] |
| `IN_PROGRESS` | Élément en cours de traitement | ![IN PROGRESS][status-blue] |
| `SUCCESS` | Élément traité avec succès | ![DONE][status-green] |
| `FAILED` | Élément en échec (temporaire ou permanent) | ![BLOCKED][status-red] |
| `RETRY` | Élément en attente de nouvelle tentative | ![PENDING][status-yellow] |
| `ABANDONED` | Élément abandonné après épuisement des tentatives | ![BLOCKED][status-red] |

---

# 4. Mécanisme de retry

## 4.1 Stratégie de retry

* **Backoff exponentiel** : Délai entre tentatives augmente exponentiellement
* **Délai initial** : 1 minute (configurable)
* **Facteur d'exponentiation** : 2 (délai double à chaque tentative)
* **Délai maximum** : 1 heure (configurable)
* **Nombre maximum de tentatives** : 5 (configurable par type d'erreur)

## 4.2 Formule de calcul du délai

```
délai = min(délai_initial * (facteur ^ (tentative - 1)), délai_maximum)
```

Exemples :
* Tentative 1 : 1 minute
* Tentative 2 : 2 minutes
* Tentative 3 : 4 minutes
* Tentative 4 : 8 minutes
* Tentative 5 : 16 minutes
* Tentative 6+ : 60 minutes (délai maximum)

## 4.3 Jitter

* **Jitter aléatoire** : Ajout d'un délai aléatoire (±20%) pour éviter les pics de charge
* **Formule** : `délai_final = délai * (1 + random(-0.2, +0.2))`

---

# 5. Gestion des erreurs par mode d'échange

## 5.1 Mode Fichier

### 5.1.1 Phase d'extraction depuis l'application source

**Erreurs possibles** :
* Timeout de connexion
* Erreur HTTP/API (500, 503, 504)
* Erreur d'authentification (401, 403)
* Erreur de données (400)

**Actions** :
* **Erreurs temporaires (500, 503, 504, timeout)** : Retry avec backoff exponentiel
* **Erreurs de données (400)** : Log et arrêt du segment

**Nombre de tentatives** : 5 pour erreurs temporaires

!!! warning "Erreurs permanentes"
    **Erreurs d'authentification (401, 403)** : Erreur permanente, pas de retry. Ces erreurs nécessitent une intervention manuelle pour corriger la configuration d'authentification.

### 5.1.2 Phase de génération CSV

**Erreurs possibles** :
* Erreur d'encodage
* Erreur de formatage
* Erreur d'écriture disque

**Actions** :
* **Erreurs d'encodage/formatage** : Erreur permanente, pas de retry
* **Erreurs d'écriture disque** : Retry avec backoff (3 tentatives)

### 5.1.3 Phase de compression

**Erreurs possibles** :
* Erreur de compression
* Espace disque insuffisant

**Actions** :
* **Erreur de compression** : Retry avec backoff (3 tentatives)
* **Espace disque insuffisant** : Erreur permanente, notification immédiate

### 5.1.4 Phase de génération de manifeste

**Erreurs possibles** :
* Erreur de calcul de checksum
* Erreur d'écriture JSON

**Actions** :
* **Erreur de checksum** : Retry avec backoff (3 tentatives)
* **Erreur d'écriture JSON** : Retry avec backoff (3 tentatives)

### 5.1.5 Phase de transfert MFT

**Erreurs possibles** :
* Échec de connexion SFTP
* Timeout de transfert
* Erreur d'authentification

**Actions** :
* **Erreurs temporaires** : Retry avec backoff exponentiel (5 tentatives)
* **Erreurs d'authentification** : Erreur permanente, pas de retry

## 5.2 Mode Message

### 5.2.1 Production de messages

**Erreurs possibles** :
* Échec de connexion au broker MOM
* Timeout de publication
* Erreur d'authentification
* Quota dépassé

**Actions** :
* **Erreurs temporaires** : Retry avec backoff exponentiel (5 tentatives)
* **Erreurs d'authentification** : Erreur permanente, pas de retry
* **Quota dépassé** : Retry avec délai plus long

### 5.2.2 Consommation de messages

**Erreurs possibles** :
* Échec de connexion au broker MOM
* Timeout de consommation
* Erreur de désérialisation
* Erreur de traitement

**Actions** :
* **Erreurs temporaires** : Retry avec backoff exponentiel
* **Erreurs de désérialisation** : Message vers DLQ (Dead Letter Queue)
* **Erreurs de traitement** : Retry selon configuration

## 5.3 Mode API

### 5.3.1 Appels API sortants

**Erreurs possibles** :
* Timeout de connexion
* Erreur HTTP (500, 503, 504)
* Erreur d'authentification (401, 403)
* Rate limit (429)

**Actions** :
* **Erreurs temporaires (500, 503, 504, timeout)** : Retry avec backoff exponentiel
* **Erreurs d'authentification (401, 403)** : Erreur permanente, pas de retry
* **Rate limit (429)** : Retry avec délai respectant le header `Retry-After`

---

# 6. Gestion du watermark en cas d'erreur (Mode Fichier INCREMENTAL)

## 6.1 Principe

* **Watermark non mis à jour en cas d'échec** : Permet la reprise sans perte de données
* **Watermark mis à jour uniquement après succès complet** : Tous les fragments du segment doivent être transférés avec succès

## 6.2 Cas d'échec partiel

* **Échec sur un fragment** : Le segment reste en état FAILED, watermark non mis à jour
* **Reprise** : Lors de la reprise, seuls les fragments non transférés sont retraités
* **Watermark** : Mis à jour uniquement après succès complet de tous les fragments

---

# 7. API de reprise manuelle

## 7.1 Endpoint de reprise (Mode Fichier)

**Endpoint** : `POST /api/v1/file-export/{jobId}/retry`

**Paramètres** :
* `jobId` : Identifiant du job en échec
* `segmentIds` (optionnel) : Liste des segments à reprendre (si omis, tous les segments en échec)

**Réponse** :
```json
{
  "jobId": "JOB-12345-67890",
  "status": "RETRY_SCHEDULED",
  "segments": ["1001", "1002"],
  "estimatedRetryTime": "2025-09-25T13:00:00Z",
  "message": "Reprise programmée pour 2 segments"
}
```

## 7.2 Endpoint de réinitialisation

**Endpoint** : `POST /api/v1/{mode}/{jobId}/reset`

**Action** : Réinitialise le job et tous ses éléments à l'état PENDING

**Utilisation** : En cas d'erreur de configuration nécessitant un redémarrage complet

---

# 8. Notifications et alertes

## 8.1 Niveaux d'alerte

* **Warning** : Erreur temporaire, retry en cours
* **Error** : Échec après épuisement des tentatives
* **Critical** : Erreur système ou configuration

## 8.2 Canaux de notification

* **Logs** : Toutes les erreurs sont loggées avec niveau approprié
* **Monitoring** : Métriques envoyées à Dynatrace (voir `Annexe 06 - Monitoring Dynatrace.md`)
* **Alertes** : Notifications via email/API en cas d'erreur critique

---

# 9. Configuration

## 9.1 Paramètres configurables

| Paramètre | Valeur par défaut | Description |
|-----------|-------------------|-------------|
| `retry.initial_delay` | 60s | Délai initial avant première tentative |
| `retry.max_delay` | 3600s | Délai maximum entre tentatives |
| `retry.exponent` | 2 | Facteur d'exponentiation |
| `retry.max_attempts` | 5 | Nombre maximum de tentatives |
| `retry.jitter` | 0.2 | Facteur de jitter (±20%) |

## 9.2 Configuration par type d'erreur

Chaque type d'erreur peut avoir sa propre configuration de retry :
* **Erreurs réseau** : 5 tentatives, délai initial 30s
* **Erreurs disque** : 3 tentatives, délai initial 10s
* **Erreurs MFT** : 5 tentatives, délai initial 60s
* **Erreurs MOM** : 5 tentatives, délai initial 30s
* **Erreurs API** : 5 tentatives, délai initial 30s

---

# 10. Références

* **Vue d'ensemble** : `1 - Vue d'ensemble des modes d'échange.md`
* **Mode fichier - Export** : `2.1 - Mode fichier - Application vers fichier.md`
* **Mode fichier - Import** : `2.2 - Mode fichier - fichier vers Application.md`
* **Mode MOM - Production** : `3.1 - Mode MOM - Application vers MOM.md`
* **Mode MOM - Consommation** : `3.2 - Mode MOM - MOM vers Application.md`
* **Monitoring Dynatrace** : `Annexe 06 - Monitoring Dynatrace.md`

