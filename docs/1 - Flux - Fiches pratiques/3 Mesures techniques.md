---
page_id: "5825233078"
title: 3 - Mesures techniques
---

!!! info "Documents liés"
    - **Classification DICP** : voir l'**Annexe 2 - Classification des flux applicatifs selon les critères DICP**
    - **Correspondance DICP / Mesures** : voir l'**Annexe 08 - Correspondance DICP Mesures techniques** (`docs/2 - Flux - Connecteur/Annexe 08 - Correspondance DICP Mesures techniques.md`)
    - La classification DICP d'un flux détermine les niveaux d'exigence pour chaque mesure technique ci-dessous.

---

[[_TOC_]]

---

# 1. Vue d'ensemble

Cette annexe spécifie les **mesures techniques standardisées** à mettre en œuvre pour l'ensemble d'un flux interapplicatif, de l'application source à l'application cible, en passant par les connecteurs et la couche d'échange de données.

Cette spécification couvre **tous les composants** d'un flux :
* **Zone 1** : Application source et connecteur source
* **Zone 2** : Couche d'échange de données (ED transport, routage/transformation, middleware)
* **Zone 3** : Connecteur cible et application cible

Cette spécification est **générique et universelle**, applicable à tous les flux interapplicatifs et tous les modes d'échange (Fichier, Message, API).

!!! info "Composants référencés"
    Ce document mentionne plusieurs composants techniques de la plateforme d'échange :
    - **DataStage PX** : Outil ETL (Extract, Transform, Load) d'IBM utilisé pour les transformations de données batch à haut volume.
    - **Boomi** : Plateforme d'intégration iPaaS (Dell Boomi) utilisée pour les transformations et le routage.
    - **GoAnywhere MFT** : Solution de transfert de fichiers managé (Managed File Transfer).
    - **Kafka / Solace** : Middleware orienté messages (MOM) pour les échanges asynchrones.

# 2. Référentiel des mesures techniques

## 2.1 Tableau récapitulatif

| Besoin fonctionnel | Obligatoire | Description de la capacité | Composants concernés |
|-------------------|-------------|----------------------------|---------------------|
| **Historique** | Oui | Permet de conserver les messages/fichiers échangés entre les systèmes | Connecteurs, MFT, MOM, Boomi, DataStage PX |
| **ID de corrélation** | Oui | Permet de suivre le message dans les logs et de le retrouver plus facilement | Tous les composants (headers, logs) |
| **Validation d'émetteur** | Oui | Permet de vérifier que le message provient bien du système source autorisé | Connecteurs, API Gateway, MOM |
| **Reprise automatique** | Oui | Reprise automatique des échanges échoués, alerte en cas de saturation | Connecteurs, MOM, Boomi, DataStage PX |
| **Idempotence** | Oui | Capacité de recevoir plusieurs fois le même message sans générer d'erreur | Connecteurs, MOM, Boomi, DataStage PX |
| **Chiffrement** | Oui | Permet de garantir la confidentialité du message | Tous les composants (TLS/SSL, chiffrement au repos) |
| **Signature** | Optionnel | Permet de vérifier l'intégrité du message à la réception | Connecteurs, MOM, Boomi |
| **Authentification émetteur** | Oui | Permet de vérifier l'identité de l'émetteur du message | Connecteurs, API Gateway, MOM |
| **Compression** | Optionnel | Permet de réduire la taille du message et de l'optimiser pour le transport | Connecteurs, MFT, MOM |
| **Sauvegarde source** | Oui | Permet de conserver une copie du message dans le système source | Connecteur source, Application source |
| **Sauvegarde destination** | Oui | Permet de conserver une copie du message dans le système destination | Connecteur cible, Application cible |
| **Supervision: logs** | Oui | Permet de conserver les logs du flux | Tous les composants (logs structurés) |
| **Supervision: monitoring** | Oui | Permet de surveiller le flux | Tous les composants (Dynatrace, métriques) |
| **Supervision: alertes** | Oui | Permet de recevoir des alertes en cas de problème | Tous les composants (alertes configurées) |
| **Supervision: e2e** | Oui | Permet de suivre le flux de bout en bout | Tous les composants (traces distribuées) |
| **Supervision: métier** | Optionnel | Permet de suivre un processus métier au travers de plusieurs flux | Boomi, DataStage PX, Connecteurs |

# 3. Description détaillée des mesures par composant

## 3.1 Zone 1 : Application source et connecteur source

