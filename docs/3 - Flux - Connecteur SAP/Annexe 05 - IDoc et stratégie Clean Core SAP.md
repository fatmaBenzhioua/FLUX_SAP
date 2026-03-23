---
page_id: "5882544182"
title: Annexe 05 - IDoc et stratégie Clean Core SAP
---

[[_TOC_]]

# IDoc et stratégie Clean Core SAP

Cette annexe clarifie la position officielle de SAP sur la technologie IDoc dans le contexte de l'extensibilité Clean Core et de la migration RISE with SAP. Elle répond à une idée reçue fréquente : **l'IDoc n'est PAS déprécié par SAP**. Comprendre cette distinction est essentiel pour prendre des décisions d'intégration éclairées et éviter des migrations inutiles ou prématurées.

## 1. Position officielle SAP sur l'IDoc

!!! warning "IDoc n'est pas déprécié"
    IDoc n'est pas déprécié. SAP n'a jamais utilisé le terme "deprecated" pour l'IDoc en tant que framework. La terminologie officielle est **"Classic API -- Clean Core Level B"** (SAP Note 3578329).

Mi-2025, SAP a publié une refonte de son modèle d'extensibilité Clean Core via la **SAP Note 3578329** intitulée *"Frameworks, Technologies and Development Patterns in Context of Clean Core Extensibility"*. Ce nouveau modèle remplace l'ancien modèle à trois niveaux par un modèle à **quatre niveaux (A, B, C, D)**.

Dans ce modèle, l'IDoc -- ainsi que les technologies ALE, BAPI et RFC -- est classé **Level B (Classic APIs)**. Ce classement signifie que l'IDoc est reconnu comme une interface classique, documentée et généralement stable lors des montées de version, mais sans contrat de stabilité formel (contrairement aux APIs Level A).

## 2. Modèle d'extensibilité Clean Core (niveaux A-B-C-D)

Le tableau suivant résume les quatre niveaux du modèle d'extensibilité Clean Core tel que défini par la SAP Note 3578329 :

| Niveau | Nom | Description | Exemples | Conformité Clean Core |
|--------|-----|-------------|----------|----------------------|
| A | Gold Standard | APIs released avec contrats de stabilité formels | RAP, OData v4, SOAP APIs, Business Events, SAP BTP SDK | Pleinement conforme -- cible stratégique |
| B | Classic APIs | Interfaces classiques documentées, généralement stables aux upgrades, sans contrat de stabilité formel | **IDoc**, ALE, BAPI, RFC, Change Pointers, batch jobs SM37, SAPscript, substitution/validation GGB0/GGB1 | **Conforme** -- pragmatique et sûr |
| C | Internal Objects | Objets internes SAP non officiellement released, risque upgrade gérable | Tables internes SAP, fonctions non released | Toléré avec risques |
| D | Not Recommended | Modifications du code SAP, accès direct tables SAP, enhancements implicites | MODIFY SAP tables, implicit enhancements | Non conforme -- à éviter |

