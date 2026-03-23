---
page_id: "5883985997"
title: 3 - Solution Custom - Connecteur SAP sur BTP
---

[[_TOC_]]

# Solution Custom — Connecteur SAP sur BTP

!!! info "Positionnement"
    Cette solution représente l'option de **développement interne** (custom). Elle est l'une des solutions évaluées dans le `2 - Panorama des solutions d'intégration SAP.md`. Pour l'étude comparative complète, voir `7 - Étude comparative.md`.

## 1. Objectif

Mettre en place un **connecteur SAP** unique et pérenne permettant l'intégration entre **SAP S/4HANA (version 1909 - SAP Noé)** et les solutions middleware de l'entreprise (MOM, MFT, Boomi, DataStage PX, etc.).

Le connecteur s'intercale entre SAP et les solutions middleware, offrant **deux modes d'échange** standardisés pour répondre aux différents besoins d'intégration : **Mode Fichier** et **Mode Message**.

!!! info "Mode API"
    Le Mode API n'est pas implémenté dans le connecteur custom. Si des échanges via API REST sont nécessaires, les **capacités natives de SAP S/4HANA** sont utilisées directement (services OData, API REST SAP standard). Le connecteur custom se concentre sur les modes Fichier et Message qui nécessitent une logique d'orchestration spécifique.

**Note** : Pour la documentation générique des modes d'échange, formats standardisés, sécurité, monitoring, etc., voir la documentation dans `../2 - Flux - Connecteur/`.

---

## 1.2. Périmètre fonctionnel

Le connecteur SAP couvre les fonctionnalités suivantes :

* **Mode Fichier** : échange de fichiers via MFT (GoAnywhere)
  * Export de fichiers CSV/NDJSON/XML depuis SAP vers MFT
  * Import de fichiers CSV/NDJSON/XML depuis MFT vers SAP
  * Gestion des manifestes et marqueurs de succès
* **Mode Message** : échange de messages via broker MOM (Kafka, Solace, etc.)
  * Production de messages depuis SAP vers MOM
  * Consommation de messages depuis MOM vers SAP
  * Support des patterns PUB_SUB, PUSH_ACK, SEND_REPLY
* **Pilotage centralisé** via interface web (backend API + frontend)
* **Gestion des segments** d'extraction définis dynamiquement via vues OData (voir document `3.5 - Custom - Spécification des segments.md`)
* **Gestion des fragments/chunks** pour les gros volumes (Mode Fichier)
* **Déclencheurs multiples** : SCHEDULED, EVENT, ON_DEMAND
* **Périmètres d'échange** : UNITAIRE, INCREMENTAL (DELTA), FULL, PARTIAL
* **Monitoring, robustesse et reprise** sur erreur
* **Sécurité, audit et conformité**

---

## 1.3. Principes de conception

* **Keep the Core Clean (KTC)** : compatible avec SAP version 1909 et montée de version vers 2025
* **Séparation des responsabilités** : le connecteur abstrait les détails techniques des solutions middleware
* **Flexibilité** : support de multiples solutions middleware via des adaptateurs
* **Idempotence** : garantie de traitement unique des données
* **Traçabilité** : audit complet des échanges

---

## 2. Architecture fonctionnelle

### 2.1 Architecture globale

```mermaid
graph TD
    SAP["SAP S/4HANA<br/>version 1909 - SAP Noé"]
    CONN["Connecteur SAP"]
    MFT["MFT (GoAnywhere)"]
    MOM["Kafka / Solace"]
    EXCHANGE["Couche Échange de Données<br/>Boomi, DataStage PX"]
    PILOTAGE["Pilotage WEB<br/>Backend API + Frontend"]

    SAP --> CONN
    CONN -->|Mode Fichier| MFT --> EXCHANGE
    CONN -->|Mode Message| MOM --> EXCHANGE
    PILOTAGE --> CONN
```

### 2.2 Composants fonctionnels

#### 2.2.1 Interface SAP

**SAP S/4HANA (version 1909 - SAP Noé)** :
* **Mode Fichier** : expose des données via **vues OData** (Segments et Data)
  * **Vue OData Segments** : fournit la liste des segments disponibles avec leurs critères de filtre OData
  * **Vue OData Data** : permet de récupérer les données en appliquant les critères de filtre OData fournis par la vue Segments
