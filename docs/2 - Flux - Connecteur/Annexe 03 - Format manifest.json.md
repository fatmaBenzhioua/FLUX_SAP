---
page_id: "5825921193"
title: Annexe 03 - Format manifest.json
---

[[_TOC_]]

---

# 1. Vue d'ensemble

Cette annexe spécifie le **format standardisé du fichier manifeste JSON** généré pour chaque **bundle** de fichiers dans le Mode Fichier.

Le manifeste contient toutes les métadonnées nécessaires pour la traçabilité, l'intégrité et le traitement des fichiers du bundle. Ce format est **générique et universel**, applicable à tous les connecteurs.

!!! info "Périmètre"
    **Un manifest = un bundle** : Le manifest liste tous les fichiers d'un bundle.

    **Nommage** : Suffixe `.manifest.json` obligatoire (ex. `SalesOrder_20250925.manifest.json`).

    **Ordre de génération** : Le manifest est généré (ou renommé) en dernier pour signaler que le bundle est complet.

    **Sécurité** : Le manifest peut être signé/chiffré pour garantir son intégrité.

---

# 2. Notion de bundle

## 2.1 Définition

Un **bundle** est un ensemble de fichiers livrés ensemble :
* **Fichiers de données** : CSV, NDJSON, XML (compressés en gzip : `.csv.gz`, `.ndjson.gz`, `.xml.gz`), Avro (compression intégrée : `.avro`)
* **Manifest** : Fichier JSON contenant les métadonnées de tous les fichiers du bundle

## 2.2 Modes de livraison

Le bundle peut être livré de deux façons :

### 2.2.1 Livraison en fichiers séparés

Les fichiers sont livrés individuellement dans le répertoire de dépôt :
```
/outbox/
 └── SalesOrder_20250925_bundle ← directory
   ├── SalesOrder_20250925_part0001.csv.gz
   ├── SalesOrder_20250925_part0002.csv.gz
   ├── SalesOrder_20250925_part0003.csv.gz
   └── SalesOrder_20250925.manifest.json  ← Dernier fichier généré
```

**Processus** :
1. Génération des fichiers de données
2. Génération du manifest (liste tous les fichiers)
3. **Renommage du manifest pour qu'il soit le dernier fichier** (signal que le bundle est complet)

### 2.2.2 Livraison en fichier ZIP unique

Tous les fichiers sont regroupés dans un fichier ZIP :
```
/outbox/
  └── SalesOrder_20250925_bundle.zip
      ├── SalesOrder_20250925_part0001.csv.gz
      ├── SalesOrder_20250925_part0002.csv.gz
      ├── SalesOrder_20250925_part0003.csv.gz
      └── SalesOrder_20250925.manifest.json  ← Obligatoire dans le ZIP
```

**Processus** :
1. Génération des fichiers de données
2. Génération du manifest
3. Création du fichier ZIP contenant tous les fichiers + manifest
4. Dépôt du ZIP dans le répertoire de dépôt (par copie + renommage)

!!! info "Note"
    Le ZIP est un fichier binaire unique contenant tous les fichiers du bundle. La validation du contenu (manifest, fichiers, checksums) est effectuée côté destination après réception et extraction du ZIP.

---

# 3. Structure du manifeste

## 3.1 Schéma JSON

<details markdown="1">
<summary>Schéma JSON du manifeste</summary>

```json
{
  "schemaVersion": "string",
  "bundleId": "string",
  "fluxId": "string",
  "sourceSystem": "string",
  "targetSystem": "string",
  "createdTs": "string",
  "mode": "string",
  "perimeter": "string",
  "triggerType": "string",
  "jobId": "string",
  "watermark": "string",
  "files": [
    {
      "fileName": "string",
      "fileType": "string",
      "fileSize": "integer",
      "rowCount": "integer",
      "documentCount": "integer",
      "md5": "string",
      "sha256": "string",
      "compression": "string",
      "encryption": "string",
      "segmentId": "string",
      "segmentName": "string",
      "fragmentIndex": "integer",
      "fragmentTotal": "integer",
      "encoding": "string",
      "delimiter": "string",
      "avroCodec": "string",
      "schemaRef": "string",
      "columns": [
        {
          "name": "string",
          "type": "string",
          "position": "integer",
          "nullable": "boolean",
          "description": "string"
        }
      ]
    }
  ],
  "manifestSignature": "string",
  "manifestChecksum": "string"
}
```

