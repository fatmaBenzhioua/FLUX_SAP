---
page_id: "5825036481"
title: Annexe 09 - Utilisation MFT GoAnywhere avec le mode fichier
---

[[_TOC_]]

---

# 1. Vue d'ensemble

Cette annexe spécifie la **configuration et l'utilisation de MFT GoAnywhere** pour les transferts de fichiers dans les modes **2.1 (Application → Fichier)** et **2.2 (Fichier → Application)**.

**MFT GoAnywhere** est la solution de Managed File Transfer utilisée pour sécuriser et orchestrer les transferts de fichiers entre les connecteurs d'applications et la couche d'échange de données.

!!! info "Périmètre"
    **Protocole** : SFTP (Secure File Transfer Protocol)

    **Modes de livraison** :
    - **Fichiers séparés** : MFT détecte le `.manifest.json`, lit la liste et transfère chaque fichier (manifest en dernier)
    - **ZIP unique** : MFT transfère le ZIP comme fichier binaire (sans extraction ni vérification du contenu)

    **Gestion des erreurs** : Retry automatique avec backoff exponentiel.

---

# 2. Architecture et flux

## 2.1 Architecture globale

```mermaid
graph TD
    A["Application Source
    SAP, Reflex, etc."] --> B["Connecteur
    Génération CSV + manifest"]
    B -->|SFTP| C["MFT GoAnywhere
    Détection manifest + Transfert bundle"]
    C -->|SFTP| D["Destination
    Boomi, DataStage"]
```

## 2.2 Flux de données

**Mode 2.1 - Application → Fichier (Export)** :
1. Connecteur génère les fichiers CSV + manifest et les dépose dans `/outbox`
2. MFT détecte le manifest (fichiers séparés) ou le ZIP
3. MFT transfère le bundle vers la destination
4. Archivage après transfert réussi

**Mode 2.2 - Fichier → Application (Import)** :
1. MFT transfère les fichiers depuis la source vers `/inbox` du connecteur
2. Connecteur détecte le manifest et traite le bundle
3. Archivage après traitement réussi

---

# 3. Configuration MFT GoAnywhere - Mode 2.1 (Application → Fichier)

## 3.1 Surveillance du répertoire source

**Répertoire à surveiller** : `/var/data/exports/<flux>/<segment>/outbox/`

**Configuration du monitor** :
* **Type** : File System Monitor (SFTP)
* **Fréquence de polling** : 60 secondes (configurable)
* **Pattern de détection** : 
  * **Mode fichiers séparés** : `*.manifest.json`
  * **Mode ZIP** : `*.zip` ou `*_bundle.zip`
* **Critère de stabilité** : Fichier non modifié depuis 60 secondes minimum

## 3.2 Détection selon le mode de livraison

### 3.2.1 Mode fichiers séparés

**Règle de détection** :
* MFT surveille uniquement les fichiers avec le suffixe `.manifest.json`
* Le manifest est le dernier fichier généré (renommé en dernier par le connecteur)
* Vérification que le fichier est stable (mtime > 60s) avant traitement

**Exemple de configuration de détection** :
```
Monitor Type: SFTP File Monitor
Source Directory: /var/data/exports/SALES_ORDER/CompanyCodeFR/outbox/
File Pattern: *.manifest.json
Stability Check: Enabled (60 seconds)
Recursive: No
```

### 3.2.2 Mode ZIP unique

**Règle de détection** :
* MFT surveille les fichiers avec l'extension `.zip`
* MFT détecte le ZIP comme n'importe quel fichier binaire
* Vérification que le fichier est stable (mtime > 60s) avant traitement

!!! warning "Important"
    MFT ne s'occupe pas du contenu du ZIP, il le transfère tel quel.

**Exemple de configuration de détection** :
```
Monitor Type: SFTP File Monitor
Source Directory: /var/data/exports/SALES_ORDER/CompanyCodeFR/outbox/
File Pattern: *_bundle.zip
Stability Check: Enabled (60 seconds)
Recursive: No
```

## 3.3 Lecture du manifest (Mode fichiers séparés uniquement)

