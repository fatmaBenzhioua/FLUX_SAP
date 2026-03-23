---
page_id: "5825790080"
title: 1 - Vue d'ensemble des modes d'échange
---

[[_TOC_]]

---

# Objectif

Cette documentation spécifie les **formats d'échange normalisés** entre les **connecteurs d'applications** et la **couche d'échange de données** (Boomi, DataStage PX, etc.).

L'objectif est de définir des standards génériques et universels permettant de créer des connecteurs vers les applications de l'entreprise (SAP Noé, Reflex, Nosica, Mercalys) en respectant les mêmes formats et protocoles d'échange.

!!! info "Périmètre"
    **Modes d'échange** : Fichier (MFT GoAnywhere), Message (Kafka/Solace), API REST

    **Formats supportés** :
    - CSV, JSON (NDJSON), Avro, XML (Mode Fichier)
    - JSON, Avro, Protocol Buffers (Mode Message)
    - JSON REST (Mode API)

# Périmètre fonctionnel

Cette documentation couvre les aspects suivants :

* **Modes d'échange standardisés** :
  * **Mode fichier** : échange de fichiers via MFT (GoAnywhere)
  * **Mode message** : échange de messages via broker MOM (Kafka, Solace, etc.)
  * **Mode API** : échange via API REST standardisées

* **Formats normalisés** :
  * Format messages MOM standardisé (voir `Annexe 01 - Format messages MOM.md`)
  * Format CSV standardisé (voir `Annexe 02 - Format CSV.md`)
  * Format JSON / NDJSON standardisé (voir `Annexe 02b - Format JSON (NDJSON).md`)
  * Format XML standardisé (voir `Annexe 02c - Format XML.md`)
  * Format Avro standardisé (voir `Annexe 02d - Format Avro.md`)
  * Format manifest.json (voir `Annexe 03 - Format manifest.json.md`)
  * Formats d'API REST (endpoints, payloads, réponses)

* **Fonctionnalités transverses** :
  * Gestion des erreurs et reprise (voir `Annexe 04 - Gestion des erreurs et reprise.md`)
  * Sécurité (voir `Annexe 05 - Sécurité.md`)
  * Monitoring (voir `Annexe 06 - Monitoring Dynatrace.md`)
  * Gestion des segments et fragments
  * Déclencheurs multiples : SCHEDULED, EVENT, ON_DEMAND
  * Périmètres d'échange : UNITAIRE, INCREMENTAL (DELTA), FULL, PARTIAL

# Principes de conception

## Généricité et universalité

* **Indépendance de l'application source** : Les formats sont définis indépendamment de l'application source (SAP Noé, Reflex, Nosica, Mercalys)
* **Réutilisabilité** : Les mêmes formats peuvent être utilisés pour tous les connecteurs
* **Extensibilité** : Possibilité d'ajouter de nouveaux formats sans casser l'existant

## Séparation des responsabilités

* **Connecteur d'application** : 
  * Extraction/ingestion des données depuis/vers l'application source
  * Conversion des données au format normalisé
  * Gestion des spécificités de l'application (OData, API REST, etc.)
  
* **Couche d'échange de données** (Boomi, DataStage PX) :
  * Transformation des données (mapping complexe, enrichissement, validation métier)
  * Fonctions de masse ETL (DataStage PX)
  * Routage vers les applications cibles

* **Solutions middleware** :
  * MFT (GoAnywhere) : transfert de fichiers
  * MOM (Kafka, Solace) : échange de messages
  * API REST : échange synchrone

## Standards et normalisation

* **Formats standardisés** : CSV, JSON, XML selon des schémas définis
* **Protocoles standardisés** : SFTP, HTTP/HTTPS, protocoles MOM
* **Métadonnées standardisées** : manifestes, headers, en-têtes

# Architecture fonctionnelle

## Architecture globale

