---
page_id: "5824577766"
title: Annexe 02a - Format CSV
---

[[_TOC_]]

---

# 1. Vue d'ensemble

Cette annexe spécifie le **format CSV standardisé** utilisé pour l'échange de données entre les **connecteurs d'applications** et la **couche d'échange de données** (Boomi, DataStage PX) via MFT dans le Mode Fichier.

Ce format est **générique et universel**, applicable à tous les connecteurs.

!!! info "Périmètre"
    **Scope** : Format CSV standardisé pour les échanges Mode Fichier via MFT.

    **Caractéristiques** : UTF-8, séparateur virgule, compression gzip.

---

# 2. Caractéristiques du format CSV

## 2.1 Encodage

* **Encodage** : UTF-8 avec BOM (Byte Order Mark) optionnel
* **Support des caractères spéciaux** : Oui (accents, caractères Unicode)
* **Normalisation Unicode** : NFC (Canonical Composition)

## 2.2 Séparateurs

* **Séparateur de champ** : Virgule (`,`)
* **Séparateur décimal** : Point (`.`) pour les nombres
* **Séparateur de milliers** : Aucun (format numérique sans séparateur)

## 2.3 Délimiteurs

* **Délimiteur de chaîne** : Guillemets doubles (`"`)
* **Échappement des guillemets** : Double guillemets (`""`)
* **Échappement des retours à la ligne** : Conservés dans les chaînes délimitées

## 2.4 Fin de ligne

* **Format** : LF (Line Feed, `\n`) - Unix/Linux standard

## 2.5 En-têtes

* **Présence** : Obligatoire en première ligne
* **Format** : Même format que les données (délimitées si nécessaire)
* **Nommage** : Noms de colonnes en anglais ou selon la configuration du flux
* **Ordre** : Ordre des colonnes fixe et documenté par flux

---

# 3. Règles de formatage

## 3.1 Chaînes de caractères

* **Délimitation obligatoire si** :
  * Contient une virgule
  * Contient un guillemet
  * Contient un retour à la ligne
  * Contient des espaces en début/fin
* **Échappement** : Les guillemets dans les chaînes sont doublés (`"` devient `""`)

## 3.2 Nombres

* **Format décimal** : Point (`.`) comme séparateur
* **Pas de séparateur de milliers**
* **Format scientifique** : Supporté si nécessaire (ex. `1.23E+10`)
* **Nombres négatifs** : Préfixe `-` (ex. `-123.45`)

## 3.3 Dates et heures

* **Format ISO 8601** : `YYYY-MM-DDTHH:mm:ssZ` (ex. `2025-09-25T12:00:00Z`)
* **Fuseau horaire** : UTC (Z) par défaut
* **Dates seules** : `YYYY-MM-DD` (ex. `2025-09-25`)
* **Heures seules** : `HH:mm:ss` (ex. `12:00:00`)

## 3.4 Valeurs nulles/vides

* **Représentation** : Chaîne vide (`""`) ou valeur absente selon configuration
* **Cohérence** : Même représentation pour toutes les valeurs nulles d'une colonne

## 3.5 Booléens

* **Format** : `true` / `false` (minuscules)

---

# 4. Exemple de fichier CSV

```csv
OrderId,CompanyCode,OrderDate,Amount,Currency,CustomerId,Status
"ORD-001","FR","2025-09-25T12:00:00Z",1234.56,"EUR","CUST-123","CONFIRMED"
"ORD-002","FR","2025-09-25T13:30:00Z",5678.90,"EUR","CUST-456","PENDING"
"ORD-003","DE","2025-09-25T14:15:00Z",987.65,"EUR","CUST-789","CANCELLED"
```

---

# 5. Validation

## 5.1 Règles de validation

* **Nombre de colonnes** : Doit correspondre au nombre d'en-têtes
* **Types de données** : Validation selon le schéma du flux
* **Valeurs obligatoires** : Colonnes marquées comme obligatoires ne doivent pas être vides
* **Formats** : Dates, nombres, booléens doivent respecter les formats définis

## 5.2 Gestion des erreurs

* **Lignes invalides** : Rejetées et loggées
* **Rapport d'erreurs** : Génération d'un rapport pour les lignes rejetées
* **Continuité** : Le traitement continue pour les lignes valides

---

# 6. Configuration par flux

Chaque flux peut configurer :
* **Ordre des colonnes** : Défini par l'API source ou la configuration du connecteur
* **Noms de colonnes** : Mapping depuis les champs de l'application source
* **Formats de données** : Formats spécifiques pour dates, nombres, etc.
* **Valeurs par défaut** : Valeurs à utiliser pour les champs vides

!!! info "Note"
    La transformation des données (mapping complexe, enrichissement, validation métier) est réalisée par **Boomi et DataStage PX** dans la couche d'échange de données, pas dans le connecteur. Les fonctions de masse ETL seront réalisées par **DataStage PX**. Le connecteur se contente de convertir les données de l'application source en CSV selon ce format standardisé.

---

# 7. Références

* **Vue d'ensemble** : `1 - Vue d'ensemble des modes d'échange.md`
* **Mode fichier - Export** : `2.1 - Mode fichier - Application vers fichier.md`
* **Mode fichier - Import** : `2.2 - Mode fichier - fichier vers Application.md`
* **Format manifest.json** : `Annexe 03 - Format manifest.json.md`
* **Gestion des erreurs et reprise** : `Annexe 04 - Gestion des erreurs et reprise.md`

