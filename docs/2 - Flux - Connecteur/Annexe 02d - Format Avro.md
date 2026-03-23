---
page_id: "5824643273"
title: Annexe 02d - Format Avro
---

[[_TOC_]]

---

# 1. Vue d'ensemble

Cette annexe spécifie le **format Apache Avro** standardisé pour l'échange de données hiérarchiques entre les **connecteurs d'applications** et la **couche d'échange de données** (Boomi, DataStage PX) via MFT dans le Mode Fichier.

Avro est un format de sérialisation **binaire** avec schéma embarqué, offrant un excellent compromis entre performance, compacité et évolution de schéma. Il est nativement supporté par l'écosystème Kafka, Hadoop et DataStage.

Ce format est **complémentaire au CSV, NDJSON et XML** pour les flux de documents hiérarchiques :

| Critère | CSV (Annexe 02) | NDJSON (Annexe 02b) | XML (Annexe 02c) | Avro (cette annexe) |
|---------|------------------|---------------------|-------------------|----------------------|
| Modèle de données | Tabulaire | Hiérarchique | Hiérarchique | Hiérarchique |
| Encodage | Texte (UTF-8) | Texte (UTF-8) | Texte (UTF-8) | Binaire |
| Schéma | Implicite (colonnes) | Externe (JSON Schema) | Externe (XSD) | **Embarqué** dans le fichier |
| Compression | Externe (gzip) | Externe (gzip) | Externe (gzip) | **Intégrée** (snappy, deflate, zstd) |
| Lisibilité humaine | Oui | Oui | Oui | Non (binaire) |
| Performance | Moyenne | Bonne | Moyenne | **Excellente** |
| Évolution de schéma | Non | Manuelle | Manuelle | **Native** (backward/forward) |

!!! info "Périmètre"
    **Scope** : Format Avro (Apache Avro Object Container File) standardisé pour les échanges Mode Fichier via MFT.

    **Cas d'usage** : Données hiérarchiques à haut volume, pipelines data engineering, interopérabilité Kafka/DataStage.

    **Complémentaire à** : `Annexe 02 - Format CSV.md` (tabulaire), `Annexe 02b - Format JSON (NDJSON).md` (hiérarchique texte), `Annexe 02c - Format XML.md` (legacy/SAP).

!!! tip "Ordre de préférence — Flux de documents"
    Pour les données hiérarchiques (documents composites), l'ordre de préférence est :
    1. **NDJSON** — human-readable, simple, debugging facile
    2. **Avro** — performance, schéma embarqué, gros volumes
    3. **XML** — interopérabilité legacy, intégration SAP

---

# 2. Caractéristiques du format Avro

| Caractéristique | Valeur |
|-----------------|--------|
| Standard | Apache Avro 1.11+ |
| MediaType | `application/avro` ou `avro/binary` |
| Extension | `.avro` |
| Encodage | Binaire (schéma en JSON UTF-8 embarqué dans le header) |
| Container | Avro Object Container File (OCF) |
| Compression intégrée | `snappy` (défaut), `deflate`, `zstd`, `null` (aucune) |
| Schéma | Embarqué dans le header du fichier (JSON) |
| Structure | Header (magic + schema + sync marker) → Blocs de données |
| Évolution de schéma | Backward et forward compatible (via Avro schema resolution) |

!!! warning "Règle obligatoire"
    Les fichiers Avro utilisent la compression **intégrée** au container (codec dans le header). Il n'y a **pas de wrapper `.gz`** externe — la compression est gérée par Avro lui-même. Le codec par défaut est `snappy`.

---

# 3. Règles de formatage

## 3.1 Types primitifs Avro

| Type Avro | Description | Équivalent JSON/CSV |
|-----------|-------------|---------------------|
| `null` | Absence de valeur | `null` / chaîne vide |
| `boolean` | `true` / `false` | Booléen |
| `int` | Entier signé 32 bits | Nombre entier |
| `long` | Entier signé 64 bits | Nombre entier |
| `float` | Flottant 32 bits IEEE 754 | Nombre décimal |
| `double` | Flottant 64 bits IEEE 754 | Nombre décimal |
| `bytes` | Séquence d'octets | Base64 |
| `string` | Chaîne UTF-8 | Chaîne |

## 3.2 Types logiques Avro

| Type logique | Type sous-jacent | Description |
|--------------|-----------------|-------------|
| `date` | `int` | Jours depuis epoch (1970-01-01) |
| `time-millis` | `int` | Millisecondes depuis minuit |
| `timestamp-millis` | `long` | Millisecondes depuis epoch UTC |
| `decimal` | `bytes` | Nombre décimal à précision arbitraire |
| `uuid` | `string` | UUID RFC 4122 |

## 3.3 Types complexes Avro

| Type | Description | Usage |
|------|-------------|-------|
| `record` | Structure nommée avec champs | Document, sous-structures (supplier, paymentTerms) |
| `array` | Collection ordonnée | Lignes de facture, adresses, taxes |
| `map` | Dictionnaire clé/valeur | Métadonnées dynamiques |
| `union` | Type alternatif (`["null", "string"]`) | Champs optionnels (nullable) |
| `enum` | Valeur parmi un ensemble fini | Statuts, types d'adresse |