```mermaid
graph TD
    A["Application source
    SAP Noé, Reflex, Nosica, Mercalys"] --> B[Connecteur d'application]
    B -->|Mode fichier| C["Format fichier normalisé
    CSV, NDJSON, Avro, XML"]
    B -->|Mode message| D[Format message normalisé]
    B -->|Mode API| E[Format API REST normalisé]
    C --> F[MFT]
    D --> G[MOM]
    F --> H[Couche échange de données]
    G --> H
    E --> H
    I["Pilotage WEB
    Backend API + Frontend"] --> B
```

## Composants fonctionnels

### Connecteur d'application

Le connecteur est spécifique à chaque application source mais respecte les formats normalisés :

* **Interface application** : 
  * Extraction/ingestion via les APIs de l'application (OData, REST, SOAP, etc.)
  * Gestion des spécificités de l'application
  
* **Module de normalisation** :
  * Conversion des données au format normalisé (CSV, JSON, etc.)
  * Génération des métadonnées (manifestes, headers)
  * Validation des formats

* **Module mode fichier** :
  * Génération de fichiers CSV/JSON/Avro/XML selon format normalisé
  * Découpage en fragments/chunks
  * Compression locale
  * Génération de manifestes JSON
  * Dépôt dans la zone SFTP dédiée (via MFT)

* **Module mode message** :
  * Production de messages vers MOM selon format normalisé
  * Consommation de messages depuis MOM
  * Support des patterns : PUB_SUB, PUSH_ACK, SEND_REPLY
  * Gestion des en-têtes standardisés

* **Module mode API** :
  * Exposition d'endpoints REST standardisés
  * Consommation d'API REST
  * Formats de payload standardisés

### Couche d'échange de données

* **Boomi** : Transformation, mapping, enrichissement
* **DataStage PX** : Fonctions de masse ETL
* **Routage** : Distribution vers les applications cibles

### Solutions middleware

* **MFT (GoAnywhere)** : transfert de fichiers via SFTP
* **MOM (Kafka/Solace)** : échange de messages
* **API REST** : échange synchrone

# Déclencheurs d'exécution

Les connecteurs supportent trois types de déclencheurs standardisés :

## Déclencheur SCHEDULED

**Description** : Exécution programmée à horaires fixes

**Caractéristiques** :
* Fréquence définie par horaire (ex. quotidien à 2h, hebdomadaire le lundi)
* Volumes prévisibles et stables
* Optimisation des ressources (horaires creux)

## Déclencheur EVENT

**Description** : Déclenché par événement métier spécifique

**Caractéristiques** :
* Besoin de réactivité immédiate
* Déclenchement lié à un événement métier précis
* Traitement au fil de l'eau

## Déclencheur ON_DEMAND

**Description** : Déclenché manuellement par utilisateur

**Caractéristiques** :
* Déclenchement via interface web ou API REST
* Contrôle utilisateur complet
* Utilisé pour les tests, reprises, extractions ponctuelles

# Périmètres d'échange

## UNITAIRE

**Description** : Traitement d'un enregistrement unique

**Utilisation** : Cas d'usage spécifiques, traitements unitaires

## INCREMENTAL (DELTA)

**Description** : Extraction uniquement des données modifiées depuis la dernière extraction

**Caractéristiques** :
* Utilisation d'un watermark (marqueur temporel)
* Optimisation des volumes
* Traçabilité de la dernière extraction réussie

## FULL

**Description** : Extraction complète de toutes les données

**Utilisation** : Rechargement complet, resynchronisation

## PARTIAL

**Description** : Extraction d'un sous-ensemble de données selon des critères

**Caractéristiques** :
* Critères temporels (ex. "LAST WEEK", "LAST MONTH")
* Critères métier (ex. par société, par région)
* Support des expressions ISO 8601 (durées) et expressions standardisées (SOM, EOM, etc.)

# Patterns d'échange (mode message)

## SEND_REPLY

**Description** : Envoi d'un message avec attente d'une réponse synchrone

**Utilisation** : Requêtes nécessitant une réponse immédiate

## PUSH_ACK

**Description** : Envoi d'un message avec accusé de réception asynchrone

