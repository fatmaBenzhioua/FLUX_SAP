---
page_id: "5883691083"
title: 4 - Solution SAP Integration Suite (CPI)
---

[[_TOC_]]

# Solution SAP Integration Suite (CPI)

!!! info "Positionnement"
    Cette solution utilise la **plate-forme d'intégration native SAP** (Cloud Integration, Event Mesh, API Management) pour implémenter le connecteur SAP. C'est l'une des solutions évaluées dans le `2 - Panorama des solutions d'intégration SAP.md`.

## Présentation

**SAP Integration Suite** (anciennement SAP Cloud Platform Integration / CPI) est la plate-forme d'intégration cloud native de SAP. Elle regroupe :

* **Cloud Integration** (CPI) : moteur d'intégration par iFlows (flux graphiques)
* **SAP Advanced Event Mesh (AEM)** : broker événementiel (OEM Solace PubSub+)
* **API Management** : exposition et gouvernance d'APIs (cycle de vie complet, throttling, analytics)
* **Integration Advisor** : modélisation et mapping assisté par IA
* **Open Connectors** : connecteurs vers applications tierces
* **Edge Integration Cell** (EIC) : runtime on-premise/hybride (Kubernetes) pour exécuter les iFlows localement

### Connectivité S/4HANA On-Premise

Pour SAP S/4HANA 1909 on-premise, la connectivité passe par :

* **SAP Cloud Connector** : tunnel sécurisé entre le réseau d'entreprise et SAP BTP
* **Adaptateurs natifs** : IDoc, OData (v2/v4), RFC, SOAP, HTTP — tous disponibles en standard
* **AEM direct** : depuis 2025, l'AEM Adapter peut router le trafic directement vers les systèmes on-premise via SAP Cloud Connector
* **Configuration uniquement** : pas de développement custom (iFlows graphiques)

!!! info "S/4HANA 1909 on-premise — interfaces supportées"
    SAP S/4HANA 1909 on-premise supporte **toutes** les technologies d'intégration : IDoc, RFC/BAPI, OData, SOAP, REST. C'est un avantage par rapport à S/4HANA Cloud qui ne supporte que OData, SOAP et REST.

### Edge Integration Cell (EIC)

L'**Edge Integration Cell** est une option de déploiement hybride permettant d'exécuter les iFlows **on-premise** sur un cluster Kubernetes :

* **Plateformes** : Microsoft AKS, Amazon EKS, Red Hat OpenShift, SUSE Rancher, Google GKE
* **2025** : accès OData local, support HANA DB, Kubernetes partagé, Basic Auth
* **2026** : cloud connectors managés par le client, mode offline (48h), capacités B2B, instances multiples par cluster
* **Avantage** : réduit la dépendance au cloud SAP pour les traitements sensibles ou volumineux

### Nouveaux adaptateurs (2025-2026)

SAP Integration Suite enrichit continuellement son catalogue d'adaptateurs :

| Période  | Nouveaux adaptateurs                                                                                                                  |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| **2025** | AI, Google BigQuery, IBM MQ (JMS), Microsoft Azure Service Bus, Microsoft OneNote, MongoDB, Salesforce Pub/Sub, Shopify               |
| **2026** | Adobe Sign, Google Suite (Drive & Sheets), Microsoft Excel & Outlook, OFTP2, RosettaNet, Oracle, Salesforce Service & Marketing Cloud |

### Joule AI (2025-2026)

SAP intègre l'IA générative **Joule** dans Integration Suite :

* **2025** : découverte et réutilisation d'artefacts, génération d'étapes iFlow, optimisation de scripts Groovy
* **2026** : validation complète du design iFlow, génération d'iFlows entiers, agent de migration pour adapter modules et Java mapping, détection d'anomalies de taille de payload

## Couverture par mode d'échange

### Mode Fichier — Export (SAP → Fichier)

| Étape                      | Implémentation SAP IS                                    |
| -------------------------- | -------------------------------------------------------- |
| **Extraction des données** | Adapter OData v2/v4 → interrogation des vues OData SAP   |
| **Conversion de format**   | iFlow de transformation (Groovy/XSLT) → CSV, NDJSON, XML |
| **Compression**            | Script Groovy dans iFlow (gzip)                          |
| **Génération manifeste**   | Script Groovy dans iFlow                                 |
| **Dépôt MFT**              | Adapter SFTP → GoAnywhere                                |
| **Gestion segments**       | Implémentable via iFlow (boucle sur segments OData)      |
| **Watermark**              | Stockage dans Data Store (persistance CPI)               |

**Limites** :

* La logique de segmentation (TIMED-SEGMENT, HYBRID-SEGMENT, etc.) doit être entièrement réimplémentée dans les iFlows
* Le format Avro n'est pas dans le périmètre du connecteur (non supporté)
* Pas de gestion native des chunks/fragments — logique custom requise

### Mode Fichier — Import (Fichier → SAP)

| Étape                       | Implémentation SAP IS                |
| --------------------------- | ------------------------------------ |
| **Surveillance répertoire** | Adapter SFTP (polling)               |
| **Validation intégrité**    | Script Groovy (checksums MD5/SHA256) |
| **Validation structure**    | Script Groovy ou XSLT                |
| **Parsing**                 | Content Modifier + Groovy Script     |
| **Envoi vers SAP**          | Adapter IDoc, OData, ou RFC (natif)  |
| **Accusé de réception**     | iFlow de réponse → SFTP              |

**Forces** :

* Adapters IDoc et RFC natifs — pas de développement pour l'envoi vers SAP
* Gestion des erreurs intégrée (retry, alerting)

### Mode MOM — Production (SAP → MOM)

| Étape                     | Implémentation SAP IS                                              |
| ------------------------- | ------------------------------------------------------------------ |
| **Réception depuis SAP**  | Adapter IDoc (inbound), OData, HTTP                                |
| **Connexion AEM directe** | AEM Adapter → S/4HANA on-premise via Cloud Connector (depuis 2025) |
| **Event Add-on**          | Add-on installable sur S/4HANA pour intégration sans code avec AEM |
| **Création message MOM**  | iFlow transformation → headers, routing, payload                   |
| **Publication Solace**    | Adapter AMQP (connexion AEM/Solace)                                |
| **Publication Kafka**     | Adapter Kafka (disponible dans CPI)                                |
| **Corrélation**           | Headers personnalisés dans iFlow                                   |

**Forces** :

* AEM (Solace) intégré nativement à SAP Integration Suite
* **Connexion AEM directe** vers S/4HANA on-premise (depuis 2025 via Cloud Connector)
* **Event Add-on** pour S/4HANA : intégration sans code avec AEM
* Adapter AMQP avec connexion persistante TCP (depuis release 2510)

**Limites** :

* L'adapter Kafka est moins mature que l'adapter AMQP/AEM
* La logique de routage complexe (par flux, segment, type) doit être codée en Groovy

### Mode MOM — Consommation (MOM → SAP)

| Étape                   | Implémentation SAP IS                            |
| ----------------------- | ------------------------------------------------ |
| **Souscription**        | Adapter AMQP (Solace/AEM) ou Kafka               |
| **Transformation**      | iFlow Groovy/XSLT → format SAP                   |
| **Envoi vers SAP**      | Adapter IDoc, OData, RFC (natif)                 |
| **Accusé de réception** | Commit offset (Kafka) / ACK (Solace) automatique |

### Mode API

| Fonctionnalité            | Implémentation SAP IS                                               |
| ------------------------- | ------------------------------------------------------------------- |
| **Exposition REST**       | API Management (proxy, throttling, analytics, cycle de vie complet) |
| **Consommation APIs SAP** | Adapter OData/HTTP natif                                            |
| **Authentification**      | OAuth2, certificats, API Key (natif)                                |
| **Rate limiting**         | Quota Policy (appels/période) + Spike Arrest (protection DoS)       |

## Compatibilité paysage existant

| Composant          | Compatibilité                                                                                                                             |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------- |
| **AUTOMIC**        | **Excellent** — **agent SAP Integration Suite dédié** pour AUTOMIC (déclenchement direct d'iFlows, monitoring centralisé, SLA management) |
| **Boomi**          | Peut coexister (Boomi pour transformation, SAP IS pour connectivité SAP)                                                                  |
| **DataStage PX**   | Indirect (via fichiers ou Kafka)                                                                                                          |
| **GoAnywhere MFT** | Compatible (adapter SFTP natif)                                                                                                           |
| **Solace**         | **Excellent** (AEM = Solace OEM, adapter AMQP natif, connexion directe S/4HANA on-prem)                                                   |
| **Kafka**          | Bon (adapter Kafka disponible)                                                                                                            |

!!! info "AUTOMIC — Agent SAP Integration Suite"
    AUTOMIC dispose d'un **agent dédié SAP Integration Suite** (Java JAR) qui s'installe sur un serveur connecté à l'Automic Automation Engine. Cet agent permet de :

    * **Déclencher des iFlows** directement depuis AUTOMIC (avec passage de paramètres JSON)
    * **Centraliser l'orchestration** : scheduling, monitoring, SLA, reporting et audit dans AUTOMIC
    * **Réduire le rôle de SAP IS à l'exécution** — toute l'orchestration reste dans AUTOMIC

    L'intégration est **certifiée SAP** pour les environnements RISE with SAP.

## Forces et limites

**Forces** :

* **Connectivité SAP native** (IDoc, OData, RFC) — aucun développement requis pour l'envoi/réception SAP
* **AEM/Solace intégré nativement** — connexion directe S/4HANA on-premise depuis 2025
* **Support SAP officiel** et roadmap alignée avec S/4HANA
* **Monitoring intégré** (Operations Cockpit) + monitoring AEM via SAP Cloud ALM (2026)
* **Modèle iFlow graphique** — accessible aux intégrateurs non-développeurs
* **SAP Cloud Connector** pour connectivité on-premise sécurisée
* **Edge Integration Cell** — option de runtime on-premise/hybride (Kubernetes)
* **Agent AUTOMIC dédié** — orchestration native depuis AUTOMIC (certifié SAP)
* **Joule AI** — assistance IA pour la génération et l'optimisation d'iFlows (2025-2026)
* **15+ nouveaux adaptateurs** (2025-2026) dont IBM MQ, Azure Service Bus, Google BigQuery

**Limites** :

* **Coût de licence** élevé (SAP Integration Suite est un produit commercial SAP)
* **Dépendance cloud SAP** — nécessite SAP BTP (sauf EIC pour le runtime on-premise)
* **Logique custom complexe** : les segments, chunks, watermark, formats normalisés doivent être implémentés en Groovy dans les iFlows
* **Format Avro hors périmètre** : non retenu pour le connecteur SAP
* **Moins flexible** qu'un développement custom pour la logique métier complexe
* **Debugging difficile** : les iFlows sont des boîtes noires (traces limitées)
* **Pas de frontend** : pas d'interface web de pilotage native (nécessite un développement séparé)
* **Nouvelle compétence** : les équipes STIME n'ont pas d'expertise SAP IS (iFlows, Groovy)

## Références

* **SAP Integration Suite** : plate-forme d'intégration SAP BTP
* **SAP Cloud Connector** : tunnel sécurisé on-premise → BTP
* **SAP Advanced Event Mesh (AEM)** : version OEM Solace PubSub+ intégrée SAP IS
* **Edge Integration Cell** : runtime on-premise/hybride sur Kubernetes
* **Automic SAP Integration Suite Agent** : agent dédié pour orchestration AUTOMIC → SAP IS
* **Panorama des solutions** : `2 - Panorama des solutions d'intégration SAP.md`
* **Étude comparative** : `7 - Étude comparative.md`