### 3.1.1 Historique

**Description** : Conservation des données extraites et des fichiers/messages générés.

**Implémentation** :
* **Application source** : Archivage des données extraites (si supporté par l'application)
* **Connecteur source** : Archivage des fichiers dans `/archive` avec rétention configurable (par défaut 7 jours)
* **Logs** : Conservation des logs d'extraction avec rétention configurable


### 3.1.2 ID de corrélation

**Description** : Identifiant unique permettant de suivre un échange de bout en bout.

**Implémentation** :
* **Connecteur source** : Génération du `Correlation-ID` unique pour chaque échange
* **Mode fichier** : `Correlation-ID` dans le manifest JSON
* **Mode message** : `Correlation-ID` dans les headers MOM
* **Mode API** : `Correlation-ID` dans les headers HTTP
* **Logs** : Tous les logs incluent le `Correlation-ID` pour corrélation

**Propagation** : Le `Correlation-ID` est propagé à travers tous les composants du flux.

### 3.1.3 Validation d'émetteur

**Description** : Vérification que le message/fichier provient bien du système source autorisé.

**Implémentation** :
* **Connecteur source** : Ajout du `Source-System` dans les métadonnées (manifest, headers)
* **Application source** : Authentification de l'application source (si applicable)
* **Vérification** : Validation du `Source-System` dans la couche d'échange

### 3.1.4 Reprise automatique

**Description** : Reprise automatique des extractions échouées.

**Implémentation** :
* **Connecteur source** : Retry avec backoff exponentiel pour les extractions échouées
* **Segments** : Gestion des états de segments (`PENDING`, `IN_PROGRESS`, `SUCCESS`, `FAILED`, `RETRY`)
* **Alertes** : Notification en cas d'épuisement des tentatives

### 3.1.5 Idempotence

**Description** : Capacité de traiter plusieurs fois les mêmes données sans duplication.

**Implémentation** :
* **Connecteur source** : Détection des doublons via `bundleId` (Mode fichier) ou `Message-ID` (Mode message)
* **Stockage** : Conservation temporaire des identifiants traités (TTL configurable)

### 3.1.6 Chiffrement

**Description** : Chiffrement des données pour garantir la confidentialité.

**Implémentation** :
* **Chiffrement en transit** : TLS/SSL pour toutes les communications (HTTPS, SFTP, MOM)
* **Chiffrement au repos** : AES-256-GCM optionnel pour fichiers sensibles
* **Chiffrement du manifest** : Optionnel pour protéger les métadonnées sensibles

### 3.1.7 Signature

**Description** : Vérification de l'intégrité et de l'authenticité des données émises.

**Implémentation** :
* **Signature du payload** : Calcul d'un hash (SHA-256) ou signature numérique (HMAC, RSA) du contenu avant envoi
* **Mode fichier** : Hash du fichier inclus dans le manifest JSON (`checksum` field)
* **Mode message** : Signature dans les headers MOM (`X-Signature`, `X-Checksum`)
* **Mode API** : Signature dans les headers HTTP (HMAC-SHA256)

!!! info "Optionnel"
    La signature est recommandée pour les flux avec un niveau d'intégrité (I) >= 3 ou de preuve (P) >= 3.

### 3.1.8 Authentification émetteur

**Description** : Vérification de l'identité de l'application source.

**Implémentation** :
* **OAuth2** : Tokens d'accès pour authentification API REST
* **API Key** : Clés API pour authentification simple
* **Certificats** : Certificats client pour authentification mutuelle (PKI)
* **Identifiants MFT** : Credentials SFTP pour GoAnywhere
* **Identifiants MOM** : Credentials pour Kafka/Solace

### 3.1.9 Compression

**Description** : Compression des données pour réduire la taille et optimiser le transport.

**Implémentation** :
* **Mode fichier** : Compression gzip des fichiers (`.csv.gz`, `.json.gz`, `.xml.gz`)
* **Mode message** : Compression optionnelle des payloads volumineux (gzip, snappy pour Kafka, compression native Avro)
* **Ratio de compression** : Suivi via métriques

### 3.1.10 Sauvegarde source

**Description** : Conservation d'une copie du message/fichier dans le système source.

**Implémentation** :
* **Archivage local** : Fichiers archivés dans `/archive` avec rétention de 7 jours (par défaut)
* **Messages** : Conservation dans DLQ en cas d'échec
* **Logs** : Conservation des logs avec rétention configurable

### 3.1.11 Supervision

**Description** : Surveillance et traçabilité du flux depuis la source.

**Implémentation** :
* **Logs structurés** : Logs au format JSON avec métadonnées (Correlation-ID, fluxId, segmentId, etc.)
* **Monitoring** : Dynatrace OneAgent pour le backend, métriques custom
* **Alertes** : Configuration d'alertes sur seuils (taux d'erreur, latence, etc.)
* **Traces** : Traces distribuées avec Correlation-ID pour suivi end-to-end

