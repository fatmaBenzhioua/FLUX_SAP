---
page_id: "5882970162"
title: Annexe 02 - Intégration SAP IDoc et formats de sérialisation
---

[[_TOC_]]

# Intégration SAP IDoc et formats de sérialisation

## Objectif

Cette annexe analyse les **options d'intégration entre SAP S/4HANA (IDoc) et les formats de sérialisation normalisés** (Avro, NDJSON, JSON, XML) définis dans la documentation générique (`docs/2 - Flux - Connecteur`).

Elle recense les passerelles disponibles, les solutions middleware applicables et les recommandations pour le connecteur SAP Noé (version 1909).

!!! info "Périmètre"
    **Question clé** : Existe-t-il une passerelle native IDoc ↔ Avro ou IDoc ↔ NDJSON depuis SAP ?

    **Réponse courte** : Non. SAP ne fournit aucun export natif IDoc en Avro ou NDJSON. La conversion requiert systématiquement un middleware.

## Formats natifs SAP pour les IDoc

## Formats pris en charge nativement

SAP S/4HANA 1909 prend en charge nativement **deux formats** pour les IDoc :

| Format | Interface | Description |
|--------|-----------|-------------|
| **IDoc XML** | `/sap/bc/idoc_xml` (ICF) | Sérialisation XML standard via HTTP — pilotée par les métadonnées, compatible avec tous les types IDoc (standard et custom) |
| **IDoc Flat File** | `WE19` / `WE20` / ALE | Format texte positionnel historique SAP |

!!! warning "Important"
    Il n'existe **aucun export natif** IDoc → Avro, IDoc → NDJSON, ou IDoc → JSON depuis SAP S/4HANA 1909. Les seules sorties natives sont XML et flat file.

## Prise en charge JSON en ABAP

Depuis **SAP NetWeaver 7.02 / 7.31** (Kernel patch 116), la prise en charge JSON est disponible en ABAP :

* Classes de sérialisation : `CL_TREX_JSON_SERIALIZER`, `/UI2/CL_JSON`
* Permet d'implémenter une conversion IDoc vers JSON en ABAP custom
* **Limites** : nécessite du développement ABAP ; aucune prise en charge native du NDJSON

## Endpoint `/sap/bc/idoc_xml`

L'endpoint standard ICF constitue la voie recommandée pour l'export IDoc structuré (voir `Annexe 03 - Guide pratique IDoc import-export.md`) :

* Sérialisation XML complète de la structure profonde IDoc (header, segments, partenaires)
* Fonctionne avec tout type IDoc enregistré dans le système (`WE30`/`WE31`)
* Aucun développement ABAP requis — configuration uniquement
* Authentification standard SAP (Basic Auth, certificats, SSO)
* Supervision complète via `WE05` / `BD87`

## Chemins de conversion IDoc vers formats normalisés

## Vue d'ensemble des chemins

```mermaid
graph LR
    SAP["SAP S/4HANA\n(IDoc)"] -->|XML natif| IDOCXML["IDoc XML"]
    SAP -->|Flat file| FLAT["IDoc Flat"]

    IDOCXML -->|ASAPIO| JSON1["JSON"]
    IDOCXML -->|Middleware| JSON2["JSON"]
    IDOCXML -->|XSLT/Groovy| JSON3["JSON"]

    JSON1 --> NDJSON["NDJSON"]
    JSON2 --> NDJSON
    JSON3 --> NDJSON

    JSON1 -->|Schema Registry| AVRO["Avro"]
    JSON2 -->|Schema Registry| AVRO

    IDOCXML -->|Direct| XML["XML normalisé"]
```

## Chemin 1 : IDoc XML → Middleware → Avro (recommandé pour les gros volumes)

**Architecture** :
```
SAP (IDoc XML) → Kafka/Solace Adapter → Schema Registry → Avro
```

**Principe** :
1. SAP exporte les IDoc en XML via `/sap/bc/idoc_xml` ou ALE
2. L'adaptateur middleware convertit l'IDoc XML en JSON
3. Le Schema Registry sérialise le JSON en Avro selon le schéma enregistré
4. Le fichier Avro est produit conformément au format normalisé (`Annexe 02d - Format Avro.md`)

**Solutions disponibles** : Voir `7 - Étude comparative.md` (section Kafka vs Solace) pour le détail des solutions middleware

## Chemin 2 : IDoc XML → JSON → NDJSON (recommandé pour la simplicité)

**Architecture** :
```
SAP (IDoc XML) → Connecteur SAP → JSON → NDJSON
```

**Principe** :
1. SAP exporte les IDoc en XML
2. Le connecteur SAP transforme chaque IDoc XML en un objet JSON
3. Les objets JSON sont écrits un par ligne selon le format NDJSON normalisé (`Annexe 02b - Format JSON (NDJSON).md`)

**Avantage** : aucune dépendance envers un Schema Registry, lisible par l'humain, diagnostic facilité

## Chemin 3 : IDoc XML → XML normalisé (legacy/direct)

**Architecture** :
```
SAP (IDoc XML) → Connecteur SAP (XSLT) → XML normalisé
```

