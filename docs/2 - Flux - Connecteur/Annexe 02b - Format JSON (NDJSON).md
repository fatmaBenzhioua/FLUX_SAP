---
page_id: "5823005842"
title: Annexe 02b - Format JSON (NDJSON)
---

[[_TOC_]]

---

# 1. Vue d'ensemble

Cette annexe spécifie le **format NDJSON (Newline Delimited JSON)** standardisé pour l'échange de données hiérarchiques entre les **connecteurs d'applications** et la **couche d'échange de données** (Boomi, DataStage PX) via MFT dans le Mode Fichier.

Ce format est **complémentaire au CSV** et **le format préféré** pour les flux de documents hiérarchiques :

| Critère | CSV (Annexe 02) | NDJSON (cette annexe) | Avro (Annexe 02d) | XML (Annexe 02c) |
|---------|------------------|----------------------|-------------------|-------------------|
| Modèle de données | Tabulaire | Hiérarchique (texte) | Hiérarchique (binaire) | Hiérarchique (texte) |
| Cas d'usage | Prix, stocks, articles | Factures, commandes complexes | Gros volumes, pipelines data | Legacy, intégration SAP |
| Compression | Externe (gzip) | Externe (gzip) | Intégrée (snappy/deflate) | Externe (gzip) |
| Lisibilité | Oui | **Oui** | Non (binaire) | Oui |

!!! info "Périmètre"
    **Scope** : Format NDJSON standardisé pour les échanges Mode Fichier via MFT.

    **Cas d'usage** : Données hiérarchiques (factures, commandes complexes, master data avec relations parent/enfant).

    **Complémentaire à** : `Annexe 02 - Format CSV.md` (tabulaire), `Annexe 02d - Format Avro.md` (binaire haute perf.), `Annexe 02c - Format XML.md` (legacy/SAP).

---

# 2. Caractéristiques du format NDJSON

