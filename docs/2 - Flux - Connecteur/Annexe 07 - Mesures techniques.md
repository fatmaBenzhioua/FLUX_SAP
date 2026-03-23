---
page_id: "5826412642"
title: Annexe 07 - Mesures techniques
---

[[_TOC_]]

---

# 1. Vue d'ensemble

Cette annexe spécifie les **mesures techniques standardisées** applicables aux connecteurs d'applications pour garantir la fiabilité, la sécurité, la traçabilité et la supervision des échanges de données.

Cette spécification est **générique et universelle**, applicable à tous les connecteurs et tous les modes d'échange (Fichier, Message, API).

!!! info "Périmètre"
    **Scope** : 16 mesures techniques standardisées couvrant fiabilité, sécurité, traçabilité et supervision.

    **Applicabilité** : Tous les connecteurs, tous les modes d'échange (Fichier, Message, API).

---

# 2. Référentiel des mesures techniques

## 2.1 Tableau récapitulatif

| Besoin fonctionnel | Obligatoire | Description de la capacité | Implémentation |
|-------------------|-------------|----------------------------|----------------|
| **Historique** | Oui | Permet de conserver les messages échangés entre les systèmes | Archivage des fichiers, messages, logs |
| **ID de corrélation** | Oui | Permet de suivre le message dans les logs et de le retrouver plus facilement | `Correlation-ID` dans headers MOM, logs |
| **Validation d'émetteur** | Oui | Permet de vérifier que le message provient bien du système source autorisé | Vérification `Source-System`, authentification |
| **Reprise automatique** | Oui | Reprise automatique des échanges échoués, alerte en cas de saturation | Retry avec backoff exponentiel, DLQ |
| **Idempotence** | Oui | Capacité de recevoir plusieurs fois le même message sans générer d'erreur | Détection des doublons via `Message-ID` |
| **Cryptage** | Oui | Permet de garantir la confidentialité du message | Chiffrement TLS/SSL en transit, AES-256-GCM au repos |
| **Signature** | Optionnel | Permet de vérifier l'intégrité du message à la réception | Signature numérique du manifest, messages |
| **Authentification émetteur** | Oui | Permet de vérifier l'identité de l'émetteur du message | OAuth2, API Key, certificats, PKI |
| **Compression** | Optionnel | Permet de réduire la taille du message et de l'optimiser pour le transport | Compression gzip pour fichiers |
| **Sauvegarde Source** | Oui | Permet de conserver une copie du message dans le système source | Archivage côté connecteur (rétention 7 jours) |
| **Sauvegarde Destination** | Oui | Permet de conserver une copie du message dans le système destination | Archivage après transfert réussi |
| **Supervision: logs** | Oui | Permet de conserver les logs du flux | Logging structuré avec Correlation-ID |
| **Supervision: monitoring** | Oui | Permet de surveiller le flux | Dynatrace OneAgent, métriques custom |
| **Supervision: alertes** | Oui | Permet de recevoir des alertes en cas de problème | Alertes Dynatrace configurées |
| **Supervision: e2e** | Oui | Permet de suivre le flux de bout en bout | Traces distribuées avec Correlation-ID |
| **Supervision: métier** | Optionnel | Permet de suivre un processus métier au travers de plusieurs flux | Métriques business, corrélation métier |

---

# 3. Description détaillée des mesures

## 3.1 Historique

**Description** : Conservation des messages et fichiers échangés pour audit et reprise.

**Implémentation** :
* **Mode Fichier** : Archivage des fichiers dans `/archive` avec rétention de 7 jours
* **Mode Message** : Conservation des messages dans Dead Letter Queue (DLQ) en cas d'échec
* **Mode API** : Logging des requêtes/réponses avec payload (si non sensible)

**Références** :
* `2.1 - Mode fichier - Application vers fichier.md` : Section archivage
* `Annexe 04 - Gestion des erreurs et reprise.md` : Section DLQ

---

## 3.2 ID de corrélation

**Description** : Identifiant unique permettant de suivre un échange de bout en bout dans les logs et systèmes.

