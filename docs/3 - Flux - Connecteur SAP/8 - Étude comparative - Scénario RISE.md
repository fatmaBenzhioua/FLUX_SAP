---
page_id: "5882839077"
title: 8 - Étude comparative — Scénario RISE
---

[[_TOC_]]

# Étude comparative — Scénario RISE avec SAP S/4HANA Cloud

## Contexte RISE

**RISE with SAP** est l'offre cloud de SAP qui regroupe S/4HANA Cloud, SAP Business Technology Platform (BTP), SAP Integration Suite et SAP Business Network dans un contrat unique de type SaaS/PaaS managé par SAP. La migration depuis S/4HANA 1909 on-premise vers RISE constitue un changement majeur du paysage d'intégration.

!!! info "Impacts structurels de RISE sur l'intégration"
    La migration vers RISE with SAP modifie fondamentalement les règles du jeu pour les solutions d'intégration évaluées dans le document `7 - Étude comparative.md`. Ce document réévalue chaque solution dans ce nouveau contexte.

### Changements clés du paysage d'intégration

| Domaine                       | S/4HANA 1909 on-premise (actuel)    | RISE with SAP S/4HANA Cloud                                 |
| ----------------------------- | ----------------------------------- | ----------------------------------------------------------- |
| **Infrastructure**            | Gérée en interne (serveurs, OS, DB) | Gérée par SAP (hyperscaler AWS/Azure/GCP)                   |
| **SAP Integration Suite**     | Licence séparée (coût élevé)        | **Incluse dans le bundle RISE** (coût réduit)               |
| **Advanced Event Mesh (AEM)** | Non disponible nativement           | **Disponible nativement** (Solace managé par SAP)           |
| **Business Events**           | Framework custom ABAP               | **Business Events RAP natifs** (standard SAP)               |
| **Clean Core**                | Recommandé mais optionnel           | **Obligatoire** (pas d'add-ons custom dans le standard)     |
| **APIs d'intégration**        | OData v2/v4, RFC, BAPI, IDoc        | **OData v4 + RAP** comme APIs primaires                     |
| **IDoc**                      | Pleinement supporté                 | **Clean Core Level B** — supporté en Private Cloud, restreint en Public Cloud (voir `Annexe 05`) |
| **RFC externe**               | Disponible (JCo, sapjco3)           | **Restreint** (pas d'appels RFC externes dans le Cloud)     |
| **Add-ons ABAP tiers**        | Installation libre                  | **Soumis à validation SAP** (politique Clean Core)          |

### Architecture RISE simplifiée

```mermaid
graph TB
    subgraph "RISE with SAP (géré par SAP)"
        S4["S/4HANA Cloud"]
        RAP["RAP / OData v4"]
        BE["Business Events"]
        S4 --> RAP
        S4 --> BE
    end

    subgraph "SAP BTP (inclus dans RISE)"
        IS["SAP Integration Suite"]
        AEM["Advanced Event Mesh (Solace)"]
        CF["Cloud Foundry Runtime"]
        IS --> AEM
    end

    RAP -->|"OData v4"| IS
    BE -->|"Events"| AEM
    RAP -->|"OData v4"| CF

    subgraph "Paysage existant"
        BOOMI["Boomi (transformation)"]
        AUTO["AUTOMIC (orchestration)"]
        SOLACE["Solace PubSub+"]
        KAFKA["Apache Kafka"]
        GA["GoAnywhere MFT"]
    end

    IS -->|"REST/SFTP"| BOOMI
    IS -->|"API REST"| AUTO
    AEM -->|"Bridge"| SOLACE
    AEM -->|"Bridge"| KAFKA
    IS -->|"SFTP"| GA
    CF -->|"REST/SFTP"| BOOMI
```

## Impacts sur les solutions évaluées

### Custom (BTP)

!!! info "Résumé de l'impact RISE"
    L'approche Custom sur BTP reste viable mais doit s'adapter aux restrictions RFC et à la politique Clean Core. Le coût d'infrastructure BTP est réduit car BTP est inclus dans RISE.

**Changements positifs :**

- BTP Cloud Foundry est **inclus dans le bundle RISE** — le coût d'infrastructure est absorbé dans l'abonnement RISE
- SAP Cloud Connector n'est plus nécessaire pour la communication S/4HANA Cloud vers BTP (même cloud)
- OData v4 + RAP offrent des APIs plus riches et standardisées que celles disponibles sur S/4HANA 1909
- CDS Views analytiques exposées nativement via OData v4

**Changements négatifs :**

- **RFC via JCo n'est plus disponible** — toute communication doit passer par OData v4 ou RAP APIs
- Les CDS Views custom côté SAP sont restreintes — seules les vues standard ou les extensions Clean Core sont autorisées
- IDoc reste utilisable pour le legacy mais est découragé pour les nouveaux flux

**Effort de migration :**

- Réécriture des connecteurs RFC (JCo) vers OData v4 / RAP
- Adaptation des CDS Views custom aux contraintes Clean Core
- Tests de performance OData v4 vs RFC pour les gros volumes

### SAP Integration Suite

!!! tip "Solution favorisée par RISE"
    SAP Integration Suite est **la solution d'intégration recommandée par SAP** dans le contexte RISE. Son inclusion dans le bundle élimine le principal obstacle identifié dans l'étude comparative initiale : le coût de licence.

**Changements positifs :**

- **Incluse dans le bundle RISE** — pas de licence supplémentaire (économie significative vs. le scénario on-premise)
- AEM (Solace) inclus nativement — intégration événementielle sans infrastructure tierce
- Business Events RAP disponibles sans développement ABAP custom
- Tous les adaptateurs disponibles : OData v4, IDoc (legacy), REST, SFTP, AMQP
- Edge Integration Cell moins pertinent (communication cloud-to-cloud) — architecture simplifiée
- Agent AUTOMIC certifié pour SAP Integration Suite — orchestration native
- **Alignement total avec la roadmap SAP et la stratégie Clean Core**

**Changements négatifs :**

- Les compétences SAP IS restent à acquérir (iFlows, Groovy pour la logique custom)
- Pas de frontend de pilotage natif (développement séparé nécessaire)
- Formats normalisés (segments, watermark, chunks) toujours en Groovy custom

**Effort de migration :**

- Formation de l'équipe sur SAP IS (iFlows, monitoring, Groovy)
- POC sur les flux fichier et MOM existants
- Configuration des Business Events et AEM

### Boomi for SAP

!!! warning "Risque Clean Core majeur"
    L'add-on ABAP Invixo (aXis) installé dans le core SAP pose un **risque de non-conformité** avec la politique Clean Core de RISE. SAP peut refuser l'installation de transports ABAP tiers sur les systèmes managés.

**Changements négatifs :**

- **Installation de l'add-on ABAP problématique** sous la politique Clean Core de RISE — SAP peut restreindre les transports ABAP tiers sur les systèmes managés
- Table Services (accès direct aux tables SAP) **découragé en Cloud** — accès via OData/RAP préconisé
- Invixo doit certifier son add-on spécifiquement pour RISE with SAP (certification non confirmée à ce jour)
- Coût de licence **inchangé** (~186k-240k $/an) en plus du bundle RISE

**Changements neutres :**

- Communication REST/OpenAPI reste fonctionnelle (protocole standard HTTP)
- CDC natif (Change Data Capture) dépend de l'add-on ABAP — même restriction Clean Core
- Processus Boomi côté plate-forme (hors SAP) non impactés

**Effort de migration :**

- Validation de la certification Invixo pour RISE (bloquant)
- Réécriture des Table Services vers OData v4 si accès direct restreint
- Négociation avec SAP pour l'autorisation de l'add-on

### ASAPIO ACI

!!! warning "Même risque Clean Core que Boomi for SAP"
    ASAPIO ACI étant un add-on ABAP installé dans le core SAP, il est soumis aux mêmes restrictions Clean Core que Boomi for SAP.

**Changements négatifs :**

- **Add-on ABAP soumis aux mêmes restrictions Clean Core** — SAP peut ne pas autoriser le transport ASAPIO sur le système RISE managé
- Change Pointers restent disponibles mais les **Business Events RAP sont préférés** par SAP
- ASAPIO doit adapter son produit aux restrictions RISE (pas de confirmation à ce jour)
- IDoc on-the-fly reste possible mais IDoc est déprécié pour les nouveaux développements

**Changements neutres :**

- Communication HTTP POST / AMQP non impactée
- Intégration Solace / Kafka non impactée côté broker

**Effort de migration :**

- Validation de la certification ASAPIO pour RISE (bloquant)
- Migration des Change Pointers vers Business Events RAP (si ASAPIO non autorisé)

## Matrice comparative — Scénario RISE

### Couverture fonctionnelle (RISE)

| Capacité                | Custom (BTP)            | SAP IS (CPI)                              | Boomi for SAP                            | ASAPIO ACI                           |
| ----------------------- | ----------------------- | ----------------------------------------- | ---------------------------------------- | ------------------------------------ |
| Mode Fichier — Export   | **Complet** (OData v4)  | **Bon** (iFlows + OData v4)               | **Incertain** (Table Services restreint) | Non couvert                          |
| Mode Fichier — Import   | **Complet** (OData v4)  | **Bon** (iFlows + IDoc legacy)            | **Incertain** (IDoc Services REST)       | Non couvert                          |
| Mode MOM — Production   | **Complet** (OData v4)  | **Complet** (AEM natif + Business Events) | **Incertain** (add-on ABAP bloquant)     | **Incertain** (add-on ABAP bloquant) |
| Mode MOM — Consommation | **Complet**             | **Complet** (AEM natif)                   | **Bon** (REST standard)                  | Partiel                              |
| Mode API                | Non prévu (SAP natif)   | **Complet** (API Mgmt inclus)             | **Bon** (REST standard)                  | Non couvert                          |
| Formats normalisés      | **Natif**               | Custom (Groovy)                           | Custom (Data Process)                    | JSON uniquement                      |
| Gestion des segments    | **Natif**               | Custom (iFlows)                           | **Incertain** (Table Services restreint) | Non applicable                       |
| Gestion watermark       | **Natif**               | Custom (Data Store)                       | **Incertain** (CDC dépend add-on)        | Business Events RAP (différent)      |
| Business Events RAP     | Via OData v4 (indirect) | **Natif** (intégration directe)           | Non supporté nativement                  | Non supporté nativement              |
| Frontend de pilotage    | **Natif** (React + API) | Non (développement séparé)                | Non                                      | Non                                  |

### Dimensions techniques (RISE)

| Dimension                     | Custom (BTP)                   | SAP IS (CPI)                                 | Boomi for SAP                             | ASAPIO ACI                     |
| ----------------------------- | ------------------------------ | -------------------------------------------- | ----------------------------------------- | ------------------------------ |
| **Performance fichier batch** | Bonne (OData v4, pas de RFC)   | Bonne (iFlows + OData v4)                    | **Incertaine** (Table Services restreint) | N/A                            |
| **Latence événementielle**    | Bonne (API REST)               | **Excellente** (AEM natif + Business Events) | **Incertaine** (add-on requis)            | **Incertaine** (add-on requis) |
| **Gestion gros volumes**      | Bonne (pagination OData v4)    | Bonne (iFlows)                               | **Incertaine**                            | N/A                            |
| **Support Avro**              | **Natif** (Apache Avro Java)   | Limité (Groovy)                              | Limité                                    | Non                            |
| **Scalabilité**               | Horizontale (BTP CF)           | Horizontale (BTP)                            | Verticale (Atom)                          | Liée au SAP                    |
| **Restriction RFC**           | **Impacté** (JCo indisponible) | Géré (OData v4 adapter)                      | Géré (REST/OpenAPI)                       | Non applicable                 |
| **Compatibilité Clean Core**  | **Oui** (pas d'add-on SAP)     | **Oui** (solution SAP native)                | **Non** (add-on ABAP tiers)               | **Non** (add-on ABAP tiers)    |

### Dimensions organisationnelles (RISE)

| Dimension                  | Custom (BTP)                              | SAP IS (CPI)                                        | Boomi for SAP                              | ASAPIO ACI                                 |
| -------------------------- | ----------------------------------------- | --------------------------------------------------- | ------------------------------------------ | ------------------------------------------ |
| **Maîtrise STIME**         | **Forte** (Java, expertise interne)       | Faible (nouvelle compétence)                        | **Forte** (Boomi connu)                    | Faible                                     |
| **Courbe d'apprentissage** | Faible (Java connu) + adaptation OData v4 | Moyenne (iFlows, Groovy)                            | Faible (Boomi) + **risque blocage add-on** | Faible + **risque blocage add-on**         |
| **Recrutement**            | Facile (Java)                             | Moyen (SAP IS devient courant avec RISE)            | Facile (Boomi)                             | Difficile (niche)                          |
| **Maintenabilité**         | **Forte** (code maîtrisé)                 | Moyenne (iFlows graphiques)                         | **Incertaine** (dépend certification RISE) | **Incertaine** (dépend certification RISE) |
| **Compétences SAP IS**     | Non requises                              | **Investissement stratégique** (RISE impose SAP IS) | Non requises                               | Non requises                               |
| **Correction de bugs**     | **Autonome**                              | Dépend SAP + Groovy custom                          | Boomi + **Invixo** (si autorisé)           | **Dépend ASAPIO** (si autorisé)            |

### Compatibilité paysage existant (RISE)

| Composant                      | Custom (BTP)                 | SAP IS (CPI)                       | Boomi for SAP                                 | ASAPIO ACI                                |
| ------------------------------ | ---------------------------- | ---------------------------------- | --------------------------------------------- | ----------------------------------------- |
| **AUTOMIC**                    | **Excellent** (API REST)     | **Excellent** (agent certifié)     | **Excellent** (API REST)                      | Limité                                    |
| **Boomi** (transformation)     | Complémentaire               | Coexistence                        | **Natif**                                     | Indirect                                  |
| **DataStage PX**               | Via fichiers/Kafka           | Via fichiers/Kafka                 | **Incertain** (Table Services restreint)      | Via Kafka                                 |
| **GoAnywhere MFT**             | **Excellent** (SFTP)         | **Bon** (SFTP adapter)             | Bon                                           | Non compatible                            |
| **Solace**                     | Bon (Spring Solace)          | **Excellent** (AEM = Solace natif) | **Incertain** (add-on requis pour events SAP) | **Incertain** (add-on requis)             |
| **Kafka**                      | **Excellent** (Spring Kafka) | Bon (adapter)                      | Bon                                           | **Incertain**                             |
| **Reconfiguration nécessaire** | Moyenne (RFC vers OData)     | Faible (cloud-to-cloud natif)      | **Élevée** (certification + restrictions)     | **Élevée** (certification + restrictions) |

### Coût total de possession — RISE

| Poste de coût              | Custom (BTP)                    | SAP IS (CPI)                   | Boomi for SAP                                    | ASAPIO ACI                           |
| -------------------------- | ------------------------------- | ------------------------------ | ------------------------------------------------ | ------------------------------------ |
| **Licence plate-forme**    | **Incluse** (BTP dans RISE)     | **Incluse** (SAP IS dans RISE) | Boomi (déjà payé)                                | ASAPIO (licence tierce)              |
| **Licence supplémentaire** | Aucune                          | **Aucune** (incluse RISE)      | **Élevée** (~186k-240k $/an + risque Clean Core) | Moyenne (+ risque Clean Core)        |
| **Développement initial**  | **Élevé** (adaptation OData v4) | Moyen (iFlows)                 | Moyen (si certification obtenue)                 | Faible (si certification obtenue)    |
| **Infrastructure**         | **Incluse** (BTP CF dans RISE)  | **Incluse** (BTP dans RISE)    | Boomi Atom (existant) + add-on ABAP (**risque**) | Add-on ABAP (**risque**)             |
| **Maintenance annuelle**   | Interne (équipe Java)           | SAP + Groovy custom            | Boomi + Invixo + **risque non-support RISE**     | ASAPIO + **risque non-support RISE** |
| **Formation**              | Faible (Java connu, OData v4)   | Moyenne (SAP IS)               | Faible (Boomi) + formation RISE                  | Faible                               |
| **Risque financier**       | Faible                          | **Faible**                     | **Élevé** (licence + non-conformité)             | **Moyen** (non-conformité)           |

## Analyse SWOT — Scénario RISE

### Custom (BTP)

|             | Positif                                                                                                                                       | Négatif                                                                                                                                     |
| ----------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| **Interne** | **Forces** : Maîtrise totale du code, BTP inclus dans RISE, pas d'add-on SAP (Clean Core OK), frontend de pilotage, formats normalisés natifs | **Faiblesses** : Perte RFC/JCo (réécriture nécessaire), coût de développement initial, performance OData v4 à valider pour les gros volumes |
| **Externe** | **Opportunités** : OData v4 + RAP plus riches que 1909, CDS Views standard accessibles, indépendant des éditeurs tiers                        | **Menaces** : Évolution APIs SAP Cloud, compétition avec SAP IS inclus gratuitement                                                         |

### SAP Integration Suite

|             | Positif                                                                                                                                   | Négatif                                                                                                          |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| **Interne** | **Forces** : Incluse dans RISE (coût zéro), AEM/Solace natif, Business Events RAP intégrés, agent AUTOMIC certifié, alignement Clean Core | **Faiblesses** : Compétences SAP IS à acquérir, formats normalisés en Groovy custom, pas de frontend de pilotage |
| **Externe** | **Opportunités** : Standard du marché RISE, écosystème SAP unifié, roadmap SAP alignée, Joule AI pour iFlows                              | **Menaces** : Dépendance SAP totale, complexité Groovy pour les cas custom                                       |

### Boomi for SAP

|             | Positif                                                                               | Négatif                                                                                                                           |
| ----------- | ------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------- |
| **Interne** | **Forces** : Boomi déjà maîtrisé, REST/OpenAPI standard, processus Boomi non impactés | **Faiblesses** : Add-on ABAP non certifié RISE, Table Services restreint, licence élevée en plus de RISE, Clean Core non conforme |
| **Externe** | **Opportunités** : Invixo pourrait certifier pour RISE (futur)                        | **Menaces** : SAP peut bloquer l'installation, double coût (RISE + Invixo), pérennité incertaine dans le contexte RISE            |

### ASAPIO ACI

|             | Positif                                                                      | Négatif                                                                                                        |
| ----------- | ---------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| **Interne** | **Forces** : Détection temps réel native, intégration Solace optimale        | **Faiblesses** : Add-on ABAP non certifié RISE, couverture partielle (MOM uniquement), Clean Core non conforme |
| **Externe** | **Opportunités** : Business Events RAP pourraient remplacer le besoin ASAPIO | **Menaces** : SAP peut bloquer l'installation, obsolescence si Business Events RAP couvrent le besoin          |

## Scores synthétiques — Scénario RISE

| Critère (pondéré)                | Custom (BTP) | SAP IS (CPI) | Boomi for SAP | ASAPIO ACI |
| -------------------------------- | ------------ | ------------ | ------------- | ---------- |
| Couverture fonctionnelle (25%)   | 4/5          | 4/5          | 3/5           | 2/5        |
| Compatibilité paysage (20%)      | 4/5          | 5/5          | 3/5           | 2/5        |
| Maîtrise et maintenabilité (20%) | 5/5          | 3/5          | 2/5           | 2/5        |
| Coût total (15%)                 | 4/5          | **5/5**      | 2/5           | 2/5        |
| Évolutivité (10%)                | 5/5          | **5/5**      | 3/5           | 2/5        |
| Performance (10%)                | 4/5          | 4/5          | 3/5           | 3/5        |
| Conformité Clean Core (bonus)    | **Oui**      | **Oui**      | **Non**       | **Non**    |
| **Score pondéré**                | **4.3/5**    | **4.2/5**    | **2.8/5**     | **2.2/5**  |

!!! info "Évolution des scores par rapport au scénario on-premise"
    | Solution      | Score on-premise (doc 7) | Score RISE | Évolution                             |
    | ------------- | ------------------------ | ---------- | ------------------------------------- |
    | Custom (BTP)  | 4.7/5                    | 4.3/5      | -0.4 (perte RFC)                      |
    | SAP IS (CPI)  | 3.0/5                    | 4.2/5      | **+1.2** (licence incluse, AEM natif) |
    | Boomi for SAP | 3.5/5                    | 2.8/5      | -0.7 (Clean Core, add-on bloquant)    |
    | ASAPIO ACI    | 2.4/5                    | 2.2/5      | -0.2 (Clean Core, add-on bloquant)    |

## Recommandation — Scénario RISE

!!! tip "Recommandation RISE"
    Dans le scénario RISE, **SAP Integration Suite devient la solution d'intégration principale recommandée**, car :

    * **Incluse dans le bundle RISE** — aucun coût de licence supplémentaire
    * **AEM/Solace intégré nativement** — événementiel sans infrastructure tierce
    * **Business Events RAP disponibles** — détection des changements sans add-on ABAP
    * **Alignée avec la roadmap SAP et la stratégie Clean Core**
    * **Agent AUTOMIC certifié** — orchestration compatible avec le paysage existant
    * **Pas d'add-on ABAP tiers** — conformité Clean Core garantie

    **Custom (BTP) reste une solution secondaire complémentaire** pour :

    * Les besoins spécifiques non couverts par les iFlows standard SAP IS
    * Le **frontend de pilotage** (non disponible dans SAP IS)
    * Les **formats normalisés complexes** (segments, watermark, chunks) si le Groovy SAP IS ne suffit pas
    * La logique métier avancée nécessitant du code Java

    L'approche recommandée devient : **SAP IS pour l'intégration standard + composants Custom pour les besoins spécifiques**.

!!! warning "Solutions déconseillées en contexte RISE"
    **Boomi for SAP** et **ASAPIO ACI** sont **déconseillées** dans le contexte RISE en raison de :

    * Non-conformité Clean Core (add-on ABAP tiers dans le core SAP managé)
    * Risque de blocage par SAP lors de l'installation des transports
    * Coût de licence supplémentaire (Boomi for SAP) en plus du bundle RISE qui inclut déjà SAP IS
    * Pérennité incertaine dans l'écosystème RISE

### Comparaison des recommandations

| Scénario               | Solution principale       | Solution secondaire    | Solutions écartées        |
| ---------------------- | ------------------------- | ---------------------- | ------------------------- |
| **On-premise** (doc 7) | Custom (BTP)              | Boomi for SAP / SAP IS | ASAPIO ACI                |
| **RISE** (ce document) | **SAP Integration Suite** | **Custom (BTP)**       | Boomi for SAP, ASAPIO ACI |

## Plan de migration 1909 vers RISE

### Chronologie prévisionnelle

```mermaid
gantt
    title Plan de migration 1909 vers RISE
    dateFormat YYYY-MM-DD
    axisFormat %b %Y
    section Preparation
    Inventaire flux existants           :2026-04-01, 90d
    Evaluation Clean Core               :2026-04-01, 90d
    POC SAP Integration Suite           :2026-07-01, 90d
    section Migration
    Migration flux fichier (SAP IS)     :2026-10-01, 180d
    Migration flux MOM (AEM Solace)     :2027-01-01, 180d
    Decommission connecteurs legacy     :2027-04-01, 90d
    section Stabilisation
    Tests end-to-end                    :2027-07-01, 90d
    Go-live RISE                        :2027-10-01, 90d
```

### Arbre de décision — Choix de la solution par type de flux

```mermaid
flowchart TD
    START["Nouveau flux d'intégration SAP (RISE)"] --> TYPE{"Type de flux ?"}

    TYPE -->|"Fichier batch (CSV, NDJSON, Avro)"| FICHIER{"Format normalisé complexe ?<br/>(segments, watermark, chunks)"}
    FICHIER -->|"Oui"| CUSTOM_F["Custom (BTP)<br/>Formats natifs + pilotage"]
    FICHIER -->|"Non"| SAPIS_F["SAP Integration Suite<br/>iFlow standard + SFTP"]

    TYPE -->|"Message événementiel (MOM)"| MOM{"Business Event RAP disponible ?"}
    MOM -->|"Oui"| SAPIS_M["SAP Integration Suite<br/>AEM natif + Business Events"]
    MOM -->|"Non (legacy)"| LEGACY{"Logique métier complexe ?"}
    LEGACY -->|"Oui"| CUSTOM_M["Custom (BTP)<br/>Code Java + Spring Solace"]
    LEGACY -->|"Non"| SAPIS_M2["SAP Integration Suite<br/>iFlow + IDoc adapter (legacy)"]

    TYPE -->|"API synchrone"| API{"API Management nécessaire ?"}
    API -->|"Oui"| SAPIS_A["SAP Integration Suite<br/>API Management inclus"]
    API -->|"Non"| SAP_NATIF["SAP natif<br/>OData v4 / RAP direct"]

    TYPE -->|"Orchestration AUTOMIC"| AUTOMIC{"Solution sous-jacente ?"}
    AUTOMIC -->|"SAP IS"| AUTO_IS["Agent AUTOMIC certifié SAP IS"]
    AUTOMIC -->|"Custom (BTP)"| AUTO_BTP["AUTOMIC API REST → BTP"]

    style CUSTOM_F fill:#4a90d9,color:#fff
    style CUSTOM_M fill:#4a90d9,color:#fff
    style SAPIS_F fill:#50b86c,color:#fff
    style SAPIS_M fill:#50b86c,color:#fff
    style SAPIS_M2 fill:#50b86c,color:#fff
    style SAPIS_A fill:#50b86c,color:#fff
    style SAP_NATIF fill:#f5a623,color:#fff
    style AUTO_IS fill:#50b86c,color:#fff
    style AUTO_BTP fill:#4a90d9,color:#fff
```

### Étapes clés de la migration

| Phase                 | Actions                                                                                                            | Livrables                                           | Durée             |
| --------------------- | ------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------- | ----------------- |
| **Inventaire**        | Cartographie des flux existants (fichier, MOM, API), identification des dépendances RFC/JCo, évaluation Clean Core | Registre des flux, matrice de compatibilité RISE    | Q2 2026           |
| **POC SAP IS**        | Réplication de 2-3 flux représentatifs (fichier export, MOM, API) sur SAP Integration Suite                        | Rapport de POC, estimation effort migration         | Q3 2026           |
| **Migration fichier** | Migration des flux fichier batch vers SAP IS (iFlows) ou Custom (BTP) pour les formats complexes                   | Flux fichier opérationnels sur RISE                 | Q4 2026 - Q1 2027 |
| **Migration MOM**     | Migration des flux événementiels vers AEM/Solace natif avec Business Events RAP                                    | Flux MOM opérationnels sur RISE                     | Q1 - Q2 2027      |
| **Décommission**      | Suppression des connecteurs legacy (RFC, add-ons ABAP tiers), nettoyage Clean Core                                 | Système RISE conforme Clean Core                    | Q2 2027           |
| **Stabilisation**     | Tests end-to-end, validation des performances, formation des équipes                                               | Rapport de validation, documentation opérationnelle | Q3 2027           |
| **Go-live**           | Basculement définitif vers RISE                                                                                    | Système RISE en production                          | Q4 2027           |

## Références

- **Étude comparative on-premise** : `7 - Étude comparative.md`
- **Solution Custom (BTP)** : `3 - Solution Custom - Connecteur SAP sur BTP.md`
- **Solution SAP IS** : `4 - Solution SAP Integration Suite.md`
- **Solution Boomi for SAP** : `5 - Solution Boomi SAP Connector.md`
- **Solution ASAPIO** : `6 - Solution ASAPIO ACI.md`
- **Contexte et paysage** : `1 - Contexte et paysage applicatif.md`
- **SAP RISE documentation** : [SAP RISE with SAP](https://www.sap.com/products/erp/rise.html)
- **SAP Integration Suite** : [SAP Integration Suite](https://www.sap.com/products/technology-platform/integration-suite.html)
- **SAP Clean Core** : [SAP Clean Core Strategy](https://www.sap.com/products/erp/clean-core.html)
- **SAP Business Events (RAP)** : [RAP Business Events](https://help.sap.com/docs/btp/sap-abap-restful-application-programming-model/business-events)
