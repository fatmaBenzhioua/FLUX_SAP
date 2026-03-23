---
page_id: "5883887680"
title: 5 - Solution Boomi for SAP (aXis)
---

[[_TOC_]]

# Solution Boomi for SAP (aXis)

!!! info "Positionnement"
    Cette solution utilise le **nouveau connecteur Boomi for SAP** (anciennement Boomi aXis for SAP, développé par Invixo) pour implémenter l'intégration SAP. Contrairement à l'ancien connecteur JCo, il s'agit d'un **add-on ABAP installé directement dans SAP** qui expose les données via REST/OpenAPI. C'est l'une des solutions évaluées dans le `2 - Panorama des solutions d'intégration SAP.md`.

## Présentation

### Contexte — L'ancien connecteur Boomi SAP (JCo)

La STIME utilise déjà le **connecteur SAP V2** (basé sur SAP JCo — Java Connector) dans son paysage Boomi. Ce connecteur historique présente des **limitations connues** :

* Dépendance à la bibliothèque **SAP JCo 3.x** chargée dans le runtime Boomi
* Communication via **protocole RFC propriétaire** — pas de standard REST
* Runtime **obligatoirement on-premise** (ne peut pas tourner sur le cloud Boomi)
* Modèle principalement **batch/polling** — pas d'événementiel natif
* Performances limitées pour les gros volumes

### Le nouveau connecteur : Boomi for SAP

**Boomi for SAP** (anciennement **Boomi aXis for SAP**) est une solution d'intégration SAP de nouvelle génération. Elle se distingue fondamentalement de l'ancien connecteur par son architecture :