## 3.4 Conventions

* **Champs optionnels** : Union `["null", "Type"]` avec défaut `null`
* **Dates/heures** : Type logique `timestamp-millis` (millisecondes UTC depuis epoch)
* **Identifiants** : Type `string` (pas de type logique `uuid` imposé)
* **Montants** : Type logique `decimal` ou `double` selon la précision requise

---

# 4. Structure d'un document

## 4.1 Avro Object Container File (OCF)

Un fichier Avro OCF contient :

```
┌──────────────────────────────────────────┐
│ Header                                    │
│   ├── Magic bytes: 'O', 'b', 'j', 0x01  │
│   ├── File metadata (map)                │
│   │     ├── avro.schema → JSON schema    │
│   │     └── avro.codec → compression     │
│   └── Sync marker (16 bytes)             │
├──────────────────────────────────────────┤
│ Data Block 1                              │
│   ├── Object count (long)                │
│   ├── Block size (long)                  │
│   ├── Serialized objects (binary)        │
│   └── Sync marker                        │
├──────────────────────────────────────────┤
│ Data Block 2                              │
│   └── ...                                │
├──────────────────────────────────────────┤
│ Data Block N                              │
│   └── ...                                │
└──────────────────────────────────────────┘
```

Le schéma est embarqué **une seule fois** dans le header. Chaque bloc de données contient N enregistrements sérialisés en binaire, compressés selon le codec déclaré.

## 4.2 Règles de structure

* Chaque enregistrement représente **un document métier complet** avec toute sa hiérarchie
* Le schéma définit la structure de tous les enregistrements du fichier
* Les blocs de données sont indépendants (parsing parallèle possible via sync markers)
* L'ordre des champs est défini par le schéma (pas de flexibilité d'ordre comme en JSON)

## 4.3 Exemple — Facture (Invoice)

La hiérarchie d'une facture en schéma Avro :

```
Invoice (record)
├── invoiceId (string)
├── date (long, timestamp-millis)
├── status (enum: CONFIRMED, PENDING, CANCELLED)
├── supplier (record)
│     ├── id (string)
│     └── name (string)
├── lines (array of record)
│     ├── lineNum (int)
│     ├── article (string)
│     ├── description (union: null, string)
│     ├── qty (int)
│     ├── unitPrice (double)
│     └── taxes (array of record)
│           ├── type (string)
│           ├── rate (double)
│           └── amount (double)
├── addresses (array of record)
│     ├── type (enum: delivery, billing)
│     ├── street (string)
│     ├── city (string)
│     └── country (string)
└── paymentTerms (record)
      ├── dueDate (long, timestamp-millis)
      └── method (string)
```

<details markdown="1">
<summary>Exemple : schéma Avro complet pour Invoice</summary>

```json
{
  "type": "record",
  "name": "Invoice",
  "namespace": "com.stime.flux.invoices",
  "fields": [
    {"name": "invoiceId", "type": "string"},
    {"name": "date", "type": {"type": "long", "logicalType": "timestamp-millis"}},
    {"name": "status", "type": {"type": "enum", "name": "InvoiceStatus", "symbols": ["CONFIRMED", "PENDING", "CANCELLED"]}},
    {"name": "supplier", "type": {
      "type": "record", "name": "Supplier",
      "fields": [
        {"name": "id", "type": "string"},
        {"name": "name", "type": "string"}
      ]
    }},
    {"name": "lines", "type": {"type": "array", "items": {
      "type": "record", "name": "InvoiceLine",
      "fields": [
        {"name": "lineNum", "type": "int"},
        {"name": "article", "type": "string"},
        {"name": "description", "type": ["null", "string"], "default": null},
        {"name": "qty", "type": "int"},
        {"name": "unitPrice", "type": "double"},
        {"name": "taxes", "type": {"type": "array", "items": {
          "type": "record", "name": "Tax",
          "fields": [
            {"name": "type", "type": "string"},
            {"name": "rate", "type": "double"},
            {"name": "amount", "type": "double"}
          ]
        }}}
      ]
    }}},
    {"name": "addresses", "type": {"type": "array", "items": {
      "type": "record", "name": "Address",
      "fields": [
        {"name": "type", "type": {"type": "enum", "name": "AddressType", "symbols": ["delivery", "billing"]}},
        {"name": "street", "type": "string"},
        {"name": "city", "type": "string"},
        {"name": "country", "type": "string"}
      ]
    }}},
    {"name": "paymentTerms", "type": {
      "type": "record", "name": "PaymentTerms",
      "fields": [
        {"name": "dueDate", "type": {"type": "long", "logicalType": "timestamp-millis"}},
        {"name": "method", "type": "string"}
      ]
    }}
  ]
}
```

</details>

---

# 5. Exemple de fichier Avro

## 5.1 Nommage

Convention de nommage pour les fichiers Avro :

```
<flux>_<segment>_<timestamp>_part<NNNN>_docs<XXXXXX>.avro
```