* **Mode Message** : le connecteur est vu comme une **API REST depuis SAP**
**Spécificités SAP** :
* **OData** : protocole standard pour l'extraction de données (Mode Fichier)
* **IDoc** : format de document SAP pour l'import de données (Mode Fichier import)
* **RFC** : Remote Function Call pour l'appel de fonctions SAP
* **API REST SAP** : interfaces REST exposées par SAP

#### 2.2.2 Connecteur SAP

Le connecteur SAP implémente les modes d'échange standardisés définis dans la documentation générique (`../2 - Flux - Connecteur/`) avec des spécificités SAP :

* **Module Mode Fichier** :
  * Consommation des **vues OData SAP** (Segments et Data)
  * Génération des fichiers CSV/NDJSON/XML selon format standardisé
  * Découpage en fragments/chunks
  * Compression locale
  * Génération de manifestes JSON (format standardisé)
  * Dépôt dans la zone SFTP dédiée (via MFT)
  * Récupération de fichiers depuis la zone SFTP
  * Envoi vers SAP via **OData, IDoc ou RFC**

* **Module Mode Message** :
  * Production de messages vers MOM (Kafka, Solace, etc.)
  * Consommation de messages depuis MOM
  * Support des patterns : PUB_SUB, PUSH_ACK, SEND_REPLY
  * Gestion des en-têtes, routage et corrélation
  * Envoi vers SAP via **OData, IDoc, RFC ou API REST**

#### 2.2.3 Couche d'Échange de Données

* **Boomi** : Transformation, mapping, enrichissement
* **DataStage PX** : Fonctions de masse ETL
* **Routage** : Distribution vers les applications cibles

---

## 3. Spécificités SAP

### 3.1 Vues OData (Mode Fichier uniquement)

SAP expose **deux vues OData** pour chaque flux en Mode Fichier :

#### 3.1.1 Vue OData Segments

La vue OData `Segments` retourne la liste des segments disponibles pour l'export, avec pour chaque segment les **critères de filtre OData** à appliquer :

**Endpoint** : `/sap/opu/odata/sap/{SERVICE_NAME}/Segments`

**Exemple de réponse** :
```json
[
  { 
    "segmentId": "1001", 
    "segmentName": "CompanyCode_FR", 
    "segmentType": "ODATA-FILTER",
    "status": "READY",
    "configuration": {
      "filterCriteria": "CompanyCode eq 'FR'"
    }
  },
  { 
    "segmentId": "1002", 
    "segmentName": "CompanyCode_DE", 
    "segmentType": "ODATA-FILTER",
    "status": "READY",
    "configuration": {
      "filterCriteria": "CompanyCode eq 'DE'"
    }
  }
]
```

#### 3.1.2 Vue OData Data

La vue OData `Data` permet de récupérer les données en appliquant les critères de filtre OData fournis par la vue Segments.

**Endpoint** : `/sap/opu/odata/sap/{SERVICE_NAME}/Data`

**Processus d'extraction** :
1. Le connecteur interroge la vue `Segments` pour obtenir la liste des segments et leurs critères de filtre OData
2. Pour chaque segment sélectionné, le connecteur interroge la vue `Data` en appliquant les critères de filtre OData correspondants

**Exemple d'appel OData** :
```
GET /sap/opu/odata/sap/ZFLUX_SRV/Data?$filter=CompanyCode eq 'FR'&$skip=0&$top=1000
```

#### 3.1.3 Utilisation des options OData standard

Le connecteur utilise les capacités standard d'OData pour optimiser les requêtes :

* **Pagination** : `$skip` et `$top`
* **Sélection de champs** : `$select`
* **Relations** : `$expand`
* **Tri** : `$orderby`
* **Batch** : `$batch`
* **Fonctions** : `$count`

Voir `3.1 - Custom - Mode fichier - SAP vers fichier.md` pour les détails.

### 3.2 Interfaces SAP pour l'import

Pour l'import de données vers SAP, le connecteur utilise :

* **OData** : appel de service OData pour créer/mettre à jour les données
* **IDoc** : envoi d'IDoc si requis par SAP
* **RFC** : appel de fonction RFC (si nécessaire)
* **API REST** : appel d'API SAP (si disponible)