**Implémentation** :
* **Mode Message** : Champ `Correlation-ID` dans les headers MOM (obligatoire)
* **Mode Fichier** : `Correlation-ID` dans le manifest JSON
* **Mode API** : `Correlation-ID` dans les headers HTTP
* **Logs** : Tous les logs incluent le `Correlation-ID` pour corrélation

**Utilisation** :
* Traçabilité end-to-end d'un échange
* Association des accusés de réception aux requêtes
* Corrélation dans les traces distribuées Dynatrace

**Références** :
* `Annexe 01 - Format messages MOM.md` : Section Correlation-ID
* `Annexe 06 - Monitoring Dynatrace.md` : Section traces distribuées

---

## 3.3 Validation d'émetteur

**Description** : Vérification que le message/fichier provient bien du système source autorisé.

**Implémentation** :
* **Vérification `Source-System`** : Validation que le `Source-System` dans les headers/manifest correspond à une application autorisée
* **Authentification** : Authentification de l'émetteur via OAuth2, API Key, certificats
* **Autorisation** : Vérification des permissions via RBAC

**Références** :
* `Annexe 05 - Sécurité.md` : Sections authentification et autorisation

---

## 3.4 Reprise automatique

**Description** : Reprise automatique des échanges échoués avec gestion des alertes en cas de saturation.

**Implémentation** :
* **Retry avec backoff exponentiel** : Délai initial 1 min, facteur 2, max 5 tentatives
* **Dead Letter Queue (DLQ)** : Stockage des messages en échec permanent
* **Alertes** : Notification en cas d'épuisement des tentatives ou saturation

**Références** :
* `Annexe 04 - Gestion des erreurs et reprise.md` : Sections retry et DLQ

---

## 3.5 Idempotence

**Description** : Capacité de recevoir plusieurs fois le même message sans générer d'erreur ni duplication de données.

**Implémentation** :
* **Détection des doublons** : Utilisation du `Message-ID` pour identifier les messages déjà traités
* **Stockage des Message-ID traités** : Conservation temporaire des Message-ID traités (TTL configurable)
* **Vérification avant traitement** : Vérification de l'existence du Message-ID avant traitement

**Modes d'échange** :
* **Mode Message** : Détection via `Message-ID` dans headers MOM
* **Mode Fichier** : Détection via `bundleId` dans manifest
* **Mode API** : Détection via `Request-ID` dans headers HTTP

**Références** :
* `Annexe 01 - Format messages MOM.md` : Section Message-ID
* `Annexe 03 - Format manifest.json.md` : Section bundleId

---

## 3.6 Cryptage

**Description** : Chiffrement des données pour garantir la confidentialité.

**Implémentation** :
* **Chiffrement en transit** : TLS/SSL pour toutes les communications (HTTPS, SFTP, MOM)
* **Chiffrement au repos** : AES-256-GCM optionnel pour fichiers sensibles
* **Chiffrement du manifest** : Optionnel pour protéger les métadonnées sensibles

**Références** :
* `Annexe 05 - Sécurité.md` : Section chiffrement

---

## 3.7 Signature

**Description** : Signature numérique pour vérifier l'intégrité et l'authenticité des messages/fichiers.

**Implémentation** :
* **Signature du manifest** : Champ `manifestSignature` dans le manifest JSON (optionnel)
* **Signature des messages MOM** : Signature optionnelle dans les headers
* **Vérification** : Vérification de la signature à la réception

**Références** :
* `Annexe 03 - Format manifest.json.md` : Section sécurité du manifest
* `Annexe 05 - Sécurité.md` : Section intégrité

---

## 3.8 Authentification émetteur

**Description** : Vérification de l'identité de l'émetteur du message.

**Implémentation** :
* **OAuth2** : Tokens d'accès pour authentification API REST
* **API Key** : Clés API pour authentification simple
* **Certificats** : Certificats client pour authentification mutuelle (PKI)
* **JWT** : Tokens JWT pour authentification stateless

**Références** :
* `Annexe 05 - Sécurité.md` : Sections authentification et PKI

---

## 3.9 Compression

**Description** : Compression des données pour réduire la taille et optimiser le transport.