</details>

---

# 4. Description des champs

## 4.1 Informations du bundle

| Champ | Type | Obligatoire | Valeur par défaut | Description |
|-------|------|-------------|-------------------|-------------|
| `schemaVersion` | string | Oui | - | Version du schéma du manifest (ex. `v1.0`) |
| `bundleId` | string | Oui | - | Identifiant unique du bundle |
| `fluxId` | string | Oui | - | Identifiant du flux (ex. `SALES_ORDER`) |
| `sourceSystem` | string | Oui | - | Système source (ex. `SAP-Noe` pour SAP Noé - solution SAP S/4HANA version 1909, `Reflex`, `Nosica`, `Mercalys`) |
| `targetSystem` | string | Oui | - | Système cible (ex. `MFT`, `Reflex`, `Nosica`, `Mercalys`) |
| `mode` | string | Oui | `FILE` | Mode d'échange (`FILE`) |
| `perimeter` | string | Oui | - | Périmètre d'extraction (`UNITAIRE`, `INCREMENTAL`, `FULL`, `PARTIAL`) |
| `triggerType` | string | Oui | - | Type de déclencheur (`SCHEDULED`, `EVENT`, `ON_DEMAND`) |
| `jobId` | string | Oui | - | Identifiant unique du job d'export |
| `watermark` | string | Non | `null` | Watermark utilisé pour l'extraction (mode INCREMENTAL) |
| `createdTs` | string | Oui | - | Date/heure de création du bundle (ISO 8601 UTC) |

## 4.2 Liste des fichiers (`files`)

Le tableau `files` contient les métadonnées de **chaque fichier** du bundle.

| Champ | Type | Obligatoire | Valeur par défaut | Description |
|-------|------|-------------|-------------------|-------------|
| `fileName` | string | Oui | - | Nom du fichier |
| `fileType` | string | Oui | - | Type de fichier (`CSV`, `CSV_GZ`, `NDJSON`, `NDJSON_GZ`, `XML`, `XML_GZ`, `AVRO`) |
| `fileSize` | integer | Oui | - | Taille du fichier en octets |
| `rowCount` | integer | Non | `null` | Nombre de lignes de données (pour CSV, hors en-tête) |
| `documentCount` | integer | Non | `null` | Nombre de documents dans le fichier (pour NDJSON/XML/Avro) |
| `md5` | string | Oui | - | Checksum MD5 du fichier (hexadécimal, 32 caractères) |
| `sha256` | string | Oui | - | Checksum SHA256 du fichier (hexadécimal, 64 caractères) |
| `compression` | string | Non | `none` | Type de compression (`gzip`, `none`). Pour Avro : `avro-internal` (compression gérée par le codec Avro) |
| `encryption` | string | Non | `none` | Type de chiffrement si applicable (`AES-256-GCM`, `none`) |
| `segmentId` | string | Non | `null` | Identifiant du segment (si applicable) |
| `segmentName` | string | Non | `null` | Nom lisible du segment (si applicable) |
| `fragmentIndex` | integer | Non | `null` | Index du fragment (1, 2, 3, ...) si le fichier fait partie d'une série |
| `fragmentTotal` | integer | Non | `null` | Nombre total de fragments pour ce segment (si applicable) |
| `encoding` | string | Non | `UTF-8` | Encodage du fichier (`UTF-8`, `UTF-8-BOM`) - pour CSV |
| `delimiter` | string | Non | `comma` | Séparateur de champ (`comma`, `semicolon`, `tab`) - pour CSV |
| `avroCodec` | string | Non | `null` | Codec de compression Avro (`snappy`, `deflate`, `zstd`, `null`) — uniquement pour `fileType: AVRO` |
| `schemaRef` | string | Non | `null` | Référence au schéma de validation (JSON Schema pour NDJSON, XSD pour XML, Avro schema pour Avro) |
| `columns` | array | Non | `[]` | Liste des colonnes avec leur type et position (pour CSV) |

## 4.3 Sécurité du manifest