| Caractéristique | Valeur |
|-----------------|--------|
| Standard | NDJSON (Newline Delimited JSON) |
| MediaType | `application/x-ndjson` |
| Extension | `.ndjson` (compressé : `.ndjson.gz`) |
| Encodage | UTF-8 (sans BOM) |
| Séparateur de documents | LF (`\n`, U+000A) |
| Structure par ligne | 1 document JSON valide et complet |
| En-tête | Aucun (pas de ligne d'en-tête) |
| Ligne vide | Interdite entre les documents |
| Compression | gzip (`.ndjson.gz`) — recommandée pour le transport MFT |

!!! warning "Règle obligatoire"
    Chaque ligne du fichier NDJSON doit être un document JSON **complet et valide**. Le fichier ne contient **pas de ligne d'en-tête** et **pas de lignes vides** entre les documents.

---

# 3. Règles de formatage

## 3.1 Chaînes de caractères

* **Format** : Chaînes JSON standard (guillemets doubles `"`)
* **Échappement** : Séquences d'échappement JSON (`\"`, `\\`, `\n`, `\t`, `\uXXXX`)
* **Unicode** : Support complet UTF-8

## 3.2 Nombres

* **Format décimal** : Point (`.`) comme séparateur
* **Pas de séparateur de milliers**
* **Nombres négatifs** : Préfixe `-`
* **Format scientifique** : Non recommandé (préférer la notation décimale)

## 3.3 Dates et heures

* **Format ISO 8601** : `"2025-09-25T12:00:00Z"` (UTC)
* **Dates seules** : `"2025-09-25"`
* **Heures seules** : `"12:00:00"`
* **Fuseau horaire** : UTC (`Z`) par défaut

## 3.4 Valeurs nulles/vides

* **Représentation** : `null` (JSON null, pas de chaîne vide `""`)
* **Champs optionnels** : Peuvent être omis ou explicitement `null`

## 3.5 Booléens

* **Format** : `true` / `false` (JSON standard)

## 3.6 Collections et objets

* **Tableaux** : `[]` pour les collections (lignes de facture, adresses, etc.)
* **Objets imbriqués** : `{}` pour les sous-structures (fournisseur, conditions de paiement, etc.)
* **Tableaux vides** : `[]` (pas `null` pour une collection vide)

---

# 4. Structure d'un document

Un document NDJSON représente **un enregistrement métier complet** avec toute sa hiérarchie. Il n'y a pas de "jointure" entre les lignes du fichier — chaque ligne est autonome.

## 4.1 Règles de structure

* Chaque ligne = 1 document JSON complet (pas de multi-ligne)
* Le document contient toute la hiérarchie (pas de "join" entre lignes)
* L'ordre des clés n'est pas significatif
* Les champs optionnels peuvent être omis ou `null`
* Les collections vides sont représentées par `[]`

## 4.2 Exemple — Facture (Invoice)

La hiérarchie d'une facture illustre la structure type d'un document NDJSON :

```
Invoice (document racine)
├── Header (invoiceId, date, status)
├── Supplier (id, name)
├── Lines[] (collection de lignes)
│     ├── Line (lineNum, article, qty, unitPrice)
│     │     └── Taxes[] (type, rate, amount)
│     └── ...
├── Addresses[] (collection d'adresses)
│     └── Address (type, street, city, country)
└── PaymentTerms (dueDate, method)
```

<details markdown="1">
<summary>Exemple : document facture complet (une ligne NDJSON)</summary>

```json
{"invoiceId":"INV-001","date":"2025-09-25T12:00:00Z","status":"CONFIRMED","supplier":{"id":"SUP-123","name":"Fournisseur SA"},"lines":[{"lineNum":1,"article":"ART-001","description":"Produit A","qty":10,"unitPrice":29.99,"taxes":[{"type":"TVA","rate":20.0,"amount":59.98}]},{"lineNum":2,"article":"ART-002","description":"Produit B","qty":5,"unitPrice":15.50,"taxes":[{"type":"TVA","rate":20.0,"amount":15.50}]}],"addresses":[{"type":"delivery","street":"12 rue de la Paix","city":"Paris","country":"FR"},{"type":"billing","street":"5 avenue des Champs","city":"Paris","country":"FR"}],"paymentTerms":{"dueDate":"2025-10-25","method":"BANK_TRANSFER"}}
```

</details>

<details markdown="1">
<summary>Exemple : même document en JSON formaté (lisibilité)</summary>

```json
{
  "invoiceId": "INV-001",
  "date": "2025-09-25T12:00:00Z",
  "status": "CONFIRMED",
  "supplier": {
    "id": "SUP-123",
    "name": "Fournisseur SA"
  },
  "lines": [
    {
      "lineNum": 1,
      "article": "ART-001",
      "description": "Produit A",
      "qty": 10,
      "unitPrice": 29.99,
      "taxes": [
        { "type": "TVA", "rate": 20.0, "amount": 59.98 }
      ]
    },
    {
      "lineNum": 2,
      "article": "ART-002",
      "description": "Produit B",
      "qty": 5,
      "unitPrice": 15.50,
      "taxes": [
        { "type": "TVA", "rate": 20.0, "amount": 15.50 }
      ]
    }
  ],
  "addresses": [
    {
      "type": "delivery",
      "street": "12 rue de la Paix",
      "city": "Paris",
      "country": "FR"
    },
    {
      "type": "billing",
      "street": "5 avenue des Champs",
      "city": "Paris",
      "country": "FR"
    }
  ],
  "paymentTerms": {
    "dueDate": "2025-10-25",
    "method": "BANK_TRANSFER"
  }
}
```

!!! info "Note"
    Dans le fichier NDJSON, le document est **sur une seule ligne** (pas de retours à la ligne). La version formatée ci-dessus est présentée uniquement pour la lisibilité.

</details>

---

# 5. Exemple de fichier NDJSON

## 5.1 Nommage

Convention de nommage pour les fichiers NDJSON :

```
<flux>_<segment>_<timestamp>_part<NNNN>_docs<XXXXXX>.ndjson.gz
```

| Composant | Description | Exemple |
|-----------|-------------|---------|
| `<flux>` | Identifiant du flux | `Invoices` |
| `<segment>` | Périmètre d'extraction | `CompanyCodeFR` |
| `<timestamp>` | Horodatage ISO 8601 compact | `20250925T120000Z` |
| `part<NNNN>` | Numéro de fragment (1-based) | `part0001` |
| `docs<XXXXXX>` | Nombre de documents dans le fragment | `docs001000` |

!!! info "Note"
    Les fichiers NDJSON utilisent `docs` (nombre de documents) au lieu de `rows` (nombre de lignes) utilisé pour les fichiers CSV, car chaque ligne représente un document composite et non un enregistrement plat.

## 5.2 Exemple de fichier

Fichier `Invoices_CompanyCodeFR_20250925T120000Z_part0001_docs001000.ndjson` contenant 3 factures :

<details markdown="1">
<summary>Exemple : fichier NDJSON avec 3 factures</summary>

```
{"invoiceId":"INV-001","date":"2025-09-25T12:00:00Z","status":"CONFIRMED","supplier":{"id":"SUP-123","name":"Fournisseur SA"},"lines":[{"lineNum":1,"article":"ART-001","qty":10,"unitPrice":29.99,"taxes":[{"type":"TVA","rate":20.0,"amount":59.98}]}],"addresses":[{"type":"delivery","street":"12 rue de la Paix","city":"Paris","country":"FR"}],"paymentTerms":{"dueDate":"2025-10-25","method":"BANK_TRANSFER"}}
{"invoiceId":"INV-002","date":"2025-09-25T13:30:00Z","status":"PENDING","supplier":{"id":"SUP-456","name":"Distributeur SARL"},"lines":[{"lineNum":1,"article":"ART-003","qty":20,"unitPrice":8.75,"taxes":[{"type":"TVA","rate":20.0,"amount":35.00}]}],"addresses":[{"type":"delivery","street":"8 boulevard Haussmann","city":"Paris","country":"FR"}],"paymentTerms":{"dueDate":"2025-11-25","method":"BANK_TRANSFER"}}
{"invoiceId":"INV-003","date":"2025-09-25T14:15:00Z","status":"CONFIRMED","supplier":{"id":"SUP-789","name":"Grossiste SAS"},"lines":[{"lineNum":1,"article":"ART-005","qty":100,"unitPrice":2.50,"taxes":[{"type":"TVA","rate":5.5,"amount":13.75}]},{"lineNum":2,"article":"ART-006","qty":50,"unitPrice":4.00,"taxes":[{"type":"TVA","rate":20.0,"amount":40.00}]}],"addresses":[{"type":"delivery","street":"25 rue du Commerce","city":"Lyon","country":"FR"},{"type":"billing","street":"1 place Bellecour","city":"Lyon","country":"FR"}],"paymentTerms":{"dueDate":"2025-10-15","method":"DIRECT_DEBIT"}}
```

</details>

## 5.3 Fragmentation

Pour les gros volumes, les fichiers NDJSON sont fragmentés par **nombre de documents** :

* **Seuil de fragmentation** : 200-500 Mo compressé par fragment (même règle que CSV)
* **Compteur** : nombre de documents (`docs`) et non nombre de lignes (`rows`)
* **Numérotation** : `part0001`, `part0002`, etc.

<details markdown="1">
<summary>Exemple : bundle fragmenté de 3000 factures</summary>

```
Invoices_CompanyCodeFR_20250925T120000Z_part0001_docs001000.ndjson.gz
Invoices_CompanyCodeFR_20250925T120000Z_part0002_docs001000.ndjson.gz
Invoices_CompanyCodeFR_20250925T120000Z_part0003_docs001000.ndjson.gz
Invoices_CompanyCodeFR_20250925T120000Z.manifest.json
```

</details>

---

# 6. Validation

## 6.1 Règles de validation

* **JSON valide** : Chaque ligne doit être un document JSON parseable
* **Schéma** : Validation par JSON Schema (référencé via `schemaRef` dans le manifest)
* **Scope du schéma** : Le schéma définit la structure d'**un seul document** (pas du fichier entier)
* **Champs obligatoires** : Définis par le JSON Schema du flux
* **Types de données** : Validés selon le JSON Schema (string, number, boolean, array, object, null)

## 6.2 Gestion des erreurs

* **Lignes invalides** : Rejetées et loggées (même comportement que les lignes CSV invalides)
* **Rapport d'erreurs** : Génération d'un rapport pour les documents rejetés
* **Continuité** : Le traitement continue pour les documents valides
* **Parsing streaming** : Chaque ligne est parsée indépendamment (pas d'impact d'une ligne invalide sur les suivantes)

!!! info "Note"
    La transformation des données (mapping complexe, enrichissement, validation métier) est réalisée par **Boomi et DataStage PX** dans la couche d'échange de données, pas dans le connecteur. Le connecteur se contente de produire ou consommer le NDJSON selon ce format standardisé.

---

# 7. Références

* **Format CSV** : `Annexe 02 - Format CSV.md` (format complémentaire — données tabulaires)
* **Format Avro** : `Annexe 02d - Format Avro.md` (format complémentaire — binaire haute performance)
* **Format XML** : `Annexe 02c - Format XML.md` (format complémentaire — interopérabilité legacy)
* **Format manifest.json** : `Annexe 03 - Format manifest.json.md`
* **Mode fichier - Export** : `2.1 - Mode fichier - Application vers fichier.md`
* **Mode fichier - Import** : `2.2 - Mode fichier - fichier vers Application.md`
* **Vue d'ensemble** : `1 - Vue d'ensemble des modes d'échange.md`
