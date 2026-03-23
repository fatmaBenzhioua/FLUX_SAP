---
page_id: "5883068478"
title: Annexe 04 - Autres solutions d'intégration SAP écartées
---

[[_TOC_]]

# Autres solutions d'intégration SAP écartées

## Objectif

Ce document recense les **solutions d'intégration SAP S/4HANA** identifiées lors de l'étude mais **non retenues** pour l'analyse détaillée. Pour chaque solution, les raisons d'exclusion sont expliquées au regard du paysage applicatif existant (AUTOMIC, Boomi, DataStage PX, GoAnywhere MFT, Solace, Kafka) et des modes d'échange requis (Mode Fichier, Mode MOM).

!!! info "Contexte"
    L'étude comparative (`7 - Étude comparative.md`) évalue quatre solutions : Custom BTP, SAP Integration Suite, Boomi for SAP (aXis) et ASAPIO ACI. Les solutions listées ci-dessous ont été écartées car elles sont **redondantes avec le paysage existant**, **trop partielles** dans leur couverture, ou **insuffisamment pertinentes** pour le contexte d'entreprise.

## Solutions potentiellement pertinentes

Ces solutions présentent un intérêt technique mais n'ont pas été retenues pour des raisons de pertinence contextuelle.

### SNP Glue (Kyano Glue) — SNP Group

**Type** : add-on ABAP installé dans SAP (CDC / streaming)

**Description** : add-on ABAP certifié SAP qui fournit du CDC (Change Data Capture) par réplication trigger-based. Streaming de données en quasi temps-réel vers 40+ cibles dont Kafka, Solace, AWS, Azure, Google Cloud.

**Couverture des modes d'échange** :

| Mode | Couverture | Commentaire |
| --- | --- | --- |
| **Mode Fichier (export)** | Partiel | Export CSV/JSON possible mais pas sa force principale |
| **Mode Fichier (import)** | Non | Outil d'extraction, pas d'import fichier vers SAP |
| **Mode MOM (SAP → MOM)** | Excellent | Kafka + Solace + 40 cibles nativement |
| **Mode MOM (MOM → SAP)** | Limité | Principalement unidirectionnel (extraction/CDC) |

**Forces** :

* Concurrent direct d'ASAPIO ACI avec une couverture de cibles plus large (40+ connecteurs)
* Support natif Solace **et** Kafka
* CDC avec capture delta en quasi temps-réel au niveau ABAP
* Certifié SAP, pas de middleware intermédiaire nécessaire
* Support des scénarios batch/full-load en plus du CDC

**Raison d'exclusion** : partage les mêmes limites qu'ASAPIO (add-on ABAP, problématique Clean Core) et reste principalement **unidirectionnel** (extraction/CDC). La couverture bidirectionnelle MOM (consommation depuis Solace/Kafka vers SAP) est insuffisante. ASAPIO ACI, déjà évalué dans l'étude, couvre le même périmètre avec un positionnement plus mature sur le marché SAP.

!!! note "Candidat alternatif"
    SNP Glue reste le concurrent le plus crédible d'ASAPIO ACI. Si ASAPIO devait être écarté, SNP Glue mériterait une évaluation détaillée.

### INIT Software — Kafka Connect ODP Source Connector