| Champ | Type | Obligatoire | Valeur par défaut | Description |
|-------|------|-------------|-------------------|-------------|
| `manifestSignature` | string | Non | `null` | Signature numérique du manifest (pour garantir l'intégrité) |
| `manifestChecksum` | string | Oui | - | Checksum SHA256 du manifest lui-même (pour détection de modification) |

!!! info "Note"
    Le `manifestChecksum` permet de détecter toute modification du manifest. La signature numérique (`manifestSignature`) permet de garantir l'authenticité et l'intégrité du manifest.

---

# 5. Structure des colonnes (pour fichiers CSV)

Chaque élément du tableau `columns` (dans `files`) contient :

```json
{
  "name": "OrderId",
  "type": "string",
  "position": 1,
  "nullable": false,
  "description": "Identifiant unique de la commande"
}
```

| Champ | Type | Optionnel | Valeur par défaut | Description |
|-------|------|-----------|-------------------|-------------|
| `name` | string | Non | - | Nom de la colonne (identique à l'en-tête CSV) |
| `type` | string | Non | `string` | Type de données (`string`, `integer`, `decimal`, `date`, `datetime`, `boolean`) |
| `position` | integer | Non | - | Position de la colonne (1-based) |
| `nullable` | boolean | Oui | `true` | Indique si la colonne peut être nulle |
| `description` | string | Oui | `null` | Description optionnelle de la colonne |

---

# 6. Exemple complet

## 6.1 Bundle avec 3 fichiers CSV compressés

<details markdown="1">
<summary>Exemple complet : bundle avec 3 fichiers CSV compressés</summary>

```json
{
  "schemaVersion": "v1.0",
  "bundleId": "BUNDLE-20250925-120000-SALES_ORDER",
  "fluxId": "SALES_ORDER",
  "sourceSystem": "SAP-Noe",
  "targetSystem": "MFT",
  "createdTs": "2025-09-25T12:05:33Z",
  "mode": "FILE",
  "perimeter": "INCREMENTAL",
  "triggerType": "SCHEDULED",
  "jobId": "JOB-12345-67890",
  "watermark": "2025-09-24T12:00:00Z",
  "files": [
    {
      "fileName": "SalesOrder_CompanyCodeFR_20250925T120000Z_part0001_rows500000.csv.gz",
      "fileType": "CSV_GZ",
      "fileSize": 45678901,
      "rowCount": 500000,
      "md5": "c4ca4238a0b923820dcc509a6f75849b",
      "sha256": "e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855",
      "compression": "gzip",
      "encryption": "none",
      "segmentId": "1001",
      "segmentName": "CompanyCode_FR",
      "fragmentIndex": 1,
      "fragmentTotal": 3,
      "encoding": "UTF-8",
      "delimiter": "comma",
      "columns": [
        {
          "name": "OrderId",
          "type": "string",
          "position": 1,
          "nullable": false,
          "description": "Identifiant unique de la commande"
        },
        {
          "name": "CompanyCode",
          "type": "string",
          "position": 2,
          "nullable": false,
          "description": "Code société"
        },
        {
          "name": "OrderDate",
          "type": "datetime",
          "position": 3,
          "nullable": false,
          "description": "Date de commande"
        },
        {
          "name": "Amount",
          "type": "decimal",
          "position": 4,
          "nullable": true,
          "description": "Montant total"
        }
      ]
    },
    {
      "fileName": "SalesOrder_CompanyCodeFR_20250925T120000Z_part0002_rows500000.csv.gz",
      "fileType": "CSV_GZ",
      "fileSize": 45234567,
      "rowCount": 500000,
      "md5": "d5e8a8b9c0d1e2f3a4b5c6d7e8f9a0b1",
      "sha256": "f4c1d2e3f4a5b6c7d8e9f0a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1",
      "compression": "gzip",
      "encryption": "none",
      "segmentId": "1001",
      "segmentName": "CompanyCode_FR",
      "fragmentIndex": 2,
      "fragmentTotal": 3,
      "encoding": "UTF-8",
      "delimiter": "comma",
      "columns": [
        {
          "name": "OrderId",
          "type": "string",
          "position": 1,
          "nullable": false
        },
        {
          "name": "CompanyCode",
          "type": "string",
          "position": 2,
          "nullable": false
        },
        {
          "name": "OrderDate",
          "type": "datetime",
          "position": 3,
          "nullable": false
        },
        {
          "name": "Amount",
          "type": "decimal",
          "position": 4,
          "nullable": true
        }
      ]
    },
    {
      "fileName": "SalesOrder_CompanyCodeFR_20250925T120000Z_part0003_rows250000.csv.gz",
      "fileType": "CSV_GZ",
      "fileSize": 22345678,
      "rowCount": 250000,
      "md5": "e6f9b0c1d2e3f4a5b6c7d8e9f0a1b2c3",
      "sha256": "a5b6c7d8e9f0a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5",
      "compression": "gzip",
      "encryption": "none",
      "segmentId": "1001",
      "segmentName": "CompanyCode_FR",
      "fragmentIndex": 3,
      "fragmentTotal": 3,
      "encoding": "UTF-8",
      "delimiter": "comma",
      "columns": [
        {
          "name": "OrderId",
          "type": "string",
          "position": 1,
          "nullable": false
        },
        {
          "name": "CompanyCode",
          "type": "string",
          "position": 2,
          "nullable": false
        },
        {
          "name": "OrderDate",
          "type": "datetime",
          "position": 3,
          "nullable": false
        },
        {
          "name": "Amount",
          "type": "decimal",
          "position": 4,
          "nullable": true
        }
      ]
    }
  ],
  "manifestChecksum": "b7c8d9e0f1a2b3c4d5e6f7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9"
}
```

</details>

## 6.2 Bundle avec fichiers NDJSON compressés

<details markdown="1">
<summary>Exemple complet : bundle NDJSON avec 3 fichiers de factures</summary>

```json
{
  "schemaVersion": "v1.0",
  "bundleId": "BUNDLE-20250925-120000-INVOICES",
  "fluxId": "INVOICES",
  "sourceSystem": "SAP-Noe",
  "targetSystem": "MFT",
  "createdTs": "2025-09-25T12:10:45Z",
  "mode": "FILE",
  "perimeter": "INCREMENTAL",
  "triggerType": "SCHEDULED",
  "jobId": "JOB-54321-09876",
  "watermark": "2025-09-24T12:00:00Z",
  "files": [
    {
      "fileName": "Invoices_CompanyCodeFR_20250925T120000Z_part0001_docs001000.ndjson.gz",
      "fileType": "NDJSON_GZ",
      "fileSize": 12345678,
      "documentCount": 1000,
      "md5": "a1b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6",
      "sha256": "d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2c3d4e5",
      "compression": "gzip",
      "encryption": "none",
      "segmentId": "1001",
      "segmentName": "CompanyCode_FR",
      "fragmentIndex": 1,
      "fragmentTotal": 3,
      "encoding": "UTF-8",
      "schemaRef": "schemas/invoices-v1.0.json"
    },
    {
      "fileName": "Invoices_CompanyCodeFR_20250925T120000Z_part0002_docs001000.ndjson.gz",
      "fileType": "NDJSON_GZ",
      "fileSize": 12567890,
      "documentCount": 1000,
      "md5": "b2c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7",
      "sha256": "e5f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2c3d4e5f6",
      "compression": "gzip",
      "encryption": "none",
      "segmentId": "1001",
      "segmentName": "CompanyCode_FR",
      "fragmentIndex": 2,
      "fragmentTotal": 3,
      "encoding": "UTF-8",
      "schemaRef": "schemas/invoices-v1.0.json"
    },
    {
      "fileName": "Invoices_CompanyCodeFR_20250925T120000Z_part0003_docs000500.ndjson.gz",
      "fileType": "NDJSON_GZ",
      "fileSize": 6789012,
      "documentCount": 500,
      "md5": "c3d4e5f6a7b8c9d0e1f2a3b4c5d6e7f8",
      "sha256": "f6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f0a1b2c3d4e5f6a7",
      "compression": "gzip",
      "encryption": "none",
      "segmentId": "1001",
      "segmentName": "CompanyCode_FR",
      "fragmentIndex": 3,
      "fragmentTotal": 3,
      "encoding": "UTF-8",
      "schemaRef": "schemas/invoices-v1.0.json"
    }
  ],
  "manifestChecksum": "a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2b3c4d5e6f7a8b9c0"
}
```

!!! info "Note"
    Pour les fichiers NDJSON et XML, les champs `delimiter` et `columns` ne sont pas utilisés — la structure est définie par le schéma référencé via `schemaRef`. Le champ `documentCount` remplace `rowCount` pour indiquer le nombre de documents.

</details>

---

# 7. Nommage du fichier manifeste

Le fichier manifeste suit la convention de nommage :

```
<prefix>.manifest.json
```

**Exemples** :
* `SalesOrder_20250925.manifest.json`
* `SalesOrder_CompanyCodeFR_20250925T120000Z.manifest.json`
* `SALES_ORDER_BUNDLE_20250925.manifest.json`

**Règles** :
* Le suffixe `.manifest.json` est **obligatoire**
* Le préfixe peut être personnalisé selon les besoins
* **En mode fichiers isolés** : Le manifest doit être généré (ou renommé) en dernier pour signaler que le bundle est complet

---

# 8. Sécurité du manifest

## 8.1 Intégrité

Le manifest contient un champ `manifestChecksum` (SHA256) qui permet de :
* Détecter toute modification du manifest
* Vérifier l'intégrité lors de la réception

## 8.2 Authenticité (optionnel)

Le manifest peut contenir un champ `manifestSignature` (signature numérique) qui permet de :
* Garantir l'authenticité du manifest
* Vérifier que le manifest n'a pas été modifié
* Authentifier l'expéditeur

## 8.3 Chiffrement (optionnel)

Le manifest peut être chiffré pour :
* Protéger les métadonnées sensibles
* Empêcher la consultation par erreur
* Respecter les exigences de confidentialité

!!! info "Note"
    Si le manifest est chiffré, la solution de transfert utilisée doit être configurée pour le déchiffrer avant traitement.

---

# 9. Validation

## 9.1 Règles de validation

* **Format JSON** : Doit être un JSON valide
* **Champs obligatoires** : Tous les champs marqués comme obligatoires doivent être présents
* **Types de données** : Les types doivent correspondre aux spécifications
* **Cohérence** : `fragmentIndex` doit être ≤ `fragmentTotal` (si applicable)
* **Intégrité** : Les checksums MD5 et SHA256 de chaque fichier doivent correspondre aux fichiers réels
* **Manifest** : Le `manifestChecksum` doit correspondre au manifest lui-même

## 9.2 Vérifications

* **Fichiers présents** : Tous les fichiers listés dans `files` doivent être présents
* **Nombre de lignes** : `rowCount` doit correspondre au nombre réel de lignes dans le CSV (si applicable)
* **Nombre de documents** : `documentCount` doit correspondre au nombre réel de documents dans le NDJSON/XML (si applicable)
* **Taille** : `fileSize` doit correspondre à la taille réelle de chaque fichier
* **Checksums** : MD5 et SHA256 de chaque fichier doivent être recalculés et vérifiés
* **Manifest** : Le `manifestChecksum` doit être recalculé et vérifié

---

# 10. Processus de génération

## 10.1 Génération du bundle

1. **Génération des fichiers de données** : Création des fichiers de données (CSV, NDJSON ou XML, compressés en gzip)
2. **Calcul des checksums** : MD5 et SHA256 pour chaque fichier
3. **Génération du manifest** : Création du JSON avec toutes les métadonnées
4. **Calcul du checksum du manifest** : SHA256 du manifest
5. **Signature du manifest** (optionnel) : Signature numérique
6. **Livraison** :
   * **Fichiers séparés** : Renommage du manifest en dernier pour signaler que le bundle est complet
   * **ZIP** : Création du fichier ZIP avec tous les fichiers + manifest

---

# 11. Références

* **Vue d'ensemble** : `1 - Vue d'ensemble des modes d'échange.md`
* **Mode fichier - Export** : `2.1 - Mode fichier - Application vers fichier.md`
* **Mode fichier - Import** : `2.2 - Mode fichier - fichier vers Application.md`
* **Format CSV** : `Annexe 02 - Format CSV.md`
* **Format JSON (NDJSON)** : `Annexe 02b - Format JSON (NDJSON).md`
* **Format XML** : `Annexe 02c - Format XML.md`
* **Format Avro** : `Annexe 02d - Format Avro.md`
* **Gestion des erreurs et reprise** : `Annexe 04 - Gestion des erreurs et reprise.md`

