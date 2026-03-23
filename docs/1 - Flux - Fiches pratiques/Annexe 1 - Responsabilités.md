---
page_id: "5824381279"
title: Annexe 1 - Responsabilités
---

Ce document définit les **responsabilités** de chaque acteur dans le cycle de vie des flux inter-applicatifs impliquant SAP Noé.

!!! info "Documents liés"
    - **Classification DICP** : voir l'**Annexe 2 - Classification des flux applicatifs selon les critères DICP**
    - **Stockage et nommage des CI** : voir l'**Annexe 3 - Stockage des Contrats d'Interface (CI)**
    - **Contenu d'un CI** : voir le document **2.4 - Rédaction du Contrat d'Interface (CI)**
    - **Mesures techniques** : voir le document **3 - Mesures techniques**

---

[[_TOC_]]

---

# Principes généraux

* Chaque flux inter-applicatif impliquant SAP Noé doit être documenté dans **LeanIX** et accompagné d'un **Contrat d'Interface (CI)**.
* La création et la maintenance relèvent des **Responsables Applicatifs / Solution Leads (RA/SL)**, avec l'appui de l'**architecte système** pour la cohérence d'ensemble.
* Le **Centre de Service Échange de Données (CDS)** assure :

  + **L'implémentation concrète** des flux (développement, configuration, mapping, transformations).
  + **La participation à la conception** des flux, en apportant son expertise technique.
* Le **Centre de Service Supervision** est responsable de la **mise en place et du suivi de la supervision** (alertes, SLA, monitoring).

# Responsable du flux (contenu fonctionnel et documentaire)

| **Cas** | Responsable du contenu fonctionnel et documentaire |
| --- | --- |
| Flux sortant de Noé | **RA/SL Noé** |
| Flux entrant depuis une application interne STIME (avec un RA/SL interne) | **RA/SL de l'application source** |
| Flux entrant depuis une application externe (sans RA/SL interne) | **RA/SL de l'application cible** |

# Cas d'usage

## Création d'un nouveau flux

* **RA/SL source** (avec l'architecte système) : crée la fiche flux dans LeanIX, génère l'identifiant `FLxxxx`, rédige le CI.
* **RA/SL cible** : contribue à la validation des besoins.
* **Architecte système** : définit le **pattern d'échange** et garantit la cohérence globale.
* **CDS Échange de Données** : participe à la conception en apportant son expertise technique et **implémente le flux**.
* **Centre de Service Supervision** : configure la supervision applicative et technique.

## Modification des données à la source

1. **RA/SL source** : identifie la modification, met à jour le CI, informe le RA/SL cible.
2. **RA/SL cible** : confirme si les données modifiées sont nécessaires.
3. **CDS Échange de Données** : analyse l'impact, participe à la conception si un ajustement est requis, puis **implémente l'évolution** du flux.
4. **Centre de Service Supervision** : adapte la supervision si la modification impacte le suivi.
5. **Architecte système** : impliqué en cas de changement structurant (impactant le pattern ou l'architecture d'ensemble).

## Modification des besoins à la cible

1. **RA/SL cible** : identifie un nouveau besoin fonctionnel.
2. **RA/SL cible contacte le RA/SL source** pour confirmer la disponibilité de la donnée.
3. **RA/SL source** : met à jour le CI si nécessaire.
4. **Architecte système** : valide si le besoin implique une évolution du **pattern** ou de la logique d'intégration.
5. **CDS Échange de Données** : participe à la conception et **implémente les évolutions techniques**.
6. **Centre de Service Supervision** : adapte les contrôles de supervision si nécessaire.

## Modification technique du flux (hors données)

Cas : protocole, fréquence, migration technique.

* **RA/SL source** : met à jour CI et LeanIX.
* **RA/SL cible** : valide l'absence d'impact fonctionnel.
* **Architecte système** : valide le **pattern technique** à appliquer et la cohérence avec les standards.
* **CDS Échange de Données** : participe à la conception puis implémente techniquement la modification.
* **Centre de Service Supervision** : ajuste la supervision associée.

# Gouvernance

* Le **RA/SL** reste responsable du **contenu fonctionnel et documentaire** (CI et fiche LeanIX).
* L'**architecte système** définit les **patterns d'échange** et veille à la cohérence globale.
* Le **CDS Échange de Données** participe à la **conception** et est responsable de l'**implémentation technique** des flux.
* Le **Centre de Service Supervision** met en place et maintient la **supervision** des flux.

# Synthèse des responsabilités par cas

| Cas | RA/SL Source | RA/SL Cible | Architecte système | CDS Échange de Données | CDS Supervision |
| --- | --- | --- | --- | --- | --- |
| **Création de flux** | Crée fiche LeanIX + CI | Valide besoins | Définit pattern + cohérence | Participe à conception + implémente flux | Met en place supervision |
| **Modification données source** | MAJ CI + informe cible | Vérifie usage données | Valide si changement structurant | Participe conception + implémente évolution | Adapte supervision |
| **Modification besoins cible** | Vérifie dispo données + MAJ CI | Identifie besoin | Valide si changement de pattern | Participe conception + implémente évolution | Adapte supervision |
| **Modification technique flux** | MAJ CI/LeanIX | Valide non-impact fonctionnel | Définit pattern technique + cohérence | Participe conception + implémente modification | Ajuste supervision |

Ainsi:

* **Architecte système** = propriétaire des **patterns** et garant de la cohérence.
* **CDS Échange de Données** = **implémente** et **co-conçoit** les flux.
* **RA/SL** = garant documentaire et fonctionnel.
* **CDS Supervision** = responsable du suivi opérationnel.