**Processus** (uniquement pour le mode fichiers séparés) :
1. MFT détecte le fichier `.manifest.json`
2. MFT lit et parse le fichier JSON
3. MFT extrait la liste des fichiers depuis `manifest.files[]`
4. MFT vérifie la présence de tous les fichiers listés dans le répertoire

**Note** : En mode ZIP, MFT ne lit pas le manifest. Le ZIP est transféré tel quel sans extraction ni vérification du contenu.

**Structure attendue du manifest** :

<details markdown="1">
<summary>Structure attendue du manifest JSON</summary>

```json
{
  "schemaVersion": "v1.0",
  "bundleId": "BUNDLE-20250925-120000-SALES_ORDER",
  "fluxId": "SALES_ORDER",
  "files": [
    {
      "fileName": "SalesOrder_CompanyCodeFR_20250925T120000Z_part0001_rows500000.csv.gz",
      "fileSize": 45678901,
      "md5": "c4ca4238a0b923820dcc509a6f75849b",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855"
    },
    {
      "fileName": "SalesOrder_CompanyCodeFR_20250925T120000Z_part0002_rows500000.csv.gz",
      "fileSize": 45234567,
      "md5": "d5e8a8b9c0d1e2f3a4b5c6d7e8f9a0b1",
      "sha256": "f4c1d2e3f4a5b6c7d8e9f0a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1"
    }
  ],
  "manifestChecksum": "b7c8d9e0f1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9"
}
```

</details>

## 3.4 Ordre de transfert

### 3.4.1 Mode fichiers séparés

**Règle importante** : Le manifest doit être transféré **en dernier** pour garantir que tous les fichiers de données sont disponibles côté destination avant le traitement.

**Processus de transfert** :
1. MFT détecte le fichier `.manifest.json`
2. MFT lit et parse le manifest, puis extrait la liste des fichiers depuis `manifest.files[]`
3. Pour chaque fichier dans `manifest.files[]` :
   - Vérification de la présence du fichier
   - Transfert du fichier de données vers la destination
   - Vérification du checksum (optionnel, recommandé)
4. Transfert du manifest en dernier
5. Notification de complétude et archivage (optionnel)

### 3.4.2 Mode ZIP unique

**Processus de transfert** :
1. MFT détecte le fichier ZIP
2. MFT transfère le ZIP tel quel vers la destination (transfert binaire)
3. **MFT ne s'occupe pas du contenu du ZIP** : pas d'extraction, pas de vérification du manifest, pas de validation
4. Notification de complétude et archivage (optionnel)

!!! warning "Important"
    En mode ZIP, MFT traite le ZIP comme un fichier binaire standard. La validation du contenu (manifest, fichiers, checksums) est effectuée côté destination après réception et extraction du ZIP.

## 3.6 Configuration de la destination

**Paramètres de transfert** :
* **Protocole** : SFTP
* **Serveur destination** : Boomi, DataStage PX, ou autre système
* **Répertoire destination** : Configuré selon le flux
* **Authentification** : Clés SSH ou certificats (voir `Annexe 05 - Sécurité.md`)

**Exemple de configuration** :
```
Destination Type: SFTP
Host: datahub.example.com
Port: 22
Directory: /incoming/SALES_ORDER/
Authentication: SSH Key
Username: mft_user
```

---

# 4. Configuration MFT GoAnywhere - Mode 2.2 (Fichier → Application)

## 4.1 Transfert vers le connecteur

**Répertoire destination** : `/var/data/imports/<flux>/inbox/`

**Processus** :
1. MFT reçoit les fichiers depuis la source (Boomi, DataStage, etc.)
2. MFT transfère les fichiers vers `/inbox` du connecteur
3. Le manifest doit être transféré en dernier
4. Le connecteur détecte le manifest et traite le bundle

## 4.2 Ordre de transfert (Mode 2.2)

**Règle** : Le manifest doit être transféré **en dernier** pour que le connecteur détecte un bundle complet.

**Processus** :
1. MFT transfère tous les fichiers de données vers `/inbox`
2. MFT transfère le manifest en dernier
3. Le connecteur détecte le manifest (dernier fichier)
4. Le connecteur lit le manifest et valide la présence de tous les fichiers
5. Le connecteur traite le bundle

## 4.3 Configuration du transfert entrant

