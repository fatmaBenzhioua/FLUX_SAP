---
page_id: "5884084284"
title: 2 - Panorama des solutions d'intégration SAP
---

[[_TOC_]]

# Panorama des solutions d'intégration SAP

## Objectif

Ce document recense et décrit les **solutions disponibles** pour implémenter le connecteur SAP S/4HANA conforme à la spécification générique définie dans `../2 - Flux - Connecteur/`. Chaque solution est évaluée selon sa capacité à couvrir les trois modes d'échange : Mode Fichier, Mode Message (MOM) et Mode API.

!!! info "Cadre de l'étude"
    Toute solution retenue doit produire et consommer les formats normalisés (CSV, NDJSON, Avro, XML, manifest.json) définis dans la documentation générique, et être compatible avec le paysage applicatif existant (AUTOMIC, Boomi, DataStage, GoAnywhere, Solace, Kafka). Voir `1 - Contexte et paysage applicatif.md`.

## Solutions identifiées

L'étude évalue les solutions suivantes :

| #   | Solution                        | Type                                                                 | Éditeur               | Document détaillé                                 |
| --- | ------------------------------- | -------------------------------------------------------------------- | --------------------- | ------------------------------------------------- |
| 1   | **Développement custom (BTP)**  | Connecteur développé en interne, déployé sur SAP BTP                 | STIME                 | `3 - Solution Custom - Connecteur SAP sur BTP.md` |
| 2   | **SAP Integration Suite (CPI)** | Plate-forme d'intégration SAP native (Cloud Integration, Event Mesh) | SAP                   | `4 - Solution SAP Integration Suite.md`           |
| 3   | **Boomi SAP Connector**         | Connecteur SAP intégré à la plate-forme Boomi                        | Boomi (déjà en place) | `5 - Solution Boomi SAP Connector.md`             |
| 4   | **ASAPIO ACI**                  | Add-on ABAP installé sur SAP pour streaming événementiel             | ASAPIO                | `6 - Solution ASAPIO ACI.md`                      |

## Couverture par mode d'échange

### Vue synthétique

| Mode d'échange                            | Custom (BTP)                                  | SAP IS (CPI)                             | Boomi SAP                              | ASAPIO ACI                            |
| ----------------------------------------- | --------------------------------------------- | ---------------------------------------- | -------------------------------------- | ------------------------------------- |
| **Mode Fichier — Export (SAP → Fichier)** | OData → CSV/NDJSON/XML → MFT                   | iFlow OData/IDoc → fichier → MFT         | Connector SAP → transformation → MFT   | Non couvert nativement                |
| **Mode Fichier — Import (Fichier → SAP)** | Fichier → parsing → OData/IDoc/RFC            | iFlow fichier → OData/IDoc               | Connector SAP → OData/IDoc             | Non couvert nativement                |
| **Mode MOM — Production (SAP → MOM)**     | API REST → message MOM (Kafka/Solace)         | Event Mesh / AMQP adapter → Solace/Kafka | Connector SAP → Boomi event → MOM      | Change Pointers → JSON → Solace/Kafka |
| **Mode MOM — Consommation (MOM → SAP)**   | Message MOM → transformation → OData/IDoc/RFC | Subscription → iFlow → OData/IDoc        | Event → Connector SAP → OData/IDoc     | JSON → IDoc/OData (bidirectionnel)    |
| **Mode API**                              | REST endpoints exposés                        | API Management + CPI                     | Boomi API Management                   | Non couvert                           |
| **Orchestration AUTOMIC**                 | Compatible (API REST, planification externe)  | Compatible (API REST, planification)     | Compatible (API REST, Boomi Scheduler) | Limité (événementiel uniquement)      |

### Couverture des interfaces SAP

| Interface SAP               | Custom (BTP)              | SAP IS (CPI)             | Boomi SAP               | ASAPIO ACI                  |
| --------------------------- | ------------------------- | ------------------------ | ----------------------- | --------------------------- |
| **OData v2/v4**             | Oui (extraction + envoi)  | Oui (adapter natif)      | Oui (connector natif)   | Non                         |
| **IDoc XML**                | Oui (`/sap/bc/idoc_xml`)  | Oui (IDoc adapter natif) | Oui (IDoc adapter)      | Oui (conversion on-the-fly) |
| **RFC/BAPI**                | Oui (via SAP JCo / PyRFC) | Oui (RFC adapter)        | Oui (RFC adapter)       | Non                         |
| **Enterprise Events (EEE)** | Via API ou Event Mesh     | Natif (Event Mesh)       | Via Solace/Kafka bridge | Via Change Pointers         |
| **Change Pointers**         | Non natif                 | Non natif                | Non natif               | Oui (détection native)      |

## Critères d'évaluation

L'étude comparative détaillée (`7 - Étude comparative.md`) évalue chaque solution selon les dimensions suivantes :

| Dimension                          | Description                                                           |
| ---------------------------------- | --------------------------------------------------------------------- |
| **Couverture fonctionnelle**       | Capacité à couvrir les 3 modes d'échange et les interfaces SAP        |
| **Maturité technique**             | Stabilité, qualité de la documentation, écosystème                    |
| **Évolutivité**                    | Capacité à évoluer avec les montées de version SAP (Clean Core)       |
| **Maintenabilité**                 | Facilité de maintenance, correction de bugs, mises à jour             |
| **Maîtrise interne**               | Niveau de compétence existant à la STIME, courbe d'apprentissage      |
| **Coût total de possession (TCO)** | Licences, infrastructure, développement, maintenance                  |
| **Compatibilité paysage**          | Intégration avec AUTOMIC, Boomi, DataStage, GoAnywhere, Solace, Kafka |
| **Administration**                 | Facilité de déploiement, monitoring, opérations quotidiennes          |
| **Sécurité**                       | Conformité aux exigences de sécurité (Vault, PKI, RBAC)               |
| **Performance**                    | Débit, latence, gestion des gros volumes                              |

## Références

* **Contexte et paysage** : `1 - Contexte et paysage applicatif.md`
* **Solution Custom** : `3 - Solution Custom - Connecteur SAP sur BTP.md`
* **Solution SAP IS** : `4 - Solution SAP Integration Suite.md`
* **Solution Boomi** : `5 - Solution Boomi SAP Connector.md`
* **Solution ASAPIO** : `6 - Solution ASAPIO ACI.md`
* **Étude comparative** : `7 - Étude comparative.md`
* **Documentation générique** : `../2 - Flux - Connecteur/1 - Vue d'ensemble des modes d'échange.md`