## 3.2 Zone 2 : Couche d'échange de données

### 3.2.1 ED transport (source)

**Responsabilités** :
* Réception des données depuis le connecteur source
* Validation technique des données reçues
* Mise en queue pour traitement

**Mesures techniques** :

**Historique** :
* **MFT GoAnywhere** : Archivage des fichiers reçus avec rétention configurable
* **Kafka/Solace** : Conservation des messages dans les topics/queues avec rétention configurable
* **API Gateway** : Logging des requêtes/réponses avec payload (si non sensible)

**ID de corrélation** :
* **Propagation** : Conservation et propagation du `Correlation-ID` à travers tous les composants
* **Logs** : Tous les logs incluent le `Correlation-ID`

**Validation d'émetteur** :
* **Vérification Source-System** : Validation que le `Source-System` correspond à une application autorisée
* **Authentification** : Authentification du connecteur source via OAuth2, API Key, certificats

**Reprise automatique** :
* **Retry** : Retry avec backoff exponentiel pour les échanges échoués
* **DLQ** : Dead Letter Queue pour les messages en échec permanent
* **Alertes** : Notification en cas d'épuisement des tentatives

**Idempotence** :
* **Détection des doublons** : Utilisation du `Message-ID` ou `bundleId` pour identifier les messages déjà traités
* **Stockage** : Conservation temporaire des identifiants traités

**Chiffrement** :
* **TLS/SSL** : Chiffrement en transit pour toutes les communications
* **Chiffrement au repos** : Optionnel pour fichiers/messages sensibles

**Signature** :
* **Vérification** : Validation du hash ou de la signature reçue pour garantir l'intégrité des données en transit
* **Propagation** : Propagation de la signature originale vers les composants suivants (si applicable)

**Authentification** :
* **MFT GoAnywhere** : Authentification SFTP avec credentials
* **Kafka/Solace** : Authentification via certificats ou credentials
* **API Gateway** : Authentification OAuth2, API Key, JWT

**Supervision** :
* **Logs structurés** : Logs au format JSON avec métadonnées
* **Monitoring** : Dynatrace OneAgent, métriques custom
* **Alertes** : Configuration d'alertes sur seuils
* **Traces** : Traces distribuées avec Correlation-ID

### 3.2.2 Routage/transformation

**Responsabilités** :
* Transformation des données (mapping, enrichissement, validation métier)
* Routage intelligent vers les applications cibles
* Conversion au format pivot ou format cible

**Mesures techniques** :

**Historique** :
* **Boomi** : Archivage des transformations et des données traitées
* **DataStage PX** : Archivage des jobs ETL et des données traitées
* **Logs** : Conservation des logs de transformation avec rétention configurable

**ID de corrélation** :
* **Propagation** : Conservation et propagation du `Correlation-ID` à travers les transformations
* **Logs** : Tous les logs de transformation incluent le `Correlation-ID`

**Validation** :
* **Validation métier** : Contrôles de cohérence et règles business
* **Validation de schéma** : Validation JSON Schema, Avro Schema, etc.
* **Validation de format** : Vérification du format pivot ou format cible

**Reprise automatique** :
* **Retry** : Retry avec backoff exponentiel pour les transformations échouées
* **Gestion d'erreurs** : Classification des erreurs (technique, métier, validation)
* **DLQ** : Dead Letter Queue pour les données en échec permanent

**Idempotence** :
* **Détection des doublons** : Utilisation du `Correlation-ID` ou identifiants métier pour éviter les traitements en double
* **Stockage** : Conservation temporaire des identifiants traités

**Chiffrement** :
* **Chiffrement en transit** : TLS/SSL pour toutes les communications
* **Chiffrement au repos** : Optionnel pour données sensibles en cours de transformation

**Signature** :
* **Vérification** : Validation de la signature/hash avant transformation pour garantir l'intégrité des données source
* **Re-signature** : Optionnel — re-calcul du hash après transformation si le contenu est modifié

