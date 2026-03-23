---
page_id: "5882708017"
title: Annexe 01 - Étude des coûts
---

[[_TOC_]]

# Étude des coûts — TCO comparatif

Cette annexe fournit l'analyse du **coût total de possession** (TCO — *Total Cost of Ownership*) sur trois ans pour les quatre solutions d'intégration SAP évaluées dans l'[étude comparative](./7 - Étude comparative.md). L'objectif est de compléter l'évaluation multicritère par une dimension financière factuelle, en distinguant les coûts de licence, de développement, d'infrastructure, de formation, de maintenance et de support.

!!! warning
    Les montants de cette annexe sont à compléter avec les devis fournisseurs et les estimations internes. Les cellules vides doivent être renseignées avant toute décision.

## Hypothèses de calcul

| Hypothèse               | Valeur                          |
| ----------------------- | ------------------------------- |
| Horizon de calcul       | 3 ans                           |
| Nombre de flux SAP      | (à définir)                     |
| Nombre de systèmes SAP  | 1 production + 2 non-production |
| Volumétrie quotidienne  | (à définir)                     |
| Équipe interne STIME    | (à définir ETP)                 |
| TJM interne STIME       | (à définir)                     |
| TJM prestataire externe | (à définir)                     |

## Coûts par solution

### Solution 1 — Custom (BTP)

| Poste de coût                              | Année 1 | Année 2 | Année 3 | Total 3 ans | Commentaire |
| ------------------------------------------ | ------- | ------- | ------- | ----------- | ----------- |
| Licence SAP BTP (Cloud Foundry)            |         |         |         |             |             |
| Développement initial (interne)            |         |         |         |             |             |
| Développement initial (prestataire)        |         |         |         |             |             |
| Infrastructure (BTP runtime, DB, services) |         |         |         |             |             |
| Formation équipe                           |         |         |         |             |             |
| Maintenance corrective (interne)           |         |         |         |             |             |
| Maintenance évolutive (interne)            |         |         |         |             |             |
| Support SAP BTP                            |         |         |         |             |             |

### Solution 2 — SAP Integration Suite

| Poste de coût                              | Année 1 | Année 2 | Année 3 | Total 3 ans | Commentaire |
| ------------------------------------------ | ------- | ------- | ------- | ----------- | ----------- |
| Licence SAP Integration Suite              |         |         |         |             |             |
| Licence SAP Advanced Event Mesh (AEM)      |         |         |         |             |             |
| Edge Integration Cell (si retenu)          |         |         |         |             |             |
| Développement iFlows (interne/prestataire) |         |         |         |             |             |
| Infrastructure SAP BTP                     |         |         |         |             |             |
| Formation équipe (SAP IS, Groovy, iFlows)  |         |         |         |             |             |
| Maintenance corrective                     |         |         |         |             |             |
| Maintenance évolutive                      |         |         |         |             |             |
| Support SAP                                |         |         |         |             |             |

### Solution 3 — Boomi for SAP

| Poste de coût                           | Année 1 | Année 2 | Année 3 | Total 3 ans | Commentaire |
| --------------------------------------- | ------- | ------- | ------- | ----------- | ----------- |
| Licence Boomi (existante — déjà payée)  |         |         |         |             |             |
| Licence add-on Boomi for SAP (Invixo)   |         |         |         |             |             |
| Infrastructure Boomi Atom (existante)   |         |         |         |             |             |
| Transport ABAP + validation Basis       |         |         |         |             |             |
| Développement processus Boomi           |         |         |         |             |             |
| Formation add-on SAP                    |         |         |         |             |             |
| Maintenance corrective (Boomi + Invixo) |         |         |         |             |             |
| Maintenance évolutive                   |         |         |         |             |             |
| Support Invixo (add-on ABAP)            |         |         |         |             |             |

### Solution 4 — ASAPIO ACI

| Poste de coût                                 | Année 1 | Année 2 | Année 3 | Total 3 ans | Commentaire |
| --------------------------------------------- | ------- | ------- | ------- | ----------- | ----------- |
| Licence ASAPIO ACI                            |         |         |         |             |             |
| Transport ABAP + validation Basis             |         |         |         |             |             |
| Configuration ASAPIO                          |         |         |         |             |             |
| Complément pour Mode Fichier (autre solution) |         |         |         |             |             |
| Formation                                     |         |         |         |             |             |
| Maintenance                                   |         |         |         |             |             |
| Support ASAPIO                                |         |         |         |             |             |

## Synthèse comparative TCO

| Poste                  | Custom (BTP) | SAP IS (CPI) | Boomi for SAP | ASAPIO ACI |
| ---------------------- | ------------ | ------------ | ------------- | ---------- |
| Licences (3 ans)       |              |              |               |            |
| Développement initial  |              |              |               |            |
| Infrastructure (3 ans) |              |              |               |            |
| Formation              |              |              |               |            |
| Maintenance (3 ans)    |              |              |               |            |
| Support (3 ans)        |              |              |               |            |
| **Total TCO 3 ans**    |              |              |               |            |

## Coûts cachés et risques financiers

| Risque / Coût caché                        | Custom | SAP IS | Boomi for SAP | ASAPIO |
| ------------------------------------------ | ------ | ------ | ------------- | ------ |
| Dépassement de délai développement initial | Élevé  | Moyen  | Faible        | Faible |
| Augmentation tarif licence annuel          | Moyen  | Élevé  | Moyen         | Moyen  |
| Dépendance compétences rares               | Élevé  | Moyen  | Faible        | Faible |
| Coût de sortie (vendor lock-in)            | Moyen  | Élevé  | Moyen         | Faible |
| Impact Clean Core (add-on ABAP)            | N/A    | N/A    | Moyen         | Moyen  |
| Coût d'un complément Mode Fichier (ASAPIO) | N/A    | N/A    | N/A           | Élevé  |

!!! warning "Scoring comparatif"
    Le scoring des coûts dans l'étude comparative (`7 - Étude comparative.md`) doit être révisé une fois cette annexe complétée. Le score actuel (Custom 3/5, SAP IS 2/5, Boomi 2/5, ASAPIO 3/5) est provisoire et potentiellement biaisé : il pénalise les licences récurrentes mais sous-estime le coût de développement custom et l'abonnement SAP BTP. Une analyse TCO complète est nécessaire avant toute décision.

## Références

- [Étude comparative des solutions d'intégration SAP](./7 - Étude comparative.md)
- [Solution Custom — Connecteur SAP sur BTP](./3 - Solution Custom - Connecteur SAP sur BTP)
- [Solution SAP Integration Suite](./4 - Solution SAP Integration Suite.md)
- [Solution Boomi SAP Connector](./5 - Solution Boomi SAP Connector.md)
- [Solution ASAPIO ACI](./6 - Solution ASAPIO ACI.md)