!!! tip "Level B est conforme au Clean Core"
    Utiliser des IDocs existants ne viole PAS la stratégie Clean Core. Le terme "Classic" signifie que ces interfaces ne bénéficient pas des contrats de stabilité formels du Level A, mais elles sont reconnues par SAP comme stables en pratique (basé sur les nominations d'experts SAP).

## 3. IDoc selon l'édition S/4HANA

Le statut de l'IDoc varie considérablement selon l'édition de S/4HANA déployée. Cette distinction est **critique** pour éviter les confusions fréquentes dans les discussions de migration.

| Édition | IDoc Framework | IDocs transactionnels (ORDERS, INVOIC...) | IDocs master data (MATMAS, DEBMAS...) | ALE / WE20 / WE21 | Recommandation SAP |
|---------|---------------|------------------------------------------|--------------------------------------|-------------------|-------------------|
| S/4HANA On-Premise | Pleinement supporté (Level B) | Tous disponibles | Tous disponibles | Pleinement fonctionnel | Maintenir les flux existants, APIs pour les nouveaux |
| S/4HANA Cloud Private Edition (RISE) | Pleinement supporté (Level B) | Tous disponibles | Tous disponibles | Pleinement fonctionnel | Identique à on-premise -- aucune restriction supplémentaire |
| S/4HANA Cloud Public Edition | Sévèrement restreint | NON disponibles | Quelques-uns seulement (CREMAS, MATMAS...) | Restreint | SOAP/OData APIs uniquement pour les nouveaux flux |

!!! warning "Ne pas confondre Public Cloud et RISE Private Cloud"
    La confusion fréquente provient du fait que les articles SAP sur la "fin de l'IDoc" concernent principalement l'édition **Public Cloud**, qui est un produit différent de RISE with SAP (Private Cloud). Dans le contexte de RISE (Private Cloud), l'IDoc reste pleinement supporté et classifié Level B Clean Core.

## 4. Stratégie SAP pour les nouveaux développements

SAP recommande une approche pragmatique : maintenir les flux IDoc existants qui fonctionnent correctement et utiliser les APIs Level A pour les nouveaux développements. L'arbre de décision suivant résume cette stratégie :

```mermaid
flowchart TD
    Q1{{"Flux IDoc existant ?"}}
    Q1 -->|Oui| Q2{{"Fonctionne correctement ?"}}
    Q1 -->|Non - nouveau besoin| NEW["Utiliser APIs Level A<br/>OData / SOAP / Business Events"]
    Q2 -->|Oui| KEEP["Maintenir le flux IDoc<br/>Level B — conforme Clean Core"]
    Q2 -->|Non - problèmes| Q3{{"Alternative API disponible ?"}}
    Q3 -->|Oui| MIGRATE["Migrer vers API Level A<br/>Utiliser Migration Assessment"]
    Q3 -->|Non| KEEP2["Maintenir IDoc<br/>SAP fournira l'alternative dans une future release"]

    style NEW fill:#d4e6f9,stroke:#4a90d9
    style KEEP fill:#d4f9d4,stroke:#2a8a2a
    style MIGRATE fill:#d4e6f9,stroke:#4a90d9
    style KEEP2 fill:#f9e4d4,stroke:#d97a2a
```

Le tableau suivant détaille les alternatives Level A recommandées par cas d'usage :

| Cas d'usage | IDoc actuel | Alternative Level A recommandée | Technologie |
|-------------|-------------|--------------------------------|-------------|
| Lecture/exposition de données SAP | N/A (IDoc = sortant) | OData APIs (V2/V4) via CDS Views | OData + RAP |
| Écriture/création de données SAP | IDoc entrant (ex: ORDERS05 inbound) | SOAP APIs ou RAP OData APIs | SOAP / OData |
| Notification de changement (fire-and-forget) | IDoc sortant déclenché par NAST | Business Events (format CloudEvents 1.0) | RAP Events |
| Notification + callback | IDoc + retour | Business Events + OData callback | RAP Events + OData |
| Export batch/fichier | IDoc + ALE massif | ODP extraction ou CDS Views via OData | ODP / OData |
| EDI avec partenaire externe (existant) | IDoc ORDERS/INVOIC/DESADV | **Maintenir l'IDoc** (Level B, conforme) | IDoc (Level B) |
| EDI avec partenaire externe (nouveau) | Aucun | SOAP/OData API + SAP Integration Suite | API Level A |

## 5. Outil Migration Assessment (SAP Integration Suite)

Depuis le deuxième trimestre 2025, SAP propose un outil **Migration Assessment** intégré à SAP Integration Suite. Cet outil permet d'évaluer systématiquement le parc IDoc existant et d'identifier les opportunités de modernisation.

Fonctionnalités principales :

- **Scan automatique** des interfaces IDoc existantes dans le système SAP
- **Proposition d'alternatives** API et Event-based pour chaque type IDoc identifié
- **Mapping** entre les IDocs legacy et leurs successeurs modernes (SOAP, OData, Events) référencés sur le SAP Business Accelerator Hub
- **Évaluation de la complexité** de migration pour chaque flux

!!! tip "Migration Assessment ne recommande pas de tout migrer"
    L'outil Migration Assessment ne recommande PAS de migrer tous les IDocs. Il identifie les IDocs pour lesquels une alternative Level A existe et évalue la complexité de migration. Les IDocs sans alternative restent en Level B -- ce n'est pas un problème.

## 6. Impact sur notre étude comparative

La clarification du statut Level B de l'IDoc a un impact direct sur les documents de notre étude dans `docs/3 - Flux - Connecteur SAP` :

| Document | Impact | Action |
|----------|--------|--------|
| 7 - Étude comparative (on-premise 1909) | Aucun -- IDoc Level B pleinement supporté | Aucune modification |
| 8 - Étude comparative (RISE) | Clarification nécessaire -- RISE Private Cloud = même statut IDoc que on-premise | Corrigé -- IDoc Level B dans RISE Private Cloud |
| 3 - Solution Custom | Utilisation IDoc via /sap/bc/idoc_xml = Level B, conforme Clean Core | Aucune modification |
| 6 - Solution ASAPIO ACI | Change Pointers = Level B, conforme Clean Core | Aucune modification |
| docs/4 - Flux - SAP Bonne pratique | IDoc toléré pour legacy, pas de nouveau flux = cohérent avec Level B | Aucune modification |

## 7. Recommandations pour SAP Noé (S/4HANA 1909)

1. **Maintenir les flux IDoc existants** -- ils sont Level B Clean Core, conformes et stables
2. **Ne pas créer de nouveaux flux IDoc** -- utiliser OData APIs + Business Events (conforme aux docs/4)
3. **Préparer la migration progressive** -- identifier les IDocs avec alternatives Level A via Migration Assessment
4. **Documenter le statut de chaque flux IDoc** -- inventaire WE05 + mapping vers les alternatives API
5. **Anticiper RISE Private Cloud** -- aucune action urgente sur les IDocs, ils seront supportés identiquement

!!! note "Synthèse"
    L'IDoc n'est pas un obstacle à la migration RISE. Les flux IDoc existants sur SAP Noé (S/4HANA 1909) continueront de fonctionner en RISE Private Cloud sans modification. La modernisation vers les APIs Level A est une démarche progressive et opportuniste, pas une urgence.

## Références

### Documentation SAP officielle

- **SAP Note 3578329** -- "Frameworks, Technologies and Development Patterns in Context of Clean Core Extensibility" -- source de référence pour les niveaux A/B/C/D
- **SAP Help -- BAPIs/IDocs in S/4HANA Cloud Public Edition** -- <https://help.sap.com/docs/SAP_S4HANA_CLOUD/0f69f8fb28ac4bf48d2b57b9637e81fa/2cf48091d5864284ac4541b86a8737fd.html>
- **SAP Simplification Lists** -- liste des types IDoc dépréciés/supprimés par release S/4HANA (disponible sur help.sap.com par version)

### Blogs SAP officiels (blogs.sap.com)

- **"ABAP Extensibility Guide -- Clean Core for SAP S/4HANA Cloud -- August 2025 Update"** -- blog officiel SAP sur le guide d'extensibilité ABAP adoptant les nouveaux niveaux
- **"Business Excellence with SAP's New Clean Core Extensibility Levels -- Why, What"** -- blog officiel SAP expliquant le modèle A/B/C/D
- **"Modernizing for a Clean Core: IDoc to Events & APIs in SAP PI/PO to..."** -- blog officiel SAP sur les recommandations Migration Assessment pour le remplacement d'IDoc
- **"Clean Core Maturity and the New Extensibility Levels"** -- blog officiel SAP sur les KPIs de maturité Clean Core incluant les niveaux ABCD

### Blogs communauté SAP

- **"IDocs are Still Safe for SAP S/4HANA -- Clean Core Level B"** -- analyse détaillée du statut Level B de l'IDoc (community.sap.com, 2025)
- **"SAP Cloud Integration: Move Away from Those IDoc Messages"** -- blog argumentant pour la modernisation IDoc vers SOAP APIs (community.sap.com, 2023)

### Documentation interne

- [7 - Étude comparative](./7%20-%20Étude%20comparative.md) -- étude comparative on-premise
- [8 - Étude comparative - Scénario RISE](./8%20-%20Étude%20comparative%20-%20Scénario%20RISE.md) -- étude comparative RISE
- [Annexe 02 - Intégration SAP IDoc formats de sérialisation](./Annexe%2002%20-%20Integration%20SAP%20IDoc%20formats%20de%20serialisation.md) -- formats IDoc
- [Annexe 03 - Guide pratique IDoc import-export](./Annexe%2003%20-%20Guide%20pratique%20IDoc%20import-export.md) -- guide /sap/bc/idoc_xml
- [IDoc comme connecteur d'intégration SAP](../4%20-%20Flux%20-%20SAP%20Bonne%20pratique/idoc-connecteur-d-integration-sap.md) -- IDoc comme connecteur