**Supervision** :
* **Logs structurés** : Logs au format JSON avec métadonnées (Correlation-ID, fluxId, transformationId, etc.)
* **Monitoring** : Dynatrace OneAgent, métriques custom (taux de transformation, latence, erreurs)
* **Alertes** : Configuration d'alertes sur seuils (taux d'erreur, latence, etc.)
* **Traces** : Traces distribuées avec Correlation-ID
* **Métriques métier** : Métriques spécifiques métier (ex. `business.orders.transformed`)

### 3.2.3 ED transport (cible)

**Responsabilités** :
* Distribution vers les connecteurs cibles
* Gestion des acquittements
* Retry et gestion d'erreurs

**Mesures techniques** :

**Historique** :
* **MFT GoAnywhere** : Archivage des fichiers distribués avec rétention configurable
* **Kafka/Solace** : Conservation des messages dans les topics/queues avec rétention configurable
* **API Gateway** : Logging des requêtes/réponses avec payload (si non sensible)

**ID de corrélation** :
* **Propagation** : Conservation et propagation du `Correlation-ID` vers les connecteurs cibles
* **Logs** : Tous les logs incluent le `Correlation-ID`

**Validation** :
* **Vérification Target-System** : Validation que le `Target-System` correspond à une application autorisée
* **Validation des données** : Vérification de la cohérence des données avant distribution

**Reprise automatique** :
* **Retry** : Retry avec backoff exponentiel pour les distributions échouées
* **DLQ** : Dead Letter Queue pour les messages en échec permanent
* **Alertes** : Notification en cas d'épuisement des tentatives

**Idempotence** :
* **Détection des doublons** : Utilisation du `Message-ID` ou `bundleId` pour identifier les messages déjà distribués
* **Stockage** : Conservation temporaire des identifiants distribués

**Chiffrement** :
* **TLS/SSL** : Chiffrement en transit pour toutes les communications
* **Chiffrement au repos** : Optionnel pour fichiers/messages sensibles

**Signature** :
* **Propagation** : Propagation de la signature vers le connecteur cible pour vérification finale
* **Vérification** : Optionnel — vérification de la signature avant distribution

**Authentification** :
* **MFT GoAnywhere** : Authentification SFTP avec credentials
* **Kafka/Solace** : Authentification via certificats ou credentials
* **API Gateway** : Authentification OAuth2, API Key, JWT

**Supervision** :
* **Logs structurés** : Logs au format JSON avec métadonnées
* **Monitoring** : Dynatrace OneAgent, métriques custom
* **Alertes** : Configuration d'alertes sur seuils
* **Traces** : Traces distribuées avec Correlation-ID

## 3.3 Zone 3 : Application cible et connecteur cible

### 3.3.1 Connecteur cible

**Responsabilités** :
* Réception des données depuis la couche d'échange
* Conversion du format normalisé vers le format de l'application cible
* Intégration dans l'application cible

**Mesures techniques** :

**Historique** :
* **Archivage** : Archivage des fichiers/messages reçus avec rétention configurable
* **Logs** : Conservation des logs de réception avec rétention configurable

**ID de corrélation** :
* **Conservation** : Conservation du `Correlation-ID` dans les logs et métadonnées
* **Propagation** : Propagation du `Correlation-ID` vers l'application cible (si supporté)

**Validation** :
* **Validation Source-System** : Vérification que le `Source-System` correspond à une application autorisée
* **Validation des données** : Vérification de la cohérence des données avant intégration
* **Validation de schéma** : Validation du format normalisé reçu

**Reprise automatique** :
* **Retry** : Retry avec backoff exponentiel pour les intégrations échouées
* **Gestion d'erreurs** : Classification des erreurs (technique, métier, validation)
* **DLQ** : Dead Letter Queue pour les données en échec permanent

**Idempotence** :
* **Détection des doublons** : Utilisation du `Message-ID` ou `bundleId` pour identifier les messages déjà traités
* **Stockage** : Conservation temporaire des identifiants traités

**Chiffrement** :
* **TLS/SSL** : Chiffrement en transit pour toutes les communications
* **Chiffrement au repos** : Optionnel pour fichiers/messages sensibles

**Signature** :
* **Vérification finale** : Validation du hash ou de la signature reçue avant intégration dans l'application cible
* **Journalisation** : Conservation du résultat de la vérification de signature dans les logs

**Authentification** :
* **Application cible** : Authentification via OAuth2, API Key, certificats, PKI
* **MFT GoAnywhere** : Authentification SFTP avec credentials
* **Kafka/Solace** : Authentification via certificats ou credentials