**Type** : connecteur Kafka Connect (pas d'add-on ABAP)

**Description** : connecteur Kafka Connect qui utilise l'API **ODP** (Operational Data Provisioning) v2.0 de SAP pour extraire des données vers des topics Kafka. Supporte les DataSources SAPI, vues HANA, InfoProviders BW, SLT et vues CDS ABAP. Gold-verified sur Confluent Hub.

**Couverture des modes d'échange** :

| Mode | Couverture | Commentaire |
| --- | --- | --- |
| **Mode Fichier** | Non | Connecteur Kafka uniquement |
| **Mode MOM (SAP → Kafka)** | Excellent | Full replication, CDC/delta, exactly-once delivery |
| **Mode MOM (Kafka → SAP)** | Non | Source-only (unidirectionnel SAP → Kafka) |
| **Mode MOM (Solace)** | Non | Kafka uniquement, nécessiterait un bridge Kafka-Solace |

**Forces** :

* **Pas d'add-on ABAP** — utilise l'API ODP standard de SAP (aligné Clean Core)
* Intégration native Kafka Connect — s'intègre parfaitement dans un écosystème Kafka
* CDC/delta via les delta queues ODP
* Léger et ciblé

**Raison d'exclusion** : couverture trop partielle — uniquement SAP → Kafka, pas de Mode Fichier, pas de Solace, pas de consommation. Ne peut pas constituer une solution autonome. Pourrait être un **composant complémentaire** dans une architecture hybride.

### Apache Camel — SAP Component (Red Hat / open-source)

**Type** : framework d'intégration open-source

**Description** : framework Java avec un composant SAP supportant RFC et IDoc. Disponible en version commerciale (Red Hat build of Apache Camel) ou communautaire. 300+ composants dont Kafka et Solace (via JMS/AMQP). Déployable en microservices sur Kubernetes/OpenShift.

**Couverture des modes d'échange** :

| Mode | Couverture | Commentaire |
| --- | --- | --- |
| **Mode Fichier** | Bon | Composants file/SFTP + composant SAP |
| **Mode MOM (SAP → MOM)** | Bon | Composants Kafka et Solace (JMS/AMQP) |
| **Mode MOM (MOM → SAP)** | Bon | Bidirectionnel via composants Kafka/Solace |

**Forces** :

* Gratuit (open-source), pas de coût de licence
* Très flexible, 300+ composants
* Déployable en microservices sur Kubernetes
* Pas de vendor lock-in

**Raison d'exclusion** : conceptuellement **similaire à la solution Custom BTP** déjà évaluée (développement Java/Spring Boot). Apache Camel est un framework, pas un produit — il nécessite le même effort de développement et de maintenance. Il pourrait servir de base technique pour la solution Custom, mais ne constitue pas une solution distincte dans l'étude comparative.

## Solutions écartées — Redondantes avec le paysage existant

Ces solutions sont des plates-formes iPaaS ou ETL qui font **doublon avec Boomi ou DataStage PX** déjà présents dans le paysage applicatif. Introduire une plate-forme supplémentaire créerait une complexité de gouvernance injustifiable.

### MuleSoft Anypoint Platform (Salesforce)

**Type** : iPaaS complet avec connecteurs SAP certifiés (JCo, OData, SOAP)

**Couverture** : excellente sur les trois modes (Fichier, MOM, API). Connecteurs natifs Solace et Kafka. API Management intégré.

**Raison d'exclusion** : **redondant avec Boomi**. Introduire un 2ème iPaaS dans le paysage est injustifiable en termes de coût (licence parmi les plus élevées du marché) et de gouvernance. Ne se justifierait que dans un scénario de remplacement complet de Boomi.

### Informatica PowerCenter / IDMC

**Type** : plate-forme ETL/ELT entreprise avec PowerExchange for SAP NetWeaver

**Couverture** : excellente en Mode Fichier (ETL mature, transformations complexes). Limitée en Mode MOM (batch-oriented).

**Raison d'exclusion** : **redondant avec DataStage PX** pour l'ETL. Infrastructure lourde (serveur PowerCenter, repository, agents). Ne se justifierait que dans un scénario de remplacement de DataStage.

### Workato — SAP RFC Connector

**Type** : iPaaS cloud avec connecteur SAP RFC certifié (IDoc, BAPI, RFC)

**Couverture** : Mode Fichier et Mode MOM (Kafka) supportés. Agent on-premise léger.

**Raison d'exclusion** : **redondant avec Boomi**. Plate-forme iPaaS concurrente, même problématique de gouvernance.

### SnapLogic — SAP S/4HANA Snap Pack

**Type** : iPaaS cloud avec Snap Pack SAP S/4HANA (CRUD via OData)

**Raison d'exclusion** : **redondant avec Boomi**. Capacités MOM limitées.

### Jitterbit Harmony — SAP Connector

**Type** : iPaaS cloud, certifié SAP pour S/4HANA (IDoc/BAPI/RFC)

**Raison d'exclusion** : **redondant avec Boomi**. Écosystème plus restreint.

### IBM App Connect

**Type** : plate-forme d'intégration (successeur d'IBM Integration Bus / WebSphere Message Broker)

**Couverture** : bonne en Mode MOM (héritage MQ/IIB). Connectivité SAP via RFC.

**Raison d'exclusion** : **redondant avec Boomi**. Infrastructure lourde, compétences IBM spécifiques requises, parts de marché en déclin face aux iPaaS cloud.