Voir `3.2 - Custom - Mode fichier - Fichier vers SAP.md` et `3.4 - Custom - Mode MOM - MOM vers SAP.md` pour les détails.

### 3.3 Gestion du watermark (Mode INCREMENTAL)

Le connecteur maintient un **watermark** (marqueur temporel) pour chaque flux en mode INCREMENTAL :

* Le watermark est stocké dans la base de données du connecteur
* Il représente la date/heure de la dernière extraction réussie
* Le filtre OData utilise le watermark pour récupérer uniquement les données modifiées :
  * Exemple : `DateModified gt datetime'${WATERMARK}'`
* Le watermark est mis à jour après chaque extraction réussie
* Gestion du watermark par segment : chaque segment peut avoir son propre watermark

---

## 4. Notion de segments (Mode Fichier uniquement)

**Important** : Les segments et les vues OData associées sont utilisés **uniquement dans le Mode Fichier**. Les modes Message et API n'utilisent pas cette notion de segments.

Pour une description complète de la notion de segments avec les spécificités SAP (vues OData, types de segments, etc.), voir le document `3.5 - Custom - Spécification des segments.md`.

### 4.1 Définition

Un **segment** est une sous-partie logique d'un flux, définie pour faciliter l'extraction et la gestion de volumes importants dans le Mode Fichier.

### 4.2 Sources de segments

Les segments peuvent provenir de deux sources :

1. **Vue OData Segments** : segments définis dans SAP et exposés via la vue OData `Segments`
2. **Configuration du connecteur** : segments définis directement dans la configuration du connecteur (ex. TIMED-SEGMENT)

Les segments des deux sources sont automatiquement fusionnés (merge) pour former la liste finale.

---

## 5. Déploiement sur SAP BTP

### 5.1 Stratégie de déploiement

Le connecteur custom est prévu pour un déploiement sur **SAP Business Technology Platform (BTP)**, environnement Cloud Foundry. Ce choix offre :

* **Proximité SAP** : connectivité optimisée vers SAP S/4HANA via SAP Cloud Connector
* **Services managés** : base de données, monitoring, logging, autoscaling
* **Sécurité** : intégration native avec SAP Identity Authentication Service (IAS)
* **Évolutivité** : scaling horizontal automatique selon la charge

### 5.2 Choix du langage de développement

La STIME dispose d'une expertise existante en **Java**. L'analyse suivante compare les langages disponibles sur SAP BTP Cloud Foundry :

| Critère | Java (Spring Boot) | Python (FastAPI) | Go | Node.js |
| --- | --- | --- | --- | --- |
| **Support BTP** | Natif (buildpack Java) | Natif (buildpack Python) | Natif (buildpack Go) | Natif (buildpack Node.js) |
| **Maîtrise STIME** | **Forte** (expertise existante) | Moyenne | Faible | Moyenne |
| **Écosystème SAP** | **Excellent** (SAP Cloud SDK Java, JCo, SAP CAP) | Bon (PyRFC, SAP Cloud SDK limité) | Limité (pas de SDK SAP officiel) | Bon (SAP CAP Node.js, SAP Cloud SDK) |
| **Connectivité RFC** | **SAP JCo** (officiel, stable, performant) | **PyRFC** (wrapper, moins stable) | Aucun (RFC non supporté) | Aucun natif |
| **Connectivité OData** | SAP Cloud SDK Java (v2/v4 natif) | Bibliothèques HTTP (requests, httpx) | Bibliothèques HTTP | SAP Cloud SDK JS (v2/v4 natif) |
| **Connectivité Kafka** | **Excellente** (Confluent Java Client, Spring Kafka) | Bonne (confluent-kafka-python) | Bonne (confluent-kafka-go) | Bonne (kafkajs) |
| **Connectivité Solace** | **Excellente** (JCSMP, JMS, Spring Solace) | Moyenne (solace-pubsubplus REST API) | Limitée (REST uniquement) | Moyenne (solclientjs) |
| **Performance** | Très bonne (JIT, multithreading) | Correcte (async, GIL limitant) | **Excellente** (natif, goroutines) | Bonne (event loop) |
| **Gestion mémoire gros volumes** | Bonne (streaming, backpressure) | Limitée (GIL, consommation mémoire) | **Excellente** (faible empreinte) | Limitée (heap V8) |
| **Bibliothèques JSON/XML** | Jackson (référence) | json (natif) | encoding/json (natif) | JSON (natif) |
| **Tests et CI/CD** | Mature (JUnit, Maven/Gradle) | Mature (pytest, pip) | Mature (go test) | Mature (Jest, npm) |
| **Maintenance long terme** | **Forte** (typage fort, écosystème enterprise) | Moyenne (typage optionnel) | Forte (typage fort, simplicité) | Moyenne (écosystème fragile) |
| **Recrutement** | Facile (marché Java large) | Facile (marché Python large) | Difficile (niche) | Facile |

