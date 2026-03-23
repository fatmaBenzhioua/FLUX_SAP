---
page_id: "5826019482"
title: Annexe 02c - Format XML
---

[[_TOC_]]

---

# 1. Vue d'ensemble

Cette annexe spécifie le **format XML** standardisé pour l'échange de données hiérarchiques entre les **connecteurs d'applications** et la **couche d'échange de données** (Boomi, DataStage PX) via MFT dans le Mode Fichier.

Ce format est **complémentaire au CSV et au NDJSON** :

| Critère | CSV (Annexe 02) | NDJSON (Annexe 02b) | Avro (Annexe 02d) | XML (cette annexe) |
|---------|------------------|---------------------|-------------------|---------------------|
| Modèle de données | Tabulaire | Hiérarchique (texte) | Hiérarchique (binaire) | Hiérarchique (texte) |
| Cas d'usage | Données plates | Documents composites | Gros volumes, pipelines data | Interopérabilité legacy, SAP |
| Streaming | Ligne par ligne | Ligne par ligne | Par bloc (sync markers) | SAX/StAX par `<document>` |
| Validation | Par colonnes | JSON Schema | Schéma Avro (embarqué) | XSD |

!!! info "Périmètre"
    **Scope** : Format XML standardisé pour les échanges Mode Fichier via MFT.

    **Cas d'usage** : Données hiérarchiques avec besoin d'interopérabilité legacy XML ou intégration avec des systèmes SAP.

    **Complémentaire à** : `Annexe 02 - Format CSV.md` (tabulaire), `Annexe 02b - Format JSON (NDJSON).md` (JSON), `Annexe 02d - Format Avro.md` (binaire haute perf.).

---

# 2. Caractéristiques du format XML

| Caractéristique | Valeur |
|-----------------|--------|
| Standard | XML 1.0 |
| MediaType | `application/xml` |
| Extension | `.xml` (compressé : `.xml.gz`) |
| Encodage | UTF-8 (déclaration XML obligatoire) |
| Élément racine | `<bundle>` (englobant N documents) |
| Élément document | `<document>` (1 enregistrement métier complet) |
| Namespace | Optionnel, recommandé pour éviter les conflits |
| Indentation | Optionnelle (recommandée pour lisibilité, pas obligatoire) |
| Compression | gzip (`.xml.gz`) — recommandée pour le transport MFT |

!!! warning "Règle obligatoire"
    Tout fichier XML doit être **well-formed** (conforme XML 1.0) et contenir un élément racine `<bundle>` englobant tous les documents. La déclaration XML `<?xml version="1.0" encoding="UTF-8"?>` est obligatoire en première ligne.

---

# 3. Règles de formatage

## 3.1 Dates et heures

* **Format ISO 8601** : Dans les éléments texte (ex. `<date>2025-09-25T12:00:00Z</date>`)
* **Fuseau horaire** : UTC (`Z`) par défaut

## 3.2 Valeurs nulles/vides

* **Représentation** : Élément absent ou attribut `xsi:nil="true"`
* **Champs optionnels** : Peuvent être omis du document

## 3.3 Booléens

* **Format** : `true` / `false`

## 3.4 Nombres

* **Format décimal** : Point (`.`) comme séparateur
* **Pas de séparateur de milliers**

## 3.5 Éléments vs attributs

* **Données métier** : Représentées comme **éléments** (ex. `<invoiceId>INV-001</invoiceId>`)
* **Métadonnées** : Représentées comme **attributs** (ex. `<line lineNum="1">`, `<tax type="TVA">`)

## 3.6 Caractères spéciaux

* **Échappement XML** : `&lt;`, `&gt;`, `&amp;`, `&quot;`, `&apos;`
* **CDATA** : Pour les valeurs contenant des caractères spéciaux XML en volume (`<![CDATA[...]]>`)

---

# 4. Structure d'un document

## 4.1 Structure générale

L'élément racine `<bundle>` engloble N éléments `<document>`, chacun représentant un enregistrement métier complet :

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bundle fluxId="<FLUX_ID>" count="<N>" createdTs="<ISO_8601>">
  <document>
    <!-- Enregistrement métier 1 avec toute sa hiérarchie -->
  </document>
  <document>
    <!-- Enregistrement métier 2 -->
  </document>
  <!-- ... -->
