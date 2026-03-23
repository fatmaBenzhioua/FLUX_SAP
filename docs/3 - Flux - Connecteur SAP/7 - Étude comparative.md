---
page_id: "5883428938"
title: 7 - Étude comparative
---

[[_TOC_]]

# Étude comparative des solutions d'intégration SAP

## Objectif

Ce document constitue l'**étude comparative complète** des solutions identifiées pour l'intégration SAP S/4HANA avec le paysage applicatif de l'entreprise. Il évalue chaque solution selon des dimensions techniques, organisationnelles et stratégiques, et fournit une recommandation argumentée.

!!! info "Solutions évaluées"
    1. **Custom (BTP)** : Développement interne déployé sur SAP BTP — `3 - Solution Custom - Connecteur SAP sur BTP.md`
    2. **SAP Integration Suite** : Plate-forme d'intégration SAP (CPI + AEM) — `4 - Solution SAP Integration Suite.md`
    3. **Boomi for SAP** : Nouveau connecteur SAP avec add-on ABAP natif (aXis/Invixo) — `5 - Solution Boomi SAP Connector.md`
    4. **ASAPIO ACI** : Add-on ABAP événementiel — `6 - Solution ASAPIO ACI.md`

## Matrice comparative multi-dimensionnelle

### Couverture fonctionnelle

| Capacité                                    | Custom (BTP)                                | SAP IS (CPI)               | Boomi for SAP                                      | ASAPIO ACI                  |
| ------------------------------------------- | ------------------------------------------- | -------------------------- | -------------------------------------------------- | --------------------------- |
| Mode Fichier — Export                       | **Complet**                                 | Partiel (iFlows custom)    | **Bon** (Table Services + processus Boomi)         | Non couvert                 |
| Mode Fichier — Import                       | **Complet**                                 | Partiel (iFlows custom)    | **Bon** (IDoc/FM Services REST + processus Boomi)  | Non couvert                 |
| Mode MOM — Production                       | **Complet**                                 | Complet (AEM natif)        | **Complet** (Change Pointers + CDC natif + Solace) | **Complet** (spécialité)    |
| Mode MOM — Consommation                     | **Complet**                                 | Complet                    | **Bon** (IDoc/FM Services REST)                    | Partiel                     |
| Mode API                                    | Non prévu (SAP natif)                       | Complet (API Mgmt)         | **Bon** (Boomi API + services REST natifs)         | Non couvert                 |
| Formats normalisés (CSV, NDJSON, XML) | **Natif**                                   | Custom (Groovy)            | Custom (Data Process)                              | JSON uniquement             |
| Gestion des segments                        | **Natif** (ODATA-VIEW, TIMED, HYBRID, etc.) | Custom (iFlows)            | Custom (processus Boomi + Table Services filtrage) | Non applicable              |
| Gestion watermark                           | **Natif**                                   | Custom (Data Store)        | **Bon** (CDC natif ou Process Property)            | Change Pointers (différent) |
| Gestion chunks/fragments                    | **Natif**                                   | Custom (Groovy)            | Limité (mémoire Atom)                              | Non applicable              |
| Manifest.json                               | **Natif**                                   | Custom (Groovy)            | Custom (Map shape)                                 | Non applicable              |
| Frontend de pilotage                        | **Natif** (React + API)                     | Non (développement séparé) | Non (Boomi Flow possible)                          | Non                         |
| Interface IDoc                              | Oui (`/sap/bc/idoc_xml`)                    | **Oui** (adapter natif)    | **Oui** (IDoc Services REST)                       | **Oui** (on-the-fly)        |
| Interface OData                             | **Oui** (SAP Cloud SDK)                     | **Oui** (adapter natif)    | **Oui** (OData Connector + Table Services)         | Non                         |
| Interface RFC                               | **Oui** (SAP JCo)                           | **Oui** (adapter natif)    | **Oui** (Function Module Services REST)            | Non                         |
| Accès tables SAP direct                     | Non (via OData/RFC)                         | Non (via OData/RFC)        | **Oui** (Table Services natifs avec jointures)     | Non                         |
| CDC natif                                   | Non                                         | Non                        | **Oui** (trigger-based + multi-table)              | Change Pointers (similaire) |