### 5.3 Recommandation langage

!!! tip "Recommandation"
    **Java (Spring Boot)** est le choix recommandé pour les raisons suivantes :

    * La STIME dispose déjà de compétences Java
    * Meilleur écosystème SAP (SAP Cloud SDK Java, SAP JCo pour RFC)
    * Connectivité Kafka et Solace excellente (clients officiels Java)
    * SAP CAP Java pour le développement sur BTP
    * Maintenance long terme facilitée par le typage fort
    * Bibliothèques Avro de référence (Apache Avro Java)

**Alternative Python (POC/prototypage)** : Python (FastAPI) reste pertinent pour le prototypage rapide et les POC, avant migration vers Java pour la production. PyRFC (bibliothèque SAP open-source officielle) permet la connectivité RFC.

### 5.4 Stack technique recommandée

| Composant | Technologie |
| --- | --- |
| **Langage** | Java 17+ |
| **Framework** | Spring Boot 3.x |
| **SAP SDK** | SAP Cloud SDK for Java |
| **RFC** | SAP JCo (Java Connector) |
| **OData** | SAP Cloud SDK OData v2/v4 |
| **Kafka** | Spring Kafka + Confluent Schema Registry Client |
| **Solace** | Spring Cloud Stream Solace Binder ou JCSMP |
| **JSON/XML** | Jackson / JAXB |
| **Base de données** | SAP HANA Cloud (via BTP) ou PostgreSQL |
| **Monitoring** | Dynatrace OneAgent (BTP intégration) |
| **Frontend** | React + TypeScript |
| **Plateforme** | SAP BTP Cloud Foundry |

## 6. Références

### 6.1 Documentation générique

Pour les spécifications génériques des modes d'échange, formats standardisés, sécurité, monitoring, etc., voir la documentation dans `../2 - Flux - Connecteur/` :

* **Vue d'ensemble générique** : `../2 - Flux - Connecteur/1 - Vue d'ensemble des modes d'échange.md`
* **Mode Fichier - Export générique** : `../2 - Flux - Connecteur/2.1 - Mode fichier - Application vers fichier.md`
* **Mode Fichier - Import générique** : `../2 - Flux - Connecteur/2.2 - Mode fichier - fichier vers Application.md`
* **Mode MOM - Production générique** : `../2 - Flux - Connecteur/3.1 - Mode MOM - Application vers MOM.md`
* **Mode MOM - Consommation générique** : `../2 - Flux - Connecteur/3.2 - Mode MOM - MOM vers Application.md`
* **Format CSV** : `../2 - Flux - Connecteur/Annexe 02a - Format CSV.md`
* **Format manifest.json** : `../2 - Flux - Connecteur/Annexe 03 - Format manifest.json.md`
* **Gestion des erreurs et reprise** : `../2 - Flux - Connecteur/Annexe 04 - Gestion des erreurs et reprise.md`
* **Sécurité** : `../2 - Flux - Connecteur/Annexe 05 - Sécurité.md`
* **Monitoring Dynatrace** : `../2 - Flux - Connecteur/Annexe 06 - Monitoring Dynatrace.md`

### 6.2 Documentation spécifique SAP

* **Mode Fichier - Export (SAP → Fichier)** : `3.1 - Custom - Mode fichier - SAP vers fichier.md`
* **Mode Fichier - Import (Fichier → SAP)** : `3.2 - Custom - Mode fichier - Fichier vers SAP.md`
* **Mode MOM - Production (SAP → MOM)** : `3.3 - Custom - Mode MOM - SAP vers MOM.md`
* **Mode MOM - Consommation (MOM → SAP)** : `3.4 - Custom - Mode MOM - MOM vers SAP.md`
* **Notion de segments** : `3.5 - Custom - Spécification des segments.md`