</bundle>
```

| Attribut de `<bundle>` | Type | Obligatoire | Description |
|------------------------|------|-------------|-------------|
| `fluxId` | string | Oui | Identifiant du flux |
| `count` | integer | Oui | Nombre de documents dans le bundle (aide au parsing) |
| `createdTs` | string | Oui | Horodatage de création ISO 8601 UTC |

## 4.2 Règles de structure

* L'élément racine `<bundle>` est obligatoire
* Chaque `<document>` contient un enregistrement métier complet avec toute sa hiérarchie
* L'attribut `count` sur `<bundle>` doit correspondre au nombre réel de `<document>`
* L'ordre des éléments est significatif (conforme au XSD)

## 4.3 Exemple — Facture (Invoice)

La hiérarchie d'une facture illustre la structure type d'un document XML :

```
<bundle>
└── <document>
    ├── <invoiceId>
    ├── <date>
    ├── <status>
    ├── <supplier>
    │     ├── <id>
    │     └── <name>
    ├── <lines>
    │     └── <line lineNum="N">
    │           ├── <article>
    │           ├── <qty>
    │           ├── <unitPrice>
    │           └── <taxes>
    │                 └── <tax type="..." rate="..." amount="..."/>
    ├── <addresses>
    │     └── <address type="...">
    │           ├── <street>
    │           ├── <city>
    │           └── <country>
    └── <paymentTerms>
          ├── <dueDate>
          └── <method>
```

<details markdown="1">
<summary>Exemple : document facture complet en XML</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bundle fluxId="INVOICES" count="1" createdTs="2025-09-25T12:00:00Z">
  <document>
    <invoiceId>INV-001</invoiceId>
    <date>2025-09-25T12:00:00Z</date>
    <status>CONFIRMED</status>
    <supplier>
      <id>SUP-123</id>
      <name>Fournisseur SA</name>
    </supplier>
    <lines>
      <line lineNum="1">
        <article>ART-001</article>
        <description>Produit A</description>
        <qty>10</qty>
        <unitPrice>29.99</unitPrice>
        <taxes>
          <tax type="TVA" rate="20.0" amount="59.98"/>
        </taxes>
      </line>
      <line lineNum="2">
        <article>ART-002</article>
        <description>Produit B</description>
        <qty>5</qty>
        <unitPrice>15.50</unitPrice>
        <taxes>
          <tax type="TVA" rate="20.0" amount="15.50"/>
        </taxes>
      </line>
    </lines>
    <addresses>
      <address type="delivery">
        <street>12 rue de la Paix</street>
        <city>Paris</city>
        <country>FR</country>
      </address>
      <address type="billing">
        <street>5 avenue des Champs</street>
        <city>Paris</city>
        <country>FR</country>
      </address>
    </addresses>
    <paymentTerms>
      <dueDate>2025-10-25</dueDate>
      <method>BANK_TRANSFER</method>
    </paymentTerms>
  </document>
</bundle>
```

</details>

---

# 5. Exemple de fichier XML

## 5.1 Nommage

Convention de nommage pour les fichiers XML :

```
<flux>_<segment>_<timestamp>_part<NNNN>_docs<XXXXXX>.xml.gz
```

| Composant | Description | Exemple |
|-----------|-------------|---------|
| `<flux>` | Identifiant du flux | `Invoices` |
| `<segment>` | Périmètre d'extraction | `CompanyCodeFR` |
| `<timestamp>` | Horodatage ISO 8601 compact | `20250925T120000Z` |
| `part<NNNN>` | Numéro de fragment (1-based) | `part0001` |
| `docs<XXXXXX>` | Nombre de documents dans le fragment | `docs001000` |

!!! info "Note"
    Les fichiers XML utilisent `docs` (nombre de documents) au lieu de `rows` (nombre de lignes) utilisé pour les fichiers CSV, car chaque `<document>` représente un enregistrement métier composite et non un enregistrement plat.

## 5.2 Exemple de fichier

Fichier `Invoices_CompanyCodeFR_20250925T120000Z_part0001_docs001000.xml` contenant 3 factures :