### Dimensions techniques

| Dimension                      | Custom (BTP)                              | SAP IS (CPI)                       | Boomi for SAP                                          | ASAPIO ACI                       |
| ------------------------------ | ----------------------------------------- | ---------------------------------- | ------------------------------------------------------ | -------------------------------- |
| **Performance fichier batch**  | Excellente (streaming, parallélisme)      | Bonne (iFlows)                     | **Bonne** (Table Services multi-threading, pagination) | N/A                              |
| **Latence événementielle**     | Bonne (API REST)                          | Bonne (AEM natif)                  | **Bonne** (Change Pointers + CDC natif)                | **Excellente** (Change Pointers) |
| **Gestion gros volumes**       | **Excellente** (chunks, pagination OData) | Bonne                              | Bonne (Table Services pagination, mais Atom limité)    | N/A (événementiel)               |
| **Support Avro**               | Non supporté                              | Limité (custom Groovy)             | Limité (Data Process custom)                           | Non                              |
| **Scalabilité**                | Horizontale (BTP Cloud Foundry)           | Horizontale (BTP)                  | Verticale (Atom) + Molecule                            | Liée au SAP                      |
| **Protocole de communication** | REST (standard)                           | Adapters natifs (IDoc, RFC, OData) | **REST/OpenAPI** (standard HTTP)                       | HTTP POST / AMQP                 |

### Dimensions organisationnelles

| Dimension                  | Custom (BTP)                            | SAP IS (CPI)                 | Boomi for SAP                                             | ASAPIO ACI               |
| -------------------------- | --------------------------------------- | ---------------------------- | --------------------------------------------------------- | ------------------------ |
| **Maîtrise STIME**         | **Forte** (Java, expertise interne)     | Faible (nouvelle compétence) | **Forte** (Boomi déjà en place)                           | Faible (nouvel add-on)   |
| **Courbe d'apprentissage** | Faible (Java connu)                     | Moyenne (iFlows, Groovy)     | Faible (Boomi connu) + formation add-on SAP               | Faible (configuration)   |
| **Recrutement**            | Facile (développeurs Java)              | Difficile (niche SAP IS)     | Facile (profils Boomi)                                    | Difficile (niche ASAPIO) |
| **Maintenabilité**         | **Forte** (code source maîtrisé, tests) | Moyenne (iFlows graphiques)  | Bonne (processus Boomi) + dépendance Invixo pour l'add-on | Dépendance éditeur       |
| **Correction de bugs**     | **Autonome** (code interne)             | Dépend SAP (+ Groovy custom) | Boomi (processus) + **Invixo** (add-on ABAP)              | **Dépend ASAPIO**        |
| **Documentation**          | **Maîtrisée** (interne)                 | SAP officielle               | Boomi officielle + Invixo                                 | Limitée (ASAPIO)         |

### Compatibilité paysage existant

| Composant                   | Custom (BTP)                 | SAP IS (CPI)                                      | Boomi for SAP                                                | ASAPIO ACI                                           |
| --------------------------- | ---------------------------- | ------------------------------------------------- | ------------------------------------------------------------ | ---------------------------------------------------- |
| **AUTOMIC** (orchestration) | **Excellent** (API REST)     | **Excellent** (agent AUTOMIC dédié, certifié SAP) | **Excellent** (API REST)                                     | Limité                                               |
| **Boomi** (transformation)  | Complémentaire               | Coexistence                                       | **Natif**                                                    | Indirect                                             |
| **DataStage PX** (ETL)      | Via fichiers/Kafka           | Via fichiers/Kafka                                | Bon (Table Services → fichiers → DataStage, ou Kafka)        | Via Kafka (TCP/IP direct depuis oct. 2025)           |
| **GoAnywhere MFT**          | **Excellent** (SFTP natif)   | Bon (SFTP adapter)                                | Bon (SFTP connector Boomi)                                   | Non compatible                                       |
| **Solace**                  | Bon (JCSMP, Spring Solace)   | **Excellent** (AEM natif)                         | **Excellent** (intégration Solace native + Solace Connector) | **Excellent** (partenariat)                          |
| **Kafka**                   | **Excellent** (Spring Kafka) | Bon (adapter)                                     | Bon (Kafka Connector)                                        | **Excellent** (Kafka TCP/IP direct depuis oct. 2025) |
| **Formats normalisés**      | **Natif**                    | Custom                                            | Custom                                                       | Non conforme                                         |

