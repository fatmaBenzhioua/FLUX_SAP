---
title: "3 - Noé - Flux - Connecteur SAP"
page_id: ''
---

# Connecteur SAP — Étude comparative des solutions d'intégration

Cette section constitue l'**étude comparative des solutions d'intégration SAP S/4HANA (SAP Noé, version 1909)** avec le paysage applicatif de l'entreprise. Elle évalue les solutions disponibles pour implémenter le connecteur SAP conforme à la spécification générique définie dans `../2 - Flux - Connecteur/`.

!!! info "Approche"
    L'étude évalue **quatre solutions** (Custom BTP, SAP Integration Suite, Boomi SAP, ASAPIO ACI) selon leur capacité à couvrir les modes d'échange standardisés, leur compatibilité avec le paysage existant (AUTOMIC, Boomi, DataStage, GoAnywhere, Solace, Kafka), et leur pertinence organisationnelle.

## Structure de la documentation

### Contexte et panorama

| Document | Description |
| --- | --- |
| `1 - Contexte et paysage applicatif.md` | Objectifs de l'étude, paysage applicatif existant, capacités SAP S/4HANA 1909, patterns d'intégration |
| `2 - Panorama des solutions d'intégration SAP.md` | Vue d'ensemble des solutions identifiées, couverture par mode d'échange, critères d'évaluation |

### Analyse détaillée par solution

| Document | Solution | Type |
| --- | --- | --- |
| `3 - Solution Custom - Connecteur SAP sur BTP.md` | Développement interne (Java/Spring Boot sur SAP BTP) | Custom |
| `4 - Solution SAP Integration Suite.md` | SAP Cloud Integration (CPI) + Advanced Event Mesh | SAP natif |
| `5 - Solution Boomi SAP Connector.md` | Boomi for SAP (aXis/Invixo) — add-on ABAP natif + REST/OpenAPI, CDC, Change Pointers | Éditeur tiers |
| `6 - Solution ASAPIO ACI.md` | Add-on ABAP événementiel (Change Pointers → Solace/Kafka) | Éditeur tiers |

### Sous-documents de la solution Custom

| Document | Description |
| --- | --- |
| `3.1 - Custom - Mode fichier - SAP vers fichier.md` | Spécification détaillée de l'export fichier (OData, extraction, CSV/NDJSON/Avro) |
| `3.2 - Custom - Mode fichier - Fichier vers SAP.md` | Spécification détaillée de l'import fichier (OData, IDoc, RFC) |
| `3.3 - Custom - Mode MOM - SAP vers MOM.md` | Spécification détaillée de la production de messages |
| `3.4 - Custom - Mode MOM - MOM vers SAP.md` | Spécification détaillée de la consommation de messages |
| `3.5 - Custom - Spécification des segments.md` | Notion de segments, types (ODATA-VIEW, ODATA-FILTER, TIMED-SEGMENT, etc.), résolveurs |

### Études comparatives

| Document | Description |
| --- | --- |
| `7 - Étude comparative.md` | Matrice comparative, analyse SWOT, scores, recommandation, comparaison brokers (Kafka vs Solace) — scénario on-premise 1909 |
| `8 - Étude comparative - Scénario RISE.md` | Même analyse dans le scénario d'une migration vers RISE with SAP S/4HANA Cloud |

### Annexes techniques

| Document | Description |
| --- | --- |
| `Annexe 01 - Étude des coûts.md` | TCO comparatif des 4 solutions — à compléter avec devis fournisseurs |
| `Annexe 02 - Intégration IDoc et formats de sérialisation.md` | Formats natifs IDoc, chemins de conversion vers NDJSON/XML |
| `Annexe 03 - Guide pratique IDoc import-export.md` | Guide de configuration et d'utilisation de `/sap/bc/idoc_xml` |
| `Annexe 04 - Autres solutions écartées.md` | Solutions d'intégration SAP identifiées mais non retenues, avec raisons d'exclusion |
| `Annexe 05 - IDoc et stratégie Clean Core SAP.md` | Position officielle SAP sur l'IDoc, niveaux Clean Core A/B/C/D, impact par édition S/4HANA |

### Guide de réalisation

| Document | Description |
| --- | --- |
| `Guide pour sous-traitant.md` | Guide complet pour la réalisation du connecteur par un sous-traitant |

## Documentation générique (référence)

La documentation générique applicable à tous les connecteurs se trouve dans `../2 - Flux - Connecteur/` :

* **Vue d'ensemble** : `1 - Vue d'ensemble des modes d'échange.md`
* **Mode Fichier** : `2.1 - Mode fichier - Application vers fichier.md`, `2.2 - Mode fichier - fichier vers Application.md`
* **Mode MOM** : `3.1 - Mode MOM - Application vers MOM.md`, `3.2 - Mode MOM - MOM vers Application.md`
* **Formats** : `Annexe 02a - Format CSV.md`, `Annexe 02b - Format JSON (NDJSON).md`, `Annexe 02c - Format XML.md`, `Annexe 02d - Format Avro.md`
* **Manifest** : `Annexe 03 - Format manifest.json.md`
* **Erreurs** : `Annexe 04 - Gestion des erreurs et reprise.md`
* **Sécurité** : `Annexe 05 - Sécurité.md`
* **Monitoring** : `Annexe 06 - Monitoring Dynatrace.md`