<details markdown="1">
<summary>Exemple : fichier XML avec 3 factures</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bundle fluxId="INVOICES" count="3" createdTs="2025-09-25T12:00:00Z">
  <document>
    <invoiceId>INV-001</invoiceId>
    <date>2025-09-25T12:00:00Z</date>
    <status>CONFIRMED</status>
    <supplier>
      <id>SUP-123</id>
      <name>Fournisseur SA</name>
    </supplier>
    <lines>
      <line lineNum="1">
        <article>ART-001</article>
        <qty>10</qty>
        <unitPrice>29.99</unitPrice>
        <taxes>
          <tax type="TVA" rate="20.0" amount="59.98"/>
        </taxes>
      </line>
    </lines>
    <addresses>
      <address type="delivery">
        <street>12 rue de la Paix</street>
        <city>Paris</city>
        <country>FR</country>
      </address>
    </addresses>
    <paymentTerms>
      <dueDate>2025-10-25</dueDate>
      <method>BANK_TRANSFER</method>
    </paymentTerms>
  </document>
  <document>
    <invoiceId>INV-002</invoiceId>
    <date>2025-09-25T13:30:00Z</date>
    <status>PENDING</status>
    <supplier>
      <id>SUP-456</id>
      <name>Distributeur SARL</name>
    </supplier>
    <lines>
      <line lineNum="1">
        <article>ART-003</article>
        <qty>20</qty>
        <unitPrice>8.75</unitPrice>
        <taxes>
          <tax type="TVA" rate="20.0" amount="35.00"/>
        </taxes>
      </line>
    </lines>
    <addresses>
      <address type="delivery">
        <street>8 boulevard Haussmann</street>
        <city>Paris</city>
        <country>FR</country>
      </address>
    </addresses>
    <paymentTerms>
      <dueDate>2025-11-25</dueDate>
      <method>BANK_TRANSFER</method>
    </paymentTerms>
  </document>
  <document>
    <invoiceId>INV-003</invoiceId>
    <date>2025-09-25T14:15:00Z</date>
    <status>CONFIRMED</status>
    <supplier>
      <id>SUP-789</id>
      <name>Grossiste SAS</name>
    </supplier>
    <lines>
      <line lineNum="1">
        <article>ART-005</article>
        <qty>100</qty>
        <unitPrice>2.50</unitPrice>
        <taxes>
          <tax type="TVA" rate="5.5" amount="13.75"/>
        </taxes>
      </line>
      <line lineNum="2">
        <article>ART-006</article>
        <qty>50</qty>
        <unitPrice>4.00</unitPrice>
        <taxes>
          <tax type="TVA" rate="20.0" amount="40.00"/>
        </taxes>
      </line>
    </lines>
    <addresses>
      <address type="delivery">
        <street>25 rue du Commerce</street>
        <city>Lyon</city>
        <country>FR</country>
      </address>
      <address type="billing">
        <street>1 place Bellecour</street>
        <city>Lyon</city>
        <country>FR</country>
      </address>
    </addresses>
    <paymentTerms>
      <dueDate>2025-10-15</dueDate>
      <method>DIRECT_DEBIT</method>
    </paymentTerms>
  </document>
</bundle>
```

</details>

## 5.3 Fragmentation

Pour les gros volumes, les fichiers XML sont fragmentés par **nombre de documents** :

* **Seuil de fragmentation** : 200-500 Mo compressé par fragment (même règle que CSV et NDJSON)
* **Compteur** : nombre de documents (`docs`) et non nombre de lignes (`rows`)
* **Chaque fragment** : Un fichier XML complet avec son propre `<bundle>` et sa propre déclaration XML

<details markdown="1">
<summary>Exemple : bundle fragmenté de 3000 factures</summary>

```
Invoices_CompanyCodeFR_20250925T120000Z_part0001_docs001000.xml.gz
Invoices_CompanyCodeFR_20250925T120000Z_part0002_docs001000.xml.gz
Invoices_CompanyCodeFR_20250925T120000Z_part0003_docs001000.xml.gz
Invoices_CompanyCodeFR_20250925T120000Z.manifest.json
```

</details>

!!! info "Note"
    Chaque fragment XML est un fichier XML autonome et well-formed. Le `count` dans chaque `<bundle>` reflète le nombre de documents dans **ce fragment** (pas le total du bundle).

---

# 6. Validation

## 6.1 Règles de validation

* **Well-formed** : Le fichier doit être un XML conforme à la spécification XML 1.0
* **Schéma** : Validation par XSD (XML Schema Definition) référencé via `schemaRef` dans le manifest
* **Scope du schéma** : Le XSD définit la structure de `<bundle>` et de `<document>`
* **Attribut `count`** : Doit correspondre au nombre réel d'éléments `<document>`
* **Types de données** : Validés selon le XSD (string, decimal, dateTime, boolean, etc.)

## 6.2 Gestion des erreurs

* **Documents invalides** : Rejetés et loggés
* **Parsing SAX/StAX** : Traitement par `<document>` pour isoler les erreurs
* **Rapport d'erreurs** : Génération d'un rapport pour les documents rejetés
* **Continuité** : Le traitement continue pour les documents valides

!!! info "Note"
    La transformation des données (mapping complexe, enrichissement, validation métier) est réalisée par **Boomi et DataStage PX** dans la couche d'échange de données, pas dans le connecteur. Le connecteur se contente de produire ou consommer le XML selon ce format standardisé.

---

# 7. Références

* **Format CSV** : `Annexe 02 - Format CSV.md` (format complémentaire — données tabulaires)
* **Format JSON** : `Annexe 02b - Format JSON (NDJSON).md` (format complémentaire — données hiérarchiques)
* **Format Avro** : `Annexe 02d - Format Avro.md` (format complémentaire — binaire haute performance)
* **Format manifest.json** : `Annexe 03 - Format manifest.json.md`
* **Mode fichier - Export** : `2.1 - Mode fichier - Application vers fichier.md`
* **Mode fichier - Import** : `2.2 - Mode fichier - fichier vers Application.md`
* **Vue d'ensemble** : `1 - Vue d'ensemble des modes d'échange.md`