### Coût total de possession (TCO)

| Poste de coût              | Custom (BTP)                     | SAP IS (CPI)          | Boomi for SAP                                     | ASAPIO ACI                  |
| -------------------------- | -------------------------------- | --------------------- | ------------------------------------------------- | --------------------------- |
| **Licence plate-forme**    | SAP BTP (Cloud Foundry)          | SAP Integration Suite | Boomi (déjà payé)                                 | ASAPIO ACI (licence tierce) |
| **Licence supplémentaire** | Aucune                           | Élevée (SAP IS)       | **Élevée** (~186k–240k $/an pour l'add-on Invixo) | Moyenne (ASAPIO)            |
| **Développement initial**  | **Élevé** (développement custom) | Moyen (iFlows)        | Moyen (processus Boomi + configuration add-on)    | Faible (configuration)      |
| **Infrastructure**         | SAP BTP CF                       | SAP BTP               | Boomi Atom (existant) + add-on ABAP dans SAP      | Aucune (installé dans SAP)  |
| **Maintenance annuelle**   | Interne (équipe Java)            | SAP + Groovy custom   | Boomi + **Invixo** (support add-on)               | ASAPIO support              |
| **Formation**              | Faible (Java connu)              | Moyenne (SAP IS)      | Faible (Boomi connu) + formation add-on           | Faible                      |

## Analyse SWOT par solution

### Custom (BTP)

|             | Positif                                                                                                                                                                          | Négatif                                                                                                               |
| ----------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Interne** | **Forces** : Maîtrise totale du code, couverture fonctionnelle complète, formats normalisés natifs, frontend de pilotage, autonomie correction bugs, compétences Java existantes | **Faiblesses** : Coût de développement initial élevé, délai de mise en œuvre plus long, charge de maintenance interne |
| **Externe** | **Opportunités** : Réutilisable pour tous les connecteurs (Reflex, Nosica, Mercalys), évolutif avec les montées de version SAP, indépendant des éditeurs                         | **Menaces** : Risque de sous-estimation de la complexité, dépendance aux compétences internes, évolution SAP BTP      |

### SAP Integration Suite

|             | Positif                                                                                                                                                                                                                                                   | Négatif                                                                                                                      |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| **Interne** | **Forces** : Connectivité SAP native (IDoc, OData, RFC), AEM/Solace intégré (connexion directe S/4HANA on-prem depuis 2025), support SAP officiel, monitoring intégré, agent AUTOMIC dédié certifié, Edge Integration Cell (runtime on-premise), Joule AI | **Faiblesses** : Coût de licence élevé, compétences SAP IS à acquérir, logique custom en Groovy, pas de frontend de pilotage |
| **Externe** | **Opportunités** : Alignement roadmap SAP, évolution vers Clean Core, migration vers SAP IS comme standard, 15+ nouveaux adaptateurs (2025-2026)                                                                                                          | **Menaces** : Dépendance SAP totale, tarification imprévisible, complexité croissante de la plate-forme                      |

### Boomi for SAP

|             | Positif                                                                                                                                                                               | Négatif                                                                                                                                                                                                                                      |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Interne** | **Forces** : Boomi déjà en place et maîtrisé, connecteur SAP puissant (Table Services, CDC, Change Pointers), REST/OpenAPI standard, intégration Solace native, certification SAP ICC | **Faiblesses** : Licence add-on élevée (~186k–240k $/an), add-on installé dans SAP core, formats normalisés non natifs (processus Boomi custom), Avro limité, pas de frontend de pilotage, confusion des rôles (connecteur + transformation) |
| **Externe** | **Opportunités** : Consolidation sur Boomi (un seul écosystème), CDC natif pour le temps réel, évolution rapide du produit (2024-2025)                                                | **Menaces** : Dépendance double (Boomi + Invixo), maturité relative (produit récent), coût licence cumulé, impact Clean Core (add-on dans SAP)                                                                                               |

### ASAPIO ACI

|             | Positif                                                                                                                | Négatif                                                                                                                   |
| ----------- | ---------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------- |
| **Interne** | **Forces** : Détection temps réel native (Change Pointers), zéro code, latence excellente, intégration Solace optimale | **Faiblesses** : Couverture partielle (MOM uniquement), JSON uniquement, format propriétaire, pas d'orchestration AUTOMIC |
| **Externe** | **Opportunités** : Complémentaire à une autre solution pour le volet événementiel                                      | **Menaces** : Dépendance ASAPIO (société tierce), installation dans le core SAP, licence séparée                          |

## Analyse des solutions combinées

Certaines solutions peuvent être combinées pour couvrir l'ensemble des besoins :

| Combinaison                | Mode Fichier                       | Mode MOM                                     | Mode API  | Complexité                                  |
| -------------------------- | ---------------------------------- | -------------------------------------------- | --------- | ------------------------------------------- |
| **Custom (BTP) seul**      | Complet                            | Complet                                      | SAP natif | Moyenne (un seul composant)                 |
| **Boomi for SAP seul**     | Bon (Table Services + processus)   | **Complet** (Change Pointers + CDC + Solace) | Bon       | Moyenne (un seul écosystème, déjà en place) |
| **SAP IS seul**            | Partiel                            | Complet                                      | Complet   | Élevée (nouvelle plate-forme)               |
| **ASAPIO + Boomi for SAP** | Boomi (fichier via Table Services) | ASAPIO (événementiel) + Boomi CDC            | Boomi     | Élevée (deux add-ons ABAP + Boomi)          |
| **ASAPIO + Custom**        | Custom (fichier)                   | ASAPIO (temps réel) + Custom (batch)         | SAP natif | Élevée (deux composants)                    |
| **Custom + Boomi**         | Custom (connecteur)                | Custom                                       | SAP natif | Faible (séparation claire des rôles)        |

## Synthèse et recommandation

### Scores synthétiques

!!! warning "Limites du scoring"
    Les scores de la solution Custom reflètent la **spécification**, pas une implémentation existante. Le risque de sous-estimation de la complexité de développement n'est pas capturé dans ce scoring. Le score « Coût total » est **provisoire** — il doit être révisé une fois l'`Annexe 01 - Étude des coûts.md` complétée avec les devis fournisseurs et estimations internes.

| Critère (pondéré)                | Custom (BTP) | SAP IS (CPI) | Boomi for SAP | ASAPIO ACI |
| -------------------------------- | ------------ | ------------ | ------------- | ---------- |
| Couverture fonctionnelle (25%)   | 5/5          | 3/5          | 4/5           | 2/5        |
| Compatibilité paysage (20%)      | 5/5          | 4/5          | 5/5           | 2/5        |
| Maîtrise et maintenabilité (20%) | 5/5          | 2/5          | 3/5           | 2/5        |
| Coût total (15%)                 | 3/5          | 2/5          | 2/5           | 3/5        |
| Évolutivité (10%)                | 5/5          | 4/5          | 4/5           | 3/5        |
| Performance (10%)                | 5/5          | 3/5          | 4/5           | 4/5        |
| **Score pondéré**                | **4.7/5**    | **3.0/5**    | **3.5/5**     | **2.4/5**  |

### Recommandation

!!! tip "Recommandation principale"
    **Solution Custom (BTP)** est recommandée comme solution principale pour les raisons suivantes :

    * **Couverture complète des modes Fichier et Message** (formats normalisés, segments, watermark, chunks, frontend de pilotage) — le Mode API est délégué aux capacités natives SAP
    * **Maîtrise totale** : code source interne, correction de bugs autonome, évolutivité contrôlée
    * **Compétences existantes** : Java est maîtrisé par la STIME
    * **Réutilisable** : le connecteur SAP sert de référence pour Reflex, Nosica et Mercalys
    * **Compatible AUTOMIC** : orchestration par API REST
    * **Séparation des responsabilités** claire : le connecteur fait la connectique, Boomi fait la transformation
    * **Pas de licence supplémentaire** (hors BTP) — contrairement à Boomi for SAP (~186k–240k $/an)
    * **Pas d'add-on dans SAP** — aucun impact sur le core SAP (stratégie Clean Core)

**Points d'attention** :

* Le développement initial est plus coûteux et plus long
* La maintenance est à la charge de l'équipe interne
* Le déploiement sur SAP BTP nécessite une souscription BTP

### Scénarios alternatifs

| Scénario                 | Quand le choisir                                                  | Justification                                                                                                          |
| ------------------------ | ----------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **Boomi for SAP** (seul) | Budget récurrent disponible, délai court, besoin CDC natif        | Boomi déjà en place, add-on puissant (Table Services, CDC, Change Pointers), mais licence élevée et formats non natifs |
| **Custom + ASAPIO**      | Besoin de temps réel sub-seconde pour les événements SAP          | ASAPIO complète le custom pour la détection native Change Pointers                                                     |
| **SAP IS**               | Stratégie SAP-first, migration complète vers l'écosystème SAP BTP | Cohérent si l'entreprise migre toute son intégration vers SAP                                                          |

## Comparaison des brokers (Kafka vs Solace)

Le choix du broker de messages est **indépendant** de la solution de connecteur retenue. Les deux brokers sont compatibles avec toutes les solutions évaluées.

### Tableau comparatif

| Critère                     | Apache Kafka                          | Solace PubSub+                       |
| --------------------------- | ------------------------------------- | ------------------------------------ |
| **Support SAP officiel**    | Non (connecteurs tiers)               | **Oui** (AEM = Solace OEM par SAP)   |
| **Throughput gros volumes** | **Excellent** (log-based, scalable)   | Bon (optimisé latence)               |
| **Latence temps réel**      | Moyenne                               | **Excellente**                       |
| **Replay / rétention**      | **Oui** (log-based, configurable)     | Limité                               |
| **Multi-protocole**         | Protocole Kafka uniquement            | **MQTT, AMQP, REST, JMS, WebSocket** |
| **Schema Registry Avro**    | **Confluent** (mature, multi-langage) | Solace (GA, Java uniquement)         |
| **Intégration DataStage**   | **Natif**                             | Via Kafka bridge                     |
| **Bridge inter-broker**     | N/A                                   | **Kafka bridge intégré**             |

### Recommandation broker

| Contexte                       | Recommandation            | Justification                                     |
| ------------------------------ | ------------------------- | ------------------------------------------------- |
| Gros volumes batch (DataStage) | **Kafka**                 | Débit, rétention, intégration DataStage native    |
| Événementiel temps réel        | **Solace**                | Latence faible, multi-protocole, SAP AEM          |
| Coexistence                    | **Solace + Kafka bridge** | Solace pour SAP, bridge vers Kafka pour analytics |

!!! tip "Note pratique"
    Le format des fichiers normalisés (CSV, NDJSON, Avro, XML) est **indépendant du broker** utilisé. Le choix Kafka vs Solace concerne le Mode Message, pas le Mode Fichier.

## Références

* **Contexte et paysage** : `1 - Contexte et paysage applicatif.md`
* **Panorama des solutions** : `2 - Panorama des solutions d'intégration SAP.md`
* **Solution Custom** : `3 - Solution Custom - Connecteur SAP sur BTP/index.md`
* **Solution SAP IS** : `4 - Solution SAP Integration Suite.md`
* **Solution Boomi for SAP** : `5 - Solution Boomi SAP Connector.md`
* **Solution ASAPIO** : `6 - Solution ASAPIO ACI.md`
* **Étude comparative RISE** : `8 - Étude comparative - Scénario RISE.md`
* **Étude des coûts** : `Annexe 01 - Étude des coûts.md`
* **Intégration IDoc** : `Annexe 02 - Integration SAP IDoc formats de serialisation.md`
* **Documentation générique** : `../2 - Flux - Connecteur/1 - Vue d'ensemble des modes d'échange.md`