!!! warning "À vérifier — Relations Boomi / Invixo / aXis"
    La relation entre les trois entités doit être confirmée avec les commerciaux Boomi :

    * **Boomi** : la plate-forme iPaaS (Dell/Boomi) — le moteur sous-jacent
    * **Invixo** : société de conseil danoise spécialisée en intégration et data, **partenaire intégrateur** Boomi (prix EMEA Practice Excellence). Ce n'est pas un éditeur de plate-forme, c'est un intégrateur/consultant qui implémente Boomi (et d'autres outils comme Solace, Kong, Confluent) chez ses clients
    * **Boomi aXis** : le produit qu'Invixo a développé **par-dessus Boomi**, spécifiquement pour les clients SAP — un accélérateur/framework préconfiguré qui facilite l'intégration SAP ↔ Boomi

    **En résumé** : Boomi = la plate-forme, Invixo = le partenaire intégrateur, Boomi aXis = le produit SAP d'Invixo construit sur Boomi. Il convient de clarifier avec Boomi le niveau de support officiel de cette solution (support Boomi direct vs support Invixo tiers).

* **Add-on ABAP natif** : un composant applicatif installé directement dans le système SAP (transport ABAP)
* **Communication REST/OpenAPI** : les données SAP sont exposées via des services REST standard — plus de JCo
* **Événementiel natif** : Change Pointers, Business Events, Custom Events
* **CDC (Change Data Capture)** natif depuis octobre 2025
* **Certifié SAP ICC** pour SAP NetWeaver et SAP S/4HANA (depuis mars 2021)

### Architecture de la solution

```mermaid
graph LR
    subgraph SAP["SAP S/4HANA 1909"]
        CORE["Boomi for SAP Core\n(add-on ABAP)"]
        TABLES["Tables SAP"]
        BAPI["BAPI / FM"]
        IDOC["IDoc ALE"]
        CP["Change Pointers"]
        TABLES --> CORE
        BAPI --> CORE
        IDOC --> CORE
        CP --> CORE
    end

    subgraph BOOMI["Boomi AtomSphere"]
        CONN["Boomi for SAP\nConnector"]
        PROCESS["Processus Boomi"]
        CONN --> PROCESS
    end

    CORE -->|REST / OpenAPI\nHTTP| CONN
```

### Comparaison ancien vs nouveau connecteur

| Aspect                | Ancien (SAP JCo V2)                   | Nouveau (Boomi for SAP)                                         |
| --------------------- | ------------------------------------- | --------------------------------------------------------------- |
| **Architecture**      | Middleware externe (bibliothèque JCo) | **Add-on ABAP natif dans SAP**                                  |
| **Protocole**         | RFC (propriétaire SAP)                | **REST/OpenAPI (HTTP standard)**                                |
| **Bibliothèques SAP** | Oui (JCo 3.0/3.1)                     | Non requises                                                    |
| **Événementiel**      | Limité (IDoc listener)                | **Complet** : Change Pointers, Business Events, Custom Events   |
| **CDC**               | Non                                   | **Natif** (trigger-based + multi-table)                         |
| **Accès tables**      | Via BAPI/RFC uniquement               | **Table Services** directs avec jointures, filtrage, pagination |
| **Accès BW**          | Non                                   | **BW Extractors** (extraction + suppression)                    |
| **ABAP Proxy**        | Non                                   | Oui (XI 3.0, async/sync)                                        |
| **Runtime cloud**     | Non (on-premise obligatoire)          | HTTP — plus flexible                                            |
| **Certification SAP** | Oui                                   | Oui (ICC NetWeaver + S/4HANA)                                   |

### Types de services exposés

Le composant ABAP installé dans SAP expose **cinq types de services** :

| Service                      | Description                                                                      | Protocole    |
| ---------------------------- | -------------------------------------------------------------------------------- | ------------ |
| **Table Services**           | Requêtes sur tables, vues, jointures SAP — filtrage, pagination, multi-threading | REST/OpenAPI |
| **Function Module Services** | Appels BAPI et modules de fonction — CRUD, déclenchement de jobs                 | REST/OpenAPI |
| **IDoc Services**            | Envoi et réception d'IDoc — format XML ou JSON                                   | REST/OpenAPI |
| **BW Extractors**            | Extraction de données SAP BW via services web générés                            | REST/OpenAPI |
| **ABAP Proxy**               | Communication via protocole XI 3.0 — async (EO/EOIO) et synchrone (BE)           | HTTP/SOAP    |

### Capacités événementielles

| Type d'événement       | Description                                                                                             |
| ---------------------- | ------------------------------------------------------------------------------------------------------- |
| **Change Pointers**    | Souscription aux types de messages SAP (MATMAS, DEBMAS, etc.) — détection automatique des modifications |
| **Business Events**    | Traitement des événements SAP Business Object via handler `/IXBX/BI_EVENT_HANDLER_STATIC`               |
| **Custom Events**      | Définition et traitement de types d'événements personnalisés                                            |
| **Batch Events**       | Traitement par lot pour les souscriptions batch                                                         |
| **Intégration Solace** | Streaming vers Solace PubSub+ avec routage par topic                                                    |

### Change Data Capture (CDC)

Depuis **octobre 2025**, Boomi propose un connecteur complémentaire dédié au CDC : le **Boomi for SAP Data Connector** :

* **Trigger-based CDC** sur les Table Services (depuis janvier 2025)
* **Multi-table ingestion** depuis tables, CDS views et extracteurs SAP
* Transformation **schema-aware** : conversion des données tabulaires SAP brutes en JSON
* **Déduplication**, checkpointing de flux, audit logging
* **Zéro code ABAP** requis pour la configuration CDC
* Alimentation de tout data lake ou data warehouse (vendor-agnostic)
* GA mondiale : **novembre 2025**

### Versions et maturité

| Version                          | Date             | Nouveautés clés                                                           |
| -------------------------------- | ---------------- | ------------------------------------------------------------------------- |
| Boomi for SAP (première version) | Août 2020        | Annonce initiale (aXis for SAP)                                           |
| Certification SAP ICC            | Mars 2021        | NetWeaver + S/4HANA certifiés                                             |
| Trigger-based CDC                | Janvier 2025     | CDC pour Table Services                                                   |
| **v1.9** (dernière)              | **Juillet 2025** | Dashboard de monitoring, support objets locaux ($TMP), tri des événements |
| **Data Connector (CDC)**         | **Octobre 2025** | CDC multi-table, ingestion vers data lakes                                |

## Couverture par mode d'échange

### Mode Fichier — Export (SAP → Fichier)

| Étape                      | Implémentation Boomi for SAP                                                                            |
| -------------------------- | ------------------------------------------------------------------------------------------------------- |
| **Extraction des données** | **Table Services** (requêtes directes sur tables SAP, jointures, filtrage, pagination, multi-threading) |
| **Extraction IDoc**        | **IDoc Services** (REST/OpenAPI, format XML ou JSON)                                                    |
| **Conversion de format**   | Boomi Map + Data Process → CSV, NDJSON, XML                                                             |
| **Compression**            | Data Process shape (gzip)                                                                               |
| **Génération manifeste**   | Map shape → construction JSON manifeste                                                                 |
| **Dépôt MFT**              | SFTP Connector → GoAnywhere                                                                             |
| **Gestion segments**       | Implémentable (boucle Process Call + Table Services avec filtrage)                                      |
| **Watermark**              | Stockage dans Boomi Process Property ou CDC natif                                                       |

**Forces** :

* **Table Services** permettent des requêtes directes sur les tables SAP avec jointures — bien plus puissant que l'OData seul
* Multi-threading natif pour l'extraction parallèle
* Pagination native côté SAP
* CDC natif pour le mode INCREMENTAL — pas besoin de watermark custom

**Limites** :

* La logique de segmentation (TIMED-SEGMENT, HYBRID-SEGMENT) doit être implémentée dans les processus Boomi
* Le support Avro natif dans Boomi reste limité
* Les formats normalisés spécifiques (nommage fichiers, manifest.json) doivent être implémentés manuellement
* La gestion des chunks/fragments volumineux peut être contrainte par la mémoire du Boomi Atom

### Mode Fichier — Import (Fichier → SAP)

| Étape                       | Implémentation Boomi for SAP                                            |
| --------------------------- | ----------------------------------------------------------------------- |
| **Surveillance répertoire** | SFTP Connector (polling ou listen)                                      |
| **Validation intégrité**    | Data Process (checksums MD5/SHA256)                                     |
| **Validation structure**    | Data Process + Boomi Profile validation                                 |
| **Parsing**                 | Boomi Flat File / JSON / XML Profile                                    |
| **Envoi vers SAP**          | **IDoc Services** (REST), **Function Module Services** (REST), ou OData |
| **Accusé de réception**     | Process shape → SFTP                                                    |

**Forces** :

* Les **IDoc Services** et **Function Module Services** sont exposés en REST — plus fiable que le RFC via JCo
* Pas de dépendance à la bibliothèque JCo
* Support ABAP Proxy pour les communications asynchrones (EO/EOIO)

### Mode MOM — Production (SAP → MOM)

| Étape                       | Implémentation Boomi for SAP                                        |
| --------------------------- | ------------------------------------------------------------------- |
| **Détection modifications** | **Change Pointers** (natif, temps réel)                             |
| **Business Events**         | Handler SAP Business Object Events                                  |
| **CDC**                     | Change Data Capture natif (multi-table)                             |
| **Création message MOM**    | Map shape → construction headers, routing, payload                  |
| **Publication Solace**      | Solace Connector (JMS, AMQP, REST) ou **intégration Solace native** |
| **Publication Kafka**       | Kafka Connector                                                     |
| **Corrélation**             | Dynamic Process Properties → headers message                        |

**Forces** :

* **Événementiel natif** : Change Pointers, Business Events, Custom Events — pas de polling
* **CDC intégré** : détection des modifications au niveau table sans développement
* **Intégration Solace native** : streaming direct vers Solace PubSub+ avec routage par topic
* Traitement parallèle configurable des événements (nombre de threads, groupes de serveurs)
* Retraitement des événements en échec

**Limites** :

* Le format des messages produits par les Change Pointers est au format Boomi/ASAPIO — pas au format MOM normalisé
* La conversion vers le format messages MOM standardisé nécessite un processus Boomi de transformation

### Mode MOM — Consommation (MOM → SAP)

| Étape              | Implémentation Boomi for SAP                                  |
| ------------------ | ------------------------------------------------------------- |
| **Souscription**   | Kafka Connector (Consumer) ou Solace Connector (listener)     |
| **Transformation** | Boomi Map + Data Process                                      |
| **Envoi vers SAP** | **IDoc Services** (REST), **Function Module Services** (REST) |
| **Acknowledgment** | Automatique après traitement réussi                           |

### Mode API

| Fonctionnalité            | Implémentation Boomi for SAP                                      |
| ------------------------- | ----------------------------------------------------------------- |
| **Exposition REST**       | Boomi API Management (Shared Web Server)                          |
| **Consommation APIs SAP** | **Tous les services Boomi for SAP** sont déjà en REST/OpenAPI     |
| **Authentification**      | OAuth2, Basic Auth, certificats + sécurité applicative SAP native |
| **Rate limiting**         | Boomi API Management policies                                     |

## Compatibilité paysage existant

| Composant          | Compatibilité                                                                         |
| ------------------ | ------------------------------------------------------------------------------------- |
| **AUTOMIC**        | **Excellent** — Boomi Atom déclenché par AUTOMIC via API REST, services REST natifs   |
| **Boomi**          | **Natif** — c'est la même plate-forme                                                 |
| **DataStage PX**   | Bon — extraction via Table Services → fichiers → DataStage, ou via Kafka              |
| **GoAnywhere MFT** | **Bon** (SFTP Connector natif Boomi)                                                  |
| **Solace**         | **Excellent** (intégration Solace native dans Boomi for SAP + Solace Connector Boomi) |
| **Kafka**          | **Bon** (Kafka Connector Boomi)                                                       |

## Versions SAP supportées

| Version                           | Support                                  |
| --------------------------------- | ---------------------------------------- |
| **SAP NetWeaver ABAP 7.31 SP21+** | Minimum requis                           |
| **SAP ECC 7.50**                  | Certifié                                 |
| **SAP S/4HANA (HANA 2021)**       | Certifié                                 |
| **SAP S/4HANA 1909** (SAP Noé)    | **Compatible** (dans la plage certifiée) |
| **SAP BW**                        | Supporté (BW Extractors)                 |

## Coût et licence

| Poste                     | Détail                                                                                                                                   |
| ------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Licence Boomi for SAP** | Licence séparée (add-on Invixo/Boomi) — non incluse dans la licence Boomi standard                                                       |
| **Ordre de grandeur**     | ~186 000 – 240 000 $/an (1 système production + 2 non-production, support premium)                                                       |
| **Licence Boomi**         | Déjà en place (pas de surcoût) — le connecteur Boomi for SAP **ne compte pas** dans la limite de connexions Boomi (déploiement illimité) |
| **Infrastructure**        | Boomi Atom existant + add-on ABAP dans SAP (pas de nouvelle infrastructure)                                                              |

## Forces et limites

**Forces** :

* **Architecture native SAP** : add-on ABAP installé dans SAP, pas de middleware externe (JCo)
* **REST/OpenAPI standard** : plus de protocole RFC propriétaire, communication HTTP standard
* **Événementiel complet** : Change Pointers, Business Events, Custom Events, intégration Solace native
* **CDC natif** : Change Data Capture intégré — détection des modifications au niveau table
* **Table Services puissants** : requêtes directes sur tables SAP avec jointures, filtrage, pagination, multi-threading
* **Boomi déjà en place** : réutilisation de l'infrastructure et des compétences existantes
* **Certifié SAP ICC** : validation officielle SAP
* **Monitoring intégré** : interface de monitoring, trace logging, audit
* **Zéro JCo** : plus de dépendance à la bibliothèque SAP Java Connector
* **Orchestration AUTOMIC** : déclenchement via API REST

**Limites** :

* **Licence supplémentaire** significative (~186k–240k $/an) en plus de la licence Boomi existante
* **Add-on installé dans SAP** : nécessite un transport ABAP sur le système SAP (impact potentiel sur le core, validation Basis requise)
* **Formats normalisés** : la logique de segments, watermark, chunks, manifest.json doit être implémentée dans les processus Boomi
* **Format Avro hors périmètre** : non retenu pour le connecteur SAP
* **Format messages propriétaire** : les événements Change Pointers ne respectent pas le format MOM normalisé — transformation requise
* **Pas de frontend de pilotage** : pas d'interface web de pilotage des flux (nécessite un développement séparé ou Boomi Flow)
* **Dépendance éditeur** : dépendance à **Invixo** (partenaire intégrateur, développeur du composant ABAP aXis) + Boomi — Invixo n'est pas un éditeur de plate-forme mais un cabinet de conseil, ce qui pose la question de la pérennité du support
* **Maturité** : solution plus récente que l'ancien connecteur JCo — retours d'expérience limités en production
* **Confusion des rôles** : Boomi cumule les rôles de connecteur SAP et de couche de transformation

!!! warning "Point d'attention — installation dans SAP"
    L'add-on ABAP Boomi for SAP est installé **directement dans le système SAP**. Comme pour ASAPIO ACI, cela implique un transport ABAP sur le système de production, une validation par l'équipe Basis SAP, et un risque potentiel d'impact sur le core SAP. L'installation d'add-ons tiers dans SAP doit être évaluée au regard de la stratégie **Clean Core**.

!!! warning "Point d'attention — séparation des responsabilités"
    Dans l'architecture cible, Boomi assure la **transformation métier** (mapping complexe, enrichissement, validation). Utiliser Boomi également comme **connecteur SAP** signifie que la même plate-forme cumule deux rôles distincts. Le nouveau connecteur atténue ce risque grâce à une séparation plus claire (le composant ABAP fait la connectique, Boomi fait la transformation), mais la supervision et le debugging restent dans l'écosystème Boomi.

## Références

* **Boomi for SAP** : nouveau connecteur SAP avec add-on ABAP natif (anciennement Boomi aXis for SAP)
* **Invixo** : éditeur du composant ABAP Boomi for SAP
* **Boomi Atom** : runtime d'intégration on-premise
* **Panorama des solutions** : `2 - Panorama des solutions d'intégration SAP.md`
* **Étude comparative** : `7 - Étude comparative.md`