**Implémentation** :
* **Mode Fichier** : Compression gzip des fichiers CSV (`.csv.gz`)
* **Mode Message** : Compression optionnelle des payloads volumineux
* **Ratio de compression** : Suivi via métriques (`file.compression.ratio`)

**Références** :
* `2.1 - Mode fichier - Application vers fichier.md` : Section compression
* `Annexe 06 - Monitoring Dynatrace.md` : Métriques de compression

---

## 3.10 Sauvegarde Source

**Description** : Conservation d'une copie du message/fichier dans le système source (connecteur).

**Implémentation** :
* **Archivage local** : Fichiers archivés dans `/archive` avec rétention de 7 jours
* **Messages** : Conservation dans DLQ en cas d'échec
* **Logs** : Conservation des logs avec rétention configurable

**Références** :
* `2.1 - Mode fichier - Application vers fichier.md` : Section archivage

---

## 3.11 Sauvegarde Destination

**Description** : Conservation d'une copie du message/fichier dans le système destination.

**Implémentation** :
* **Mode Fichier** : Fichiers transférés vers MFT puis vers la couche d'échange de données
* **Mode Message** : Messages consommés depuis MOM et traités
* **Mode API** : Réponses conservées dans les logs

**Note** : La sauvegarde destination est gérée par le système destination, pas par le connecteur.

---

## 3.12 Supervision: logs

**Description** : Conservation des logs du flux pour audit et diagnostic.

**Implémentation** :
* **Logging structuré** : Logs au format JSON avec métadonnées (Correlation-ID, fluxId, segmentId, etc.)
* **Niveaux de log** : DEBUG, INFO, WARNING, ERROR, CRITICAL
* **Rétention** : Rétention configurable (par défaut 30 jours)
* **Corrélation** : Utilisation du Correlation-ID pour corréler les logs

**Références** :
* `Annexe 06 - Monitoring Dynatrace.md` : Section logging

---

## 3.13 Supervision: monitoring

**Description** : Surveillance du flux en temps réel pour détecter les problèmes.

**Implémentation** :
* **Dynatrace OneAgent** : Intégration automatique pour le backend
* **Métriques custom** : Métriques applicatives standardisées
* **Dashboards** : Dashboards Dynatrace pour visualisation

**Références** :
* `Annexe 06 - Monitoring Dynatrace.md` : Sections métriques et dashboards

---

## 3.14 Supervision: alertes

**Description** : Réception d'alertes en cas de problème détecté.

**Implémentation** :
* **Alertes Dynatrace** : Configuration d'alertes sur seuils (taux d'erreur, latence, etc.)
* **Canaux de notification** : Email, Slack, PagerDuty, etc.
* **Niveaux d'alerte** : WARNING, ERROR, CRITICAL

**Références** :
* `Annexe 06 - Monitoring Dynatrace.md` : Section alertes

---

## 3.15 Supervision: e2e (end-to-end)

**Description** : Suivi du flux de bout en bout pour traçabilité complète.

**Implémentation** :
* **Traces distribuées** : Utilisation du Correlation-ID pour corréler les traces
* **Spans** : Traçage de chaque opération (extraction, génération CSV, transfert, etc.)
* **Dynatrace** : Visualisation des traces end-to-end dans Dynatrace

**Références** :
* `Annexe 06 - Monitoring Dynatrace.md` : Section traces distribuées

---

## 3.16 Supervision: métier

**Description** : Suivi d'un processus métier au travers de plusieurs flux.

**Implémentation** :
* **Métriques business** : Métriques spécifiques métier (ex. `business.orders.exported`)
* **Corrélation métier** : Utilisation d'identifiants métier pour corréler les flux
* **Dashboards métier** : Dashboards dédiés aux processus métier

**Références** :
* `Annexe 06 - Monitoring Dynatrace.md` : Section métriques business

---

# 4. Matrice d'application par mode d'échange