**Sauvegarde destination** :
* **Archivage** : Archivage des fichiers/messages après intégration réussie
* **Logs** : Conservation des logs d'intégration avec rétention configurable

**Supervision** :
* **Logs structurés** : Logs au format JSON avec métadonnées (Correlation-ID, fluxId, etc.)
* **Monitoring** : Dynatrace OneAgent, métriques custom
* **Alertes** : Configuration d'alertes sur seuils
* **Traces** : Traces distribuées avec Correlation-ID

### 3.3.2 Application cible

**Responsabilités** :
* Traitement métier des données reçues
* Stockage et persistance

**Mesures techniques** :

**Historique** :
* **Archivage** : Archivage des données traitées (si supporté par l'application)
* **Logs** : Conservation des logs de traitement avec rétention configurable

**ID de corrélation** :
* **Conservation** : Conservation du `Correlation-ID` dans les logs et métadonnées (si supporté)

**Validation** :
* **Validation métier** : Contrôles de cohérence et règles business
* **Validation des données** : Vérification de la cohérence des données avant traitement

**Reprise automatique** :
* **Retry** : Retry avec backoff exponentiel pour les traitements échoués (si supporté par l'application)

**Idempotence** :
* **Détection des doublons** : Utilisation d'identifiants métier pour éviter les traitements en double (si supporté par l'application)

**Chiffrement** :
* **Chiffrement au repos** : Chiffrement des données stockées (si supporté par l'application)

**Authentification** :
* **Authentification** : Authentification des connecteurs cibles via OAuth2, API Key, certificats, PKI

**Sauvegarde destination** :
* **Archivage** : Archivage des données traitées avec rétention configurable

**Supervision** :
* **Logs structurés** : Logs au format JSON avec métadonnées (si supporté par l'application)
* **Monitoring** : Monitoring applicatif (si supporté par l'application)
* **Alertes** : Configuration d'alertes sur seuils (si supporté par l'application)

# 4. Matrice d'application des mesures par composant

| Mesure technique | Zone 1 (Source) | Zone 2 (Échange) | Zone 3 (Cible) |
|------------------|-----------------|------------------|----------------|
| **Historique** | ✅ Connecteur source | ✅ MFT, MOM, Boomi, DataStage PX | ✅ Connecteur cible, Application cible |
| **ID de corrélation** | ✅ Connecteur source | ✅ Tous les composants | ✅ Connecteur cible |
| **Validation d'émetteur** | ✅ Connecteur source | ✅ ED transport, API Gateway | ✅ Connecteur cible |
| **Reprise automatique** | ✅ Connecteur source | ✅ MOM, Boomi, DataStage PX | ✅ Connecteur cible |
| **Idempotence** | ✅ Connecteur source | ✅ MOM, Boomi, DataStage PX | ✅ Connecteur cible |
| **Chiffrement** | ✅ Connecteur source | ✅ Tous les composants | ✅ Connecteur cible |
| **Signature** | ✅ Connecteur source (optionnel) | ✅ MOM, Boomi (optionnel) | ✅ Connecteur cible (optionnel) |
| **Authentification émetteur** | ✅ Connecteur source | ✅ API Gateway, MOM | ✅ Connecteur cible |
| **Compression** | ✅ Connecteur source | ✅ MFT, MOM | ✅ Connecteur cible |
| **Sauvegarde source** | ✅ Connecteur source | ⚠️ Géré par composants | ❌ Non applicable |
| **Sauvegarde destination** | ❌ Non applicable | ⚠️ Géré par composants | ✅ Connecteur cible, Application cible |
| **Supervision: logs** | ✅ Connecteur source | ✅ Tous les composants | ✅ Connecteur cible |
| **Supervision: monitoring** | ✅ Connecteur source | ✅ Tous les composants | ✅ Connecteur cible |
| **Supervision: alertes** | ✅ Connecteur source | ✅ Tous les composants | ✅ Connecteur cible |
| **Supervision: e2e** | ✅ Connecteur source | ✅ Tous les composants | ✅ Connecteur cible |
| **Supervision: métier** | ✅ Connecteur source (optionnel) | ✅ Boomi, DataStage PX | ✅ Connecteur cible (optionnel) |

**Légende** :
* ✅ : Implémenté
* ⚠️ : Optionnel ou géré par un autre système
* ❌ : Non applicable