**Source** : Système externe (Boomi, DataStage, etc.)

**Destination** : Connecteur `/inbox`

**Exemple de configuration** :
```
Source Type: SFTP
Source Host: boomi.example.com
Source Directory: /outgoing/SALES_ORDER/
File Pattern: *.csv.gz, *.manifest.json
Destination Type: SFTP
Destination Host: connector.example.com
Destination Directory: /var/data/imports/SALES_ORDER/inbox/
Transfer Order: Data files first, manifest last
```

---

# 5. Workflow Mode 2.2 (Fichier → Application)

**Processus** :
1. MFT reçoit les fichiers depuis la source (Boomi, DataStage, etc.)
2. MFT transfère tous les fichiers de données vers `/inbox` du connecteur
3. MFT transfère le manifest en dernier
4. Le connecteur détecte le manifest et traite le bundle

---

# 6. Gestion des erreurs

## 6.1 Erreurs de détection

**Erreur** : Manifest détecté mais fichiers manquants

**Action** :
* MFT attend un délai configurable (ex. 5 minutes)
* Si fichiers toujours manquants après délai : notification d'erreur
* Log de l'erreur avec détails

**Configuration** :
```
Error Handling:
  Missing Files Timeout: 5 minutes
  Retry Count: 0 (pas de retry pour fichiers manquants)
  Notification: Enabled
```

## 6.2 Erreurs de transfert

**Erreur** : Échec de transfert d'un fichier

**Action** :
* Retry automatique avec backoff exponentiel (voir `Annexe 04 - Gestion des erreurs et reprise.md`)
* Nombre maximum de tentatives : 5 (configurable)
* Si échec après toutes les tentatives : notification et log

**Configuration** :
```
Retry Policy:
  Max Attempts: 5
  Initial Delay: 1 minute
  Backoff Factor: 2
  Max Delay: 60 minutes
```

## 6.3 Erreurs de checksum

**Erreur** : Checksum du fichier ne correspond pas au manifest

**Action** :
* Rejet du fichier
* Notification d'erreur
* Log détaillé avec checksums attendu vs calculé

**Note** : La vérification de checksum est optionnelle mais fortement recommandée pour garantir l'intégrité.

## 6.4 Gestion de l'ordre de transfert

**Erreur** : Manifest transféré avant les fichiers de données

**Prévention** :
* Configuration stricte de l'ordre dans le workflow MFT
* Vérification que tous les fichiers de données sont transférés avant le manifest
* Utilisation de dépendances dans le workflow MFT

---

# 7. Configuration avancée

## 7.1 Filtrage par flux

**Configuration** : MFT peut être configuré pour traiter différents flux avec des règles différentes.

**Exemple** :
```
Flux: SALES_ORDER
  Source: /outbox/SALES_ORDER/
  Destination: /incoming/SALES_ORDER/
  Pattern: *SALES_ORDER*.manifest.json

Flux: PRICE_LIST
  Source: /outbox/PRICE_LIST/
  Destination: /incoming/PRICE_LIST/
  Pattern: *PRICE_LIST*.manifest.json
```

## 7.2 Compression et chiffrement

**Compression** :
* Les fichiers sont déjà compressés en `.gz` par le connecteur
* MFT peut appliquer une compression supplémentaire si nécessaire

**Chiffrement** :
* Support du chiffrement en transit via SFTP (TLS)
* Support du chiffrement au repos (optionnel)
* Voir `Annexe 05 - Sécurité.md` pour les détails

## 7.3 Notifications

**Types de notifications** :
* **Succès** : Notification après transfert réussi
* **Échec** : Notification en cas d'erreur
* **Alerte** : Notification pour événements importants

**Canaux** :
* Email 
* Webhook
* Logs système
* Intégration avec système de monitoring (Dynatrace)

---

# 8. Bonnes pratiques

## 8.1 Détection et transfert