**Principe** :
1. SAP exporte les IDoc en XML natif
2. Le connecteur applique une transformation XSLT pour se conformer au format normalisé (`Annexe 02c - Format XML.md`)

**Avantage** : transformation minimale, pas de changement de paradigme

## Recommandation pour le connecteur SAP Noé

## Architecture recommandée

```mermaid
graph TD
    SAP["SAP S/4HANA 1909\n(SAP Noé)"] -->|OData| CONNECTOR["Connecteur SAP"]
    SAP -->|IDoc XML| CONNECTOR

    CONNECTOR -->|"Conversion format"| FORMAT{"Format normalisé"}
    FORMAT -->|Tabulaire| CSV["CSV\n(Annexe 02)"]
    FORMAT -->|Hiérarchique| NDJSON["NDJSON\n(Annexe 02b)"]
    FORMAT -->|Gros volumes| AVRO["Avro\n(Annexe 02d)"]
    FORMAT -->|Legacy/SAP| XML["XML\n(Annexe 02c)"]

    CSV --> MFT["MFT (GoAnywhere)"]
    NDJSON --> MFT
    AVRO --> MFT
    XML --> MFT

    MFT --> EXCHANGE["Couche échange\n(Boomi / DataStage)"]
```

## Principe de séparation des responsabilités

Conformément aux principes de conception établis dans `1 - Vue d'ensemble des modes d'échange.md` :

| Responsabilité | Composant | Détail |
|----------------|-----------|--------|
| **Extraction** | SAP | OData (données tabulaires/hiérarchiques), IDoc XML (documents structurés), RFC |
| **Conversion de format** | Connecteur SAP | IDoc XML → NDJSON ou Avro ou XML normalisé |
| **Transformation métier** | Boomi / DataStage PX | Mapping complexe, enrichissement, validation métier |
| **Transport** | MFT / Kafka / Solace | Transfert fiable des données |

## Recommandation par cas d'usage

| Cas d'usage | Format recommandé | Chemin | Justification |
|-------------|-------------------|--------|---------------|
| **Export OData → fichier** (données tabulaires) | CSV | OData → CSV normalisé | Simple, volumes moyens, compatible DataStage |
| **Export OData → fichier** (données hiérarchiques) | NDJSON | OData → NDJSON normalisé | Lisible par l'humain, diagnostic facilité |
| **Export IDoc → fichier** (volumes modérés) | NDJSON | IDoc XML → JSON → NDJSON | 1 IDoc = 1 ligne NDJSON, simple |
| **Export IDoc → fichier** (gros volumes) | NDJSON | IDoc XML → JSON → NDJSON | Lisible, streaming, volumes importants |
| **Export IDoc → fichier** (interop SAP/legacy) | XML | IDoc XML → XML normalisé | Transformation XSLT minimale |
| **Import fichier → SAP** (IDoc) | NDJSON ou XML | Fichier → Connecteur → IDoc XML → SAP | Conversion inverse dans le connecteur |
| **Mode message temps réel** | JSON (MOM) | SAP → Kafka/Solace → Consumer | Format messages MOM (`Annexe 01`) |

## Choix du broker (Kafka vs Solace)

Pour l'analyse comparative détaillée des solutions middleware (Kafka et Solace), voir `7 - Étude comparative.md` (section « Comparaison des brokers »).

!!! tip "Note pratique"
    Le format des fichiers normalisés (CSV, NDJSON, Avro, XML) est **indépendant du broker** utilisé. Le choix Kafka vs Solace concerne le Mode Message, pas le Mode Fichier.

## Références

## Documentation interne

* **Vue d'ensemble des modes d'échange** : `../2 - Flux - Connecteur/1 - Vue d'ensemble des modes d'échange.md`
* **Format NDJSON** : `../2 - Flux - Connecteur/Annexe 02b - Format JSON (NDJSON).md`
* **Format Avro** : `../2 - Flux - Connecteur/Annexe 02d - Format Avro.md`
* **Format XML** : `../2 - Flux - Connecteur/Annexe 02c - Format XML.md`
* **Format manifest.json** : `../2 - Flux - Connecteur/Annexe 03 - Format manifest.json.md`
* **Format messages MOM** : `../2 - Flux - Connecteur/Annexe 01 - Format messages MOM.md`
* **Vue d'ensemble SAP** : `3 - Solution Custom - Connecteur SAP sur BTP.md`
* **IDoc Import/Export** : `Annexe 03 - Guide pratique IDoc import-export.md`
* **Étude comparative** : `7 - Étude comparative.md`

## Ressources SAP

* **`/sap/bc/idoc_xml`** : endpoint ICF standard pour export/import IDoc XML via HTTP
* **`WE05` / `BD87`** : supervision IDoc
* **`RSEOUT00` / `RBDAPP01`** : traitement en masse et parallélisation IDoc
* **Change Pointers** : détection incrémentale des modifications SAP
* **ABAP JSON** : `CL_TREX_JSON_SERIALIZER`, `/UI2/CL_JSON` (depuis NetWeaver 7.02/7.31)
