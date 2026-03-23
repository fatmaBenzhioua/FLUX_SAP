---
page_id: "5883986013"
title: 1 - Contexte et paysage applicatif
---

[[_TOC_]]

# Contexte et paysage applicatif

## Objectif de l'étude

Cette étude comparative évalue les **solutions disponibles pour intégrer SAP S/4HANA** avec les systèmes cibles de l'entreprise, dans le cadre de la mise en place des connecteurs d'applications définis dans la documentation générique (`../2 - Flux - Connecteur/`).

L'étude couvre les cas d'usage suivants :

* **Échanges événementiels temps réel** (Enterprise Events, IDocs)
* **Transmission différentielle cyclique** (delta sur 24h par exemple)
* **Chargement initial massif** (bulk de 10+ milliards d'enregistrements)
* **Cas d'usage spécifiques** (tests, simulations, audits)
* **Évolution future vers les APIs et événements SAP modernes**

Ce document intègre les spécificités de **SAP S/4HANA 1909 on-premise** et ses capacités d'intégration natives, ainsi que les évolutions vers les versions plus récentes.

## Paysage applicatif existant

### Panorama des solutions en place

L'entreprise dispose du paysage d'intégration suivant, qui constitue le cadre de contraintes pour le choix de la solution :

| Composant                | Solution       | Rôle                                                                          | Contrainte                                   |
| ------------------------ | -------------- | ----------------------------------------------------------------------------- | -------------------------------------------- |
| **Orchestrateur**        | AUTOMIC        | Chef d'orchestre des traitements — planification, ordonnancement, supervision | Doit rester le point central d'orchestration |
| **Couche d'intégration** | Boomi          | Transformation, mapping, enrichissement des données                           | Plate-forme d'intégration standard           |
| **ETL**                  | DataStage PX   | Fonctions de masse ETL, chargements volumineux                                | Traitement batch gros volumes                |
| **MFT**                  | GoAnywhere MFT | Transfert sécurisé de fichiers (SFTP)                                         | Seul MFT autorisé                            |
| **MOM 1**                | Solace PubSub+ | Broker de messages événementiels                                              | Événementiel temps réel                      |
| **MOM 2**                | Apache Kafka   | Broker de messages à haute capacité                                           | Streaming, rétention, analytics              |

### Quelques applications cibles

| Application  | Technologie              | Description                                                     |
| ------------ | ------------------------ | --------------------------------------------------------------- |
| **SAP Noé**  | SAP S/4HANA Version 1909 | ERP pour l'Équipement de la Maison                              |
| **Reflex**   | WMS Reflex               | WMS : gestion opérationnelle des flux physiques dans l'entrepôt |
| **Nosica**   | PeopleSoft               | Outil comptable et financier groupe des sociétés « amonts »     |
| **Mercalys** | Mercalys                 | Logiciel de gestion commerciale des points de vente             |

!!! info "Priorité"
    Le connecteur SAP est prioritaire et sert de référence. Les autres connecteurs (Reflex, Nosica, Mercalys) suivront le même format standardisé défini dans `../2 - Flux - Connecteur/`.

### Contraintes architecturales

* **AUTOMIC** reste le chef d'orchestre de tous les traitements (planification, ordonnancement, supervision). Toute solution retenue doit être compatible avec l'orchestration AUTOMIC.
* **GoAnywhere MFT** est le seul MFT autorisé pour le transfert sécurisé de fichiers.
* **Boomi** est la couche d'intégration standard (mapping, transformation, enrichissement).
* **DataStage PX** assure les traitements ETL de masse.
* Les formats d'échange normalisés (CSV, NDJSON, Avro, XML, manifest.json) définis dans `../2 - Flux - Connecteur/` sont obligatoires.

## Environnement cible

Cette étude se concentre sur un environnement **on-premise** avec les contraintes suivantes :

* **SAP S/4HANA 1909** déployé sur infrastructure interne
* **Réseau d'entreprise** avec contrôles de sécurité stricts
* **Gouvernance IT** traditionnelle avec processus de validation
* **Intégration** avec les systèmes existants de l'entreprise
* **Pas de dépendance cloud** pour les composants critiques (possibilité de déploiement hybride)

## Capacités d'intégration SAP S/4HANA 1909

SAP S/4HANA 1909 introduit des capacités d'intégration modernes par rapport aux versions antérieures :

* **Enterprise Event Enablement (EEE)** : Framework d'événements natif (disponible mais très limité en 1909 — quelques événements seulement)
* **APIs OData v2/v4** : Catalogue d'APIs standardisées
* **Change Documents** : Framework amélioré de suivi des modifications
* **SAP HANA Database** : Capacités in-memory pour gros volumes
* **Connectivité Cloud** : Support SAP Cloud Platform Integration
* **IDoc XML** : Endpoint `/sap/bc/idoc_xml` pour export/import IDoc structurés via HTTP

## Évolutions SAP vers les principes Clean Core

SAP a fortement évolué depuis 2019 vers une approche moderne centrée sur :

* Les **API REST/OData standardisées** (via SAP API Hub)
* Les **événements business** (Business Partner Created, etc.)
* L'usage de **SAP Event Mesh** (ex-Enterprise Messaging)
* Les principes **"Keep the Core Clean"** (réduction des développements ABAP custom)

Un connecteur moderne peut donc :

* Écouter les IDocs classiques (compatibilité rétro)
* Utiliser Enterprise Event Enablement pour les événements natifs
* Enrichir dynamiquement via **APIs OData SAP**
* Préparer la migration vers SAP Integration Suite

> **Exemple** : Un IDoc Business Partner reçu peut être enrichi avec l'**API A_BusinessPartner** avant publication vers le système cible.

## Patterns d'intégration recommandés

Les patterns suivants exploitent les capacités spécifiques de SAP S/4HANA et constituent une proposition de standardisation pour une logique API-first :

| Pattern API           | Description fonctionnelle                                       | Usage recommandé                             | Exemple d'implémentation                   |
| --------------------- | --------------------------------------------------------------- | -------------------------------------------- | ------------------------------------------ |
| `EEE_EVENT_STREAMING` | Utilisation native du framework Enterprise Event Enablement     | Événements business temps réel               | Configuration EEE + Event Mesh             |
| `API_BATCH_PULL`      | Interrogation SAP via APIs OData exposées selon planning        | Export périodique données référentielles     | `/API_PRODUCT_SRV`, `/API_SALES_ORDER_SRV` |
| `API_EVENT_PUSH`      | SAP pousse les événements vers le connecteur (webhook/outbound) | Push temps réel objets créés/modifiés        | Enterprise Events + HTTP outbound          |
| `API_DELTA_PULL`      | Récupération données modifiées depuis instant donné             | Synchronisation différentielle performante   | Filtres `LastChangedDateTime` OData        |
| `IDOC_RFC_LISTENER`   | Réception IDocs via RFC (compatibilité rétro)                   | Migration progressive, systèmes legacy       | SAP JCo RFC Server                         |
| `API_CDS_ODATA`       | Exposition des vues CDS via OData pour gros volumes              | Initialisation massive, rapports analytiques | CDS Views exposées via OData               |
| `API_ASYNC_EXPORT`    | SAP remplit une table d'attente, connecteur lit en asynchrone   | Débits élevés, traitement découplé           | CDS View exposée via OData                 |
| `API_STAGING_EXPORT`  | SAP stocke en staging, extraction par API personnalisée         | Cas très volumineux ou besoin de découplage  | Table Z + API CDS/RAP                      |

## Types de fonctionnement pour l'intégration

| Mode de fonctionnement      | Description                                    | Exemple de volume | Fréquence       | Technologies recommandées               |
| --------------------------- | ---------------------------------------------- | ----------------- | --------------- | --------------------------------------- |
| **Événementiel temps réel** | Enterprise Events + IDocs critiques            | Faible à moyen    | Continu         | EEE + Event Mesh, RFC Listener          |
| **Différentiel cyclique**   | APIs OData avec filtres temporels              | Moyen             | 1x/jour ou plus | OData APIs, Change Documents            |
| **Initialisation massive**  | Export CDS Views, APIs batch, ou IDocs massifs | Très élevé (10M+) | Unique ou rare  | HANA Direct Access, Parallel Processing |
| **Simulation / test**       | Rejeu événements, appel APIs manuel            | Faible            | Manuel          | APIs OData, Mock Events                 |

## Références

* **Panorama des solutions** : `2 - Panorama des solutions d'intégration SAP.md`
* **Documentation générique des connecteurs** : `../2 - Flux - Connecteur/1 - Vue d'ensemble des modes d'échange.md`