## Solutions écartées — Couverture insuffisante

Ces solutions ne couvrent qu'un sous-ensemble des modes d'échange requis ou présentent des prérequis incompatibles avec le paysage existant.

### Azure Logic Apps — SAP Connector (Microsoft)

**Type** : service d'intégration cloud Azure avec connecteur SAP natif (NCo, IDoc, BAPI, RFC)

**Couverture** : Mode Fichier possible (Azure Blob/SFTP). Mode MOM limité (Azure Service Bus, pas de Solace natif).

**Raison d'exclusion** : le paysage applicatif n'est **pas centré Azure**. L'infrastructure de messaging repose sur Solace et Kafka, pas sur Azure Service Bus. Le gateway on-premise ajoute latence et complexité.

### SAP Data Services (BODS)

**Type** : outil ETL SAP (IDoc, BAPI/RFC, extraction de tables ABAP)

**Couverture** : bon en Mode Fichier (batch ETL). Pas de Mode MOM (batch uniquement).

**Raison d'exclusion** : **batch uniquement**, pas de streaming/temps-réel. Redondant avec DataStage PX. Progressivement remplacé par SAP DataSphere.

### Theobald Software — Xtract Universal / Xtract Core

**Type** : outil d'extraction SAP Windows (RFC, tables, BAPIs, ODP, BW)

**Couverture** : Mode Fichier export uniquement (CSV, JSON vers 20+ destinations). Pas de Mode MOM.

**Raison d'exclusion** : **unidirectionnel** (extraction uniquement). Pas de Mode MOM, pas d'import fichier vers SAP. Déploiement Windows uniquement.

### Advantco — Kafka Adapter pour SAP PO/CPI/SDI

**Type** : adaptateur Kafka intégré au SAP Adapter Framework

**Couverture** : Mode MOM Kafka bidirectionnel. Pas de Mode Fichier.

**Raison d'exclusion** : **nécessite SAP PI/PO** comme prérequis. Si SAP PI/PO n'est pas dans le paysage, l'infrastructure supplémentaire rend cette option impraticable. Kafka uniquement (pas de Solace).

### Celigo — SAP Connector

**Type** : iPaaS cloud orienté SaaS-to-SaaS

**Raison d'exclusion** : connecteur SAP principalement HTTP/API (pas de RFC/IDoc natif). Support on-premise limité via agent. Non adapté à un contexte d'intégration entreprise S/4HANA on-premise.

## Synthèse

| Solution | Mode Fichier | Mode MOM (SAP→) | Mode MOM (→SAP) | Add-on ABAP | Raison d'exclusion principale |
| --- | --- | --- | --- | --- | --- |
| **SNP Glue** | Partiel | Excellent | Limité | Oui | Similaire à ASAPIO, unidirectionnel |
| **INIT ODP Connector** | Non | Excellent (Kafka) | Non | Non | Trop partiel (Kafka unidirectionnel) |
| **Apache Camel** | Bon | Bon | Bon | Non | Similaire à Custom BTP (framework) |
| **MuleSoft** | Excellent | Excellent | Excellent | Non | Redondant avec Boomi |
| **Informatica** | Excellent | Partiel | Partiel | Non | Redondant avec DataStage PX |
| **Workato** | Bon | Bon | Bon | Non | Redondant avec Boomi |
| **Azure Logic Apps** | Partiel | Limité | Limité | Non | Paysage non centré Azure |
| **IBM App Connect** | Bon | Bon | Bon | Non | Redondant avec Boomi |
| **SAP BODS** | Bon | Non | Non | Non | Batch uniquement, redondant DataStage |
| **Theobald Xtract** | Export seul | Non | Non | Non | Unidirectionnel, pas de MOM |
| **Advantco** | Non | Kafka seul | Kafka seul | Non | Nécessite SAP PI/PO |
| **SnapLogic** | Bon | Limité | Limité | Non | Redondant avec Boomi |
| **Jitterbit** | Bon | Bon | Bon | Non | Redondant avec Boomi |
| **Celigo** | Limité | Limité | Limité | Non | Pas de RFC/IDoc natif |

## Références

* **Panorama des solutions retenues** : `2 - Panorama des solutions d'intégration SAP.md`
* **Étude comparative** : `7 - Étude comparative.md`