**Caractéristiques** :
* Délai maximum d'attente de l'ACK configurable
* Re-send automatique si ACK non reçu dans le délai
* Idempotence requise côté récepteur

## PUB_SUB

**Description** : Publication d'un message vers plusieurs abonnés

**Utilisation** : Diffusion d'informations vers plusieurs systèmes

# Formats normalisés

## Mode fichier

* **Format CSV** : Données tabulaires — voir `Annexe 02 - Format CSV.md`
* **Format JSON (NDJSON)** : Données hiérarchiques — voir `Annexe 02b - Format JSON (NDJSON).md`
* **Format XML** : Interopérabilité legacy/SAP — voir `Annexe 02c - Format XML.md`
* **Format Avro** : Performance, gros volumes, schéma embarqué — voir `Annexe 02d - Format Avro.md`
* **Format manifest.json** : Voir `Annexe 03 - Format manifest.json.md`
* **Compression** : gzip standardisé
* **Encodage** : UTF-8

## Mode message

* **Format messages MOM** : Voir `Annexe 01 - Format messages MOM.md`
* **Format payload** : JSON standardisé
* **Headers** : En-têtes standardisés (correlation-id, source-system, target-system, etc.)
* **Métadonnées** : Informations de traçabilité dans les headers

## Mode API

* **Format REST** : JSON standardisé
* **Endpoints** : Structure standardisée (`/api/v1/{resource}`)
* **Authentification** : OAuth2, API Key, certificats

# Gestion des erreurs et reprise

Voir `Annexe 04 - Gestion des erreurs et reprise.md` pour les détails complets.

**Principes** :
* Retry avec backoff exponentiel
* États standardisés (PENDING ![PENDING][status-grey], IN_PROGRESS ![IN PROGRESS][status-blue], SUCCESS ![DONE][status-green], FAILED ![BLOCKED][status-red], RETRY ![PENDING][status-yellow], ABANDONED ![BLOCKED][status-red])
* API de reprise manuelle
* Isolation des erreurs par segment/fragment

# Sécurité

Voir `Annexe 05 - Sécurité.md` pour les détails complets.

**Principes** :
* Gestion des secrets via Vault
* Infrastructure à clés publiques (PKI)
* Chiffrement en transit et au repos
* Authentification et autorisation standardisées

# Monitoring

Voir `Annexe 06 - Monitoring Dynatrace.md` pour les détails complets.

**Principes** :
* Métriques standardisées par mode d'échange
* Traces distribuées
* Alertes configurées
* Intégration Dynatrace

# Références

## Documents principaux

* **Mode fichier - Export** : `2.1 - Mode fichier - Application vers fichier.md`
* **Mode fichier - Import** : `2.2 - Mode fichier - fichier vers Application.md`
* **Mode MOM - Production** : `3.1 - Mode MOM - Application vers MOM.md`
* **Mode MOM - Consommation** : `3.2 - Mode MOM - MOM vers Application.md`

## Annexes techniques

* **Format messages MOM** : `Annexe 01 - Format messages MOM.md`
* **Format CSV** : `Annexe 02 - Format CSV.md`
* **Format JSON (NDJSON)** : `Annexe 02b - Format JSON (NDJSON).md`
* **Format XML** : `Annexe 02c - Format XML.md`
* **Format Avro** : `Annexe 02d - Format Avro.md`
* **Format manifest.json** : `Annexe 03 - Format manifest.json.md`
* **Gestion des erreurs et reprise** : `Annexe 04 - Gestion des erreurs et reprise.md`
* **Sécurité** : `Annexe 05 - Sécurité.md`
* **Monitoring Dynatrace** : `Annexe 06 - Monitoring Dynatrace.md`
* **Mesures techniques** : `Annexe 07 - Mesures techniques.md`
* **Correspondance DICP** : `Annexe 08 - Correspondance DICP Mesures techniques.md`
* **Utilisation MFT GoAnywhere** : `Annexe 09 - Utilisation MFT GoAnywhere.md`

