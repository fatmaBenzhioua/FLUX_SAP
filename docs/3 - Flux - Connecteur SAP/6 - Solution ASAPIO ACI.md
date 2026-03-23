---
page_id: "5884346449"
title: 6 - Solution ASAPIO ACI
---

[[_TOC_]]

# Solution ASAPIO ACI

!!! info "Positionnement"
    Cette solution utilise l'add-on ABAP **ASAPIO ACI** installé directement sur le système SAP pour le streaming événementiel vers les brokers de messages. C'est l'une des solutions évaluées dans le `2 - Panorama des solutions d'intégration SAP.md`.

## Présentation

**ASAPIO ACI (Advanced Connector for Integration)** est un add-on ABAP installé directement sur le système SAP S/4HANA. Il détecte les modifications de données en temps réel via les **Change Pointers** SAP et les publie automatiquement vers des brokers de messages (Solace, Kafka, et de nombreuses autres cibles).

### Caractéristiques principales

* **Installation** : add-on ABAP installé dans le système SAP (transport ABAP via SE09/STMS)
* **Version** : 9.x (dernière release : février 2026)
* **Détection** : utilise les SAP Change Pointers, Business Object Events, et IDoc pour identifier automatiquement les modifications
* **Conversion** : IDoc → JSON on-the-fly (sans étape XML intermédiaire)
* **Transport** : HTTP POST via SAP ICM, AMQP (ABAP daemon), ou **protocole Kafka TCP/IP direct** (depuis octobre 2025)
* **Bidirectionnel** : production et consommation de messages
* **Modes de traitement** : événementiel temps réel **et** batch (Packed-Load avec multi-threading)
* **Sans code** : configuration uniquement, aucun développement ABAP requis
* **Topics hiérarchiques** : composition automatique des topics à partir des métadonnées SAP
* **Séquencement** : garantie d'ordre des messages par objet
* **Monitoring** : interface de monitoring intégrée (Change Pointers tab) + intégration SAP Cloud ALM

### Brokers et cibles supportés

| Cible | Protocole | Support |
| --- | --- | --- |
| **Solace PubSub+** | HTTP POST, AMQP | **Référence** (partenariat ASAPIO/Solace) |
| **Confluent / Apache Kafka** | **Protocole Kafka TCP/IP direct** (depuis oct. 2025), REST Proxy | **Excellent** (plus de REST Proxy requis sur S/4HANA) |
| **SAP Advanced Event Mesh (AEM)** | AMQP | Supporté |
| **AWS** | EventBridge, SNS, SQS | Supporté |
| **Microsoft Azure** | Service Bus, Event Hub, Event Grid, Fabric, Power Platform, Teams | Supporté |
| **Google Cloud Pub/Sub** | HTTP | Supporté |
| **StreamSets** | REST | Supporté |
| **SAP Ariba** | REST | Supporté |
| **Tout endpoint REST** | HTTP/HTTPS | Supporté |

!!! info "Évolution majeure octobre 2025"
    Depuis la release d'octobre 2025, ASAPIO supporte la **connectivité Kafka TCP/IP directe** (protocole natif Kafka) sur les systèmes S/4HANA — plus besoin de REST Proxy Kafka. C'est un changement significatif pour les performances et la simplicité de déploiement.

### Versions et maturité

| Version | Date | Nouveautés clés |
| --- | --- | --- |
| Premières versions | — | Streaming événementiel via Change Pointers, HTTP POST |
| AMQP (ABAP daemon) | Release 2510 | Communication AMQP native depuis ABAP |
| **v9.x — Mai 2025** | Mai 2025 | Améliorations diverses |
| **v9.x — Octobre 2025** | Octobre 2025 | **Kafka TCP/IP direct** (sans REST Proxy), CDS View Entity dans Event Studio, 35 RAP business objects |
| **v9.x — Février 2026** | Février 2026 | RAP event linkage (configuration legacy GUI), custom log handling (Active Alerting) |

### Versions SAP supportées

* **Minimum** : SAP NetWeaver ABAP 7.31+
* **Systèmes** : SAP ECC, S/4HANA, BW, HCM et tout système ABAP-based
* **SAP S/4HANA 1909** (SAP Noé) : **compatible** (dans la plage supportée)

### S/4HANA RAP Events (nouveauté 2025)

Depuis octobre 2025, ASAPIO supporte les **RAP business objects** de S/4HANA :

* **35 RAP business objects** prédéfinis dans Event Studio
* Support des **CDS View Entities** pour la définition d'événements
* Lien d'événements RAP configurable depuis la GUI legacy (février 2026)
* Alignement avec la stratégie **Clean Core** de SAP (RAP est le modèle de programmation cible S/4HANA)

## Couverture par mode d'échange

### Mode Fichier — Export (SAP → Fichier)

!!! warning "Non couvert nativement"
    ASAPIO ACI est conçu pour le **streaming événementiel**, pas pour l'export de fichiers batch. Le Mode Fichier (extraction OData → CSV/NDJSON → MFT) n'est pas dans le périmètre d'ASAPIO.

**Contournement possible** : Les messages produits par ASAPIO sur Solace/Kafka pourraient être consommés par un composant tiers (Boomi, custom) qui les écrit en fichiers. Cela introduit une complexité supplémentaire et ne couvre pas l'extraction OData batch.

### Mode Fichier — Import (Fichier → SAP)

!!! warning "Non couvert nativement"
    Même constat — ASAPIO ne gère pas l'import de fichiers depuis MFT. La réception de fichiers, le parsing CSV/NDJSON, la validation et l'envoi vers SAP ne sont pas dans son périmètre.

### Mode MOM — Production (SAP → MOM)

| Étape | Implémentation ASAPIO |
| --- | --- |
| **Détection modifications** | Change Pointers SAP (automatique), Business Object Events, RAP Events |
| **Conversion IDoc** | IDoc → **JSON** on-the-fly (dans SAP) |
| **Publication Solace** | HTTP POST ou AMQP → Solace PubSub+ |
| **Publication Kafka** | **Protocole Kafka TCP/IP direct** (S/4HANA) ou REST Proxy |
| **Publication multi-cibles** | AWS, Azure, Google Cloud, REST endpoints |
| **Topics hiérarchiques** | Composition automatique depuis métadonnées SAP (conversion custom possible) |
| **Corrélation** | Headers personnalisés (IDoc number, message type, etc.) |
| **Séquencement** | Garantie d'ordre par objet |

**C'est le point fort d'ASAPIO** — streaming événementiel natif depuis SAP.

**Modes de traitement** :

* **Événementiel (temps réel)** : messages envoyés immédiatement au moment de la modification SAP
* **Batch (Packed-Load)** : traitement par lots avec multi-threading sur groupes de serveurs SAP — micro-batching disponible

**Forces pour ce mode** :

* Détection automatique des modifications sans développement ABAP
* Conversion IDoc → JSON sans étape XML intermédiaire
* Topics Solace/Kafka enrichis avec métadonnées SAP
* Configuration uniquement, pas de code
* **Protocole Kafka natif TCP/IP** (octobre 2025) — performances optimales
* Multi-threading sur groupes de serveurs SAP pour le mode batch
* Séquencement garanti par objet

**Limites pour ce mode** :

* Produit exclusivement du **JSON** — pas d'Avro natif
* La sérialisation Avro nécessite une étape supplémentaire (Schema Registry côté broker)
* Pas de support du format de messages MOM normalisé (headers standardisés définis dans `../2 - Flux - Connecteur/Annexe 01 - Format messages MOM.md`) — format ASAPIO propriétaire

### Mode MOM — Consommation (MOM → SAP)

| Étape | Implémentation ASAPIO |
| --- | --- |
| **Souscription** | AMQP (Solace), Kafka TCP/IP, ou HTTP polling |
| **Transformation** | JSON → IDoc ou OData (dans SAP) |
| **Envoi vers SAP** | Appel direct des fonctions SAP (interne à SAP) |
| **Acknowledgment** | Automatique après traitement réussi |

**Limites** :

* La consommation est moins documentée et moins mature que la production
* Le format des messages entrants doit correspondre au format ASAPIO attendu

### Mode API

!!! warning "Non couvert"
    ASAPIO ne propose pas d'exposition d'API REST ni de gestion de pagination/rate limits. Ce mode n'est pas dans son périmètre.

## Compatibilité paysage existant

| Composant | Compatibilité |
| --- | --- |
| **AUTOMIC** | **Limité** — ASAPIO est événementiel (Change Pointers), pas orchestrable par AUTOMIC en mode batch. Le mode Packed-Load peut être déclenché par job SAP, mais l'intégration AUTOMIC reste indirecte |
| **Boomi** | Indirect (Boomi consomme les messages produits par ASAPIO sur Solace/Kafka) |
| **DataStage PX** | Indirect (via Kafka — protocole TCP/IP direct depuis oct. 2025) |
| **GoAnywhere MFT** | **Non compatible** (ASAPIO ne gère pas les fichiers) |
| **Solace** | **Excellent** (partenariat ASAPIO/Solace, intégration native AMQP) |
| **Kafka** | **Excellent** (protocole Kafka TCP/IP direct depuis oct. 2025) |

## Forces et limites

**Forces** :

* **Détection native** des modifications SAP via Change Pointers — pas de polling OData
* **Conversion IDoc → JSON** on-the-fly sans étape intermédiaire
* **Zéro code** : configuration ABAP uniquement
* **Temps réel** : latence minimale (détection au moment de la modification)
* **Partenariat Solace** : intégration optimisée avec Solace PubSub+
* **Kafka TCP/IP direct** (depuis octobre 2025) — performances Kafka sans REST Proxy
* **Multi-cibles** : Solace, Kafka, AWS, Azure, Google Cloud, REST — bien plus qu'un simple connecteur Solace
* **Topics enrichis** : métadonnées SAP automatiquement injectées dans les topics
* **Mode batch** : Packed-Load avec multi-threading pour les traitements par lots
* **Séquencement** : garantie d'ordre des messages par objet
* **RAP Events** : alignement avec la stratégie Clean Core S/4HANA (35 RAP business objects)
* **SAP Cloud ALM** : monitoring central intégré
* **Produit actif** : releases régulières (dernière : février 2026)

**Limites** :

* **Couverture partielle** : Mode MOM uniquement — pas de Mode Fichier ni Mode API
* **JSON uniquement** : pas de formats normalisés CSV/NDJSON/XML
* **Add-on tiers payant** : licence séparée (tarification sur devis — disponible sur SAP Store, AWS et Azure Marketplace)
* **Installation SAP** : nécessite un transport ABAP sur le système SAP (impact potentiel sur le core)
* **Format propriétaire** : les messages ne respectent pas le format standardisé MOM défini dans la documentation générique
* **Non orchestrable par AUTOMIC** en mode batch/fichier (uniquement événementiel ou job SAP)
* **Pas de frontend de pilotage** : monitoring via ASAPIO UI dans SAP ou SAP Cloud ALM, pas d'interface web autonome
* **Dépendance fournisseur** : maintenance et support dépendent d'ASAPIO (société tierce)

## Références

* **ASAPIO ACI** : add-on ABAP pour streaming SAP → Solace/Kafka/multi-cibles
* **SAP Change Pointers** : mécanisme natif SAP de détection des modifications
* **Panorama des solutions** : `2 - Panorama des solutions d'intégration SAP.md`
* **Étude comparative** : `7 - Étude comparative.md`
* **Format messages MOM** : `../2 - Flux - Connecteur/Annexe 01 - Format messages MOM.md`