| Mesure technique | Mode Fichier | Mode Message | Mode API |
|------------------|--------------|--------------|----------|
| Historique | ![DONE][status-green] Archivage fichiers | ![DONE][status-green] DLQ | ![DONE][status-green] Logs |
| ID de corrélation | ![DONE][status-green] Manifest | ![DONE][status-green] Headers MOM | ![DONE][status-green] Headers HTTP |
| Validation d'émetteur | ![DONE][status-green] Manifest | ![DONE][status-green] Headers MOM | ![DONE][status-green] Authentification |
| Reprise automatique | ![DONE][status-green] Retry segments | ![DONE][status-green] Retry messages | ![DONE][status-green] Retry requêtes |
| Idempotence | ![DONE][status-green] bundleId | ![DONE][status-green] Message-ID | ![DONE][status-green] Request-ID |
| Cryptage | ![DONE][status-green] TLS/SSL | ![DONE][status-green] TLS/SSL | ![DONE][status-green] TLS/SSL |
| Signature | ![DONE][status-green] Manifest (optionnel) | ![DONE][status-green] Headers (optionnel) | ![DONE][status-green] Headers (optionnel) |
| Authentification émetteur | ![DONE][status-green] MFT credentials | ![DONE][status-green] MOM credentials | ![DONE][status-green] OAuth2/API Key |
| Compression | ![DONE][status-green] gzip | ![PENDING][status-yellow] Optionnel | ![N/A][status-red] Non applicable |
| Sauvegarde Source | ![DONE][status-green] Archive 7j | ![DONE][status-green] DLQ | ![DONE][status-green] Logs |
| Sauvegarde Destination | ![PENDING][status-yellow] Géré par destination | ![PENDING][status-yellow] Géré par destination | ![PENDING][status-yellow] Géré par destination |
| Supervision: logs | ![DONE][status-green] Logs structurés | ![DONE][status-green] Logs structurés | ![DONE][status-green] Logs structurés |
| Supervision: monitoring | ![DONE][status-green] Dynatrace | ![DONE][status-green] Dynatrace | ![DONE][status-green] Dynatrace |
| Supervision: alertes | ![DONE][status-green] Dynatrace | ![DONE][status-green] Dynatrace | ![DONE][status-green] Dynatrace |
| Supervision: e2e | ![DONE][status-green] Traces | ![DONE][status-green] Traces | ![DONE][status-green] Traces |
| Supervision: métier | ![DONE][status-green] Métriques business | ![DONE][status-green] Métriques business | ![DONE][status-green] Métriques business |

**Légende** :
* ![DONE][status-green] : Implémenté
* ![PENDING][status-yellow] : Optionnel ou géré par un autre système
* ![N/A][status-red] : Non applicable

---

# 5. Configuration

## 5.1 Paramètres configurables

| Paramètre | Valeur par défaut | Description |
|-----------|-------------------|-------------|
| `history.retention.days` | 7 | Rétention des fichiers archivés (jours) |
| `idempotence.message_id.ttl` | 24h | Durée de conservation des Message-ID traités |
| `compression.enabled` | true | Activation de la compression gzip |
| `signature.enabled` | false | Activation de la signature numérique |
| `supervision.logs.retention.days` | 30 | Rétention des logs (jours) |

---

# 6. Références

## 6.1 Documents principaux

* **Vue d'ensemble** : `1 - Vue d'ensemble des modes d'échange.md`
* **Mode Fichier** : `2.1 - Mode fichier - Application vers fichier.md`, `2.2 - Mode fichier - fichier vers Application.md`
* **Mode Message** : `3.1 - Mode MOM - Application vers MOM.md`, `3.2 - Mode MOM - MOM vers Application.md`

## 6.2 Annexes techniques

* **Format messages MOM** : `Annexe 01 - Format messages MOM.md`
* **Format manifest.json** : `Annexe 03 - Format manifest.json.md`
* **Gestion des erreurs et reprise** : `Annexe 04 - Gestion des erreurs et reprise.md`
* **Sécurité** : `Annexe 05 - Sécurité.md`
* **Monitoring Dynatrace** : `Annexe 06 - Monitoring Dynatrace.md`
* **Correspondance DICP → Mesures techniques** : `Annexe 08 - Correspondance DICP Mesures techniques.md`