!!! tip "Bonnes pratiques"
    **Mode fichiers séparés** :

    * ![DONE][status-green] Utiliser le pattern `*.manifest.json` pour la détection
    * ![DONE][status-green] Vérifier la stabilité du fichier (mtime > 60s) avant traitement
    * ![DONE][status-green] **Toujours transférer le manifest en dernier**
    * ![DONE][status-green] Vérifier la présence de tous les fichiers avant transfert

    **Mode ZIP** :

    * ![DONE][status-green] Utiliser le pattern `*.zip` ou `*_bundle.zip` pour la détection
    * ![DONE][status-green] Vérifier la stabilité du fichier (mtime > 60s) avant traitement
    * ![DONE][status-green] Transférer le ZIP comme un fichier binaire unique (pas d'extraction, pas de vérification du contenu)

## 8.2 Gestion des erreurs et performance

!!! tip "Bonnes pratiques"
    * ![DONE][status-green] Configurer des retries avec backoff exponentiel
    * ![DONE][status-green] Logger toutes les erreurs avec contexte complet
    * ![DONE][status-green] Utiliser la compression `.gz` pour réduire la taille
    * ![DONE][status-green] Configurer des timeouts appropriés selon la taille des fichiers

## 8.3 Sécurité

!!! tip "Bonnes pratiques"
    * ![DONE][status-green] Utiliser SFTP avec authentification par clés SSH
    * ![DONE][status-green] Vérifier les checksums pour garantir l'intégrité
    * ![DONE][status-green] Chiffrer les données sensibles en transit et au repos
    * ![DONE][status-green] Voir `Annexe 05 - Sécurité.md` pour les détails complets

---

# 9. Monitoring et traçabilité

## 9.1 Logs MFT

**Événements à logger** :
* Détection du manifest
* Lecture du manifest
* Début de transfert de chaque fichier
* Fin de transfert de chaque fichier
* Transfert du manifest
* Erreurs et retries

**Format des logs** :
```
[2025-09-25T12:05:33Z] INFO: Manifest detected: SalesOrder_20250925.manifest.json
[2025-09-25T12:05:34Z] INFO: Manifest parsed: 3 files found
[2025-09-25T12:05:35Z] INFO: Transfer started: part0001_rows500000.csv.gz
[2025-09-25T12:06:45Z] INFO: Transfer completed: part0001_rows500000.csv.gz (70s)
[2025-09-25T12:06:46Z] INFO: Transfer started: part0002_rows500000.csv.gz
[2025-09-25T12:07:56Z] INFO: Transfer completed: part0002_rows500000.csv.gz (70s)
[2025-09-25T12:07:57Z] INFO: Transfer started: part0003_rows250000.csv.gz
[2025-09-25T12:08:27Z] INFO: Transfer completed: part0003_rows250000.csv.gz (30s)
[2025-09-25T12:08:28Z] INFO: Transfer started: SalesOrder_20250925.manifest.json
[2025-09-25T12:08:29Z] INFO: Transfer completed: SalesOrder_20250925.manifest.json (1s)
[2025-09-25T12:08:30Z] INFO: Bundle transfer completed: BUNDLE-20250925-120000-SALES_ORDER
```

## 9.2 Métriques

**Métriques à suivre** :
* Nombre de bundles transférés par jour
* Temps de transfert moyen par fichier
* Taux d'erreur
* Volume de données transférées
* Temps de détection du manifest

**Intégration** : Voir `Annexe 06 - Monitoring Dynatrace.md` pour l'intégration avec Dynatrace.

---

# 10. Références

## 10.1 Documents principaux

* **Mode Fichier - Export** : `2.1 - Mode fichier - Application vers fichier.md`
* **Mode Fichier - Import** : `2.2 - Mode fichier - fichier vers Application.md`
* **Vue d'ensemble** : `1 - Vue d'ensemble des modes d'échange.md`

## 10.2 Annexes techniques

* **Format manifest.json** : `Annexe 03 - Format manifest.json.md`
* **Format CSV** : `Annexe 02 - Format CSV.md`
* **Gestion des erreurs et reprise** : `Annexe 04 - Gestion des erreurs et reprise.md`
* **Sécurité** : `Annexe 05 - Sécurité.md`
* **Monitoring Dynatrace** : `Annexe 06 - Monitoring Dynatrace.md`

## 10.3 Documentation MFT GoAnywhere

* Documentation officielle MFT GoAnywhere
* Guide de configuration des workflows
* Guide de configuration SFTP