| Composant | Description | Exemple |
|-----------|-------------|---------|
| `<flux>` | Identifiant du flux | `Invoices` |
| `<segment>` | Périmètre d'extraction | `CompanyCodeFR` |
| `<timestamp>` | Horodatage ISO 8601 compact | `20250925T120000Z` |
| `part<NNNN>` | Numéro de fragment (1-based) | `part0001` |
| `docs<XXXXXX>` | Nombre de documents dans le fragment | `docs001000` |

!!! warning "Règle obligatoire"
    Les fichiers Avro n'ont **pas** de variante `.avro.gz` — la compression est intégrée dans le container via le codec (snappy, deflate, zstd). Le fichier `.avro` est déjà compressé.

## 5.2 Contenu d'un fichier

Un fichier Avro `Invoices_CompanyCodeFR_20250925T120000Z_part0001_docs001000.avro` contient :

* **Header** : schéma Invoice (JSON) + codec `snappy` + sync marker
* **Blocs de données** : 1000 enregistrements Invoice sérialisés en binaire, répartis en blocs compressés

!!! info "Note"
    Le contenu binaire d'un fichier Avro n'est pas human-readable. Pour l'inspection et le debug, utiliser les outils Apache Avro : `avro-tools tojson file.avro` convertit en JSON lisible.

## 5.3 Fragmentation

Pour les gros volumes, les fichiers Avro sont fragmentés par **nombre de documents** :

* **Seuil de fragmentation** : 200-500 Mo par fragment (même règle que les autres formats)
* **Compteur** : nombre de documents (`docs`)
* **Chaque fragment** : Un fichier Avro OCF autonome avec son propre header et schéma

<details markdown="1">
<summary>Exemple : bundle fragmenté de 3000 factures</summary>

```
Invoices_CompanyCodeFR_20250925T120000Z_part0001_docs001000.avro
Invoices_CompanyCodeFR_20250925T120000Z_part0002_docs001000.avro
Invoices_CompanyCodeFR_20250925T120000Z_part0003_docs001000.avro
Invoices_CompanyCodeFR_20250925T120000Z.manifest.json
```

</details>

!!! info "Note"
    Chaque fragment Avro est un fichier OCF autonome avec son propre header (schéma + codec). La taille des fragments Avro est généralement plus compacte que les équivalents NDJSON/XML grâce à la sérialisation binaire et la compression intégrée.

---

# 6. Validation

## 6.1 Règles de validation

* **Format valide** : Le fichier doit être un Avro OCF valide (magic bytes, header, sync markers)
* **Schéma** : Le schéma embarqué dans le header définit la structure attendue
* **Compatibilité de schéma** : Si un `schemaRef` est spécifié dans le manifest, le schéma embarqué doit être compatible (backward ou forward) avec le schéma de référence
* **Types de données** : Validés selon le schéma Avro (types primitifs, logiques, complexes)
* **Codec** : Le codec déclaré dans le header doit être supporté (`snappy`, `deflate`, `zstd`, `null`)

## 6.2 Évolution de schéma

Avro supporte nativement l'évolution de schéma :

* **Backward compatible** : Un nouveau schéma peut lire des données écrites avec un ancien schéma
* **Forward compatible** : Un ancien schéma peut lire des données écrites avec un nouveau schéma
* **Règles** : Ajout de champs avec valeur par défaut, suppression de champs avec valeur par défaut, promotion de types (int → long → float → double)

!!! tip "Bonne pratique"
    Toujours définir une valeur `default` pour les champs optionnels (`"default": null` pour les unions nullable). Cela garantit la compatibilité lors de l'évolution du schéma.

## 6.3 Gestion des erreurs

* **Enregistrements invalides** : Rejetés et loggés
* **Parsing par bloc** : Chaque bloc est indépendant (un bloc corrompu n'impacte pas les autres)
* **Rapport d'erreurs** : Génération d'un rapport pour les enregistrements rejetés
* **Continuité** : Le traitement continue pour les blocs valides

!!! info "Note"
    La transformation des données (mapping complexe, enrichissement, validation métier) est réalisée par **Boomi et DataStage PX** dans la couche d'échange de données, pas dans le connecteur. Le connecteur se contente de produire ou consommer le fichier Avro selon ce format standardisé.

---

# 7. Références

* **Format CSV** : `Annexe 02 - Format CSV.md` (format complémentaire — données tabulaires)
* **Format JSON (NDJSON)** : `Annexe 02b - Format JSON (NDJSON).md` (format complémentaire — hiérarchique texte)
* **Format XML** : `Annexe 02c - Format XML.md` (format complémentaire — legacy/SAP)
* **Format manifest.json** : `Annexe 03 - Format manifest.json.md`
* **Format messages MOM** : `Annexe 01 - Format messages MOM.md` (Avro aussi utilisé en Mode Message, §5.2.3)
* **Mode fichier - Export** : `2.1 - Mode fichier - Application vers fichier.md`
* **Mode fichier - Import** : `2.2 - Mode fichier - fichier vers Application.md`
* **Vue d'ensemble** : `1 - Vue d'ensemble des modes d'échange.md`
* **Apache Avro Specification** : https://avro.apache.org/docs/current/specification/
