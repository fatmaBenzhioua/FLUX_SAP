---
title: 4 - Noé - Flux - SAP Bonne pratique
---
# Vue d'ensemble — Architecture

***CDS · Events & Messaging · IDoc***

![Principe clé - Vision en 3 zones de responsabilité](figures/principe_cle_vision_en_3_zones_de_responsabilité.drawio)

> [!IMPORTANT]
> **Règle absolue** : Ce document décrit les **patterns d'intégration** de la Zone 1 SAP et les **connecteurs** qui les implémentent côté SAP Noé (composant Cx App dans l'architecture HIP). Leur rôle est d'**exposer ou émettre la donnée SAP de manière standardisée**, sans logique de routage, de transformation ni de format pivot — ces responsabilités appartiennent à la Zone 2 (ED Transport, Routage intelligent, MFT GoAnywhere, Boomi iPass, Solace, Kafka).

> [!NOTE]
> Ces patterns restent valables quelle que soit la version de S/4HANA — 1909, 2022, RISE ou cloud. La logique de décision ne change pas. Seule la technologie sous-jacente évolue d'une version à l'autre : OData v2 devient v4, ABAP HTTP + Solace devient Business Events RAP, Port IDoc XML Fichier reste supporté. Le bon connecteur se choisit par le besoin métier, pas par la version SAP.

## Arbre de décision global

```mermaid
flowchart TD
    Q1{{"Quel est le besoin<br/>d'intégration ?"}}

    Q1 -->|"Lire / exposer<br/>une donnée SAP"| CDS["🔵 CDS<br/>SEND_REPLY (OData)<br/>ou PUSH_ACK (batch ODP)"]
    Q1 -->|"Notifier un changement<br/>SAP (sans réponse)"| EVT_FF["🟢 Events<br/>PUB_SUB Fire & Forget<br/>+ CloudEvents 1.0"]
    Q1 -->|"Notifier + recevoir<br/>une réponse différée"| EVT_CB["🟢 Events<br/>PUB_SUB + OData Callback"]
    Q1 -->|"Export fichier<br/>volumineux planifié"| EVT_MFT["🟢 Events<br/>PUSH_ACK Batch<br/>MFT GoAnywhere"]
    Q1 -->|"Flux EDI<br/>partenaire existant"| IDOC["🟠 IDoc<br/>Port XML Fichier + MFT"]
    Q1 -->|"Nouveau flux EDI<br/>partenaire"| API["🔵 API OData<br/>+ HIP Boomi iPass<br/>(pas de nouvel IDoc)"]

    CDS --> REF_CDS["📄 CDS comme connecteur"]
    EVT_FF --> REF_EVT["📄 Events & Messaging"]
    EVT_CB --> REF_EVT
    EVT_MFT --> REF_EVT
    IDOC --> REF_IDOC["📄 IDoc comme connecteur"]
    API --> REF_IDOC

    style Q1 fill:#4a90d9,color:#fff,stroke:#2a5a8a
    style CDS fill:#d4e6f9,stroke:#4a90d9
    style EVT_FF fill:#d4f9d4,stroke:#2a8a2a
    style EVT_CB fill:#d4f9d4,stroke:#2a8a2a
    style EVT_MFT fill:#d4f9d4,stroke:#2a8a2a
    style IDOC fill:#f9e4d4,stroke:#d97a2a
    style API fill:#d4e6f9,stroke:#4a90d9
    style REF_CDS fill:#f0f0f0,stroke:#999
    style REF_EVT fill:#f0f0f0,stroke:#999
    style REF_IDOC fill:#f0f0f0,stroke:#999
```

## Implémentation technique par version

La technologie évolue, les patterns restent. Si le payload CloudEvents 1.0 est aligné dès 1909, la migration RISE se limite au remplacement du mécanisme de déclenchement — le format de message ne change pas.

| **Pattern** | **1909** | **2022+** | **RISE (S/4HANA Cloud)** |
|---|---|---|---|
| CDS — SEND_REPLY | OData v2 · CDS Z_C_ | OData v2 / v4 · CDS Z_C_ | OData v4 + RAP |
| CDS — PUSH_ACK batch | ODP Delta + MFT GoAnywhere | ODP Delta + MFT | ODP + Integration Suite BTP |
| CDS — PUB_SUB | ABAP HTTP + CDS Z_I_ → Solace | ABAP HTTP + CDS → Event Mesh option | Business Events RAP + Event Mesh |
| Events — PUB_SUB | ABAP HTTP Client + CloudEvents 1.0 | ABAP HTTP Client + CloudEvents 1.0 | Business Events RAP + Event Mesh BTP |
| Events — Batch MFT | ABAP + SFTP → MFT GoAnywhere | Inchangé — MFT hors périmètre SAP | Inchangé |
| IDoc — legacy EDI | Port WE21 XML Fichier → MFT → Boomi | Supporté — même configuration | Supporté — reconfigurer endpoint Boomi |

## Classification DICP — niveaux standard de départ

Réévaluer flux par flux selon la sensibilité réelle des données. Référence : 2.2 - Classification des flux applicatifs selon les critères DICP.

| **Connecteur / Pattern** | **D** | **I** | **C** | **P** | **Justification D** |
|---|---|---|---|---|---|
| CDS — SEND_REPLY | D3 | I3 | C3 | P3 | Sync bloque l'appelant · monitoring actif requis |
| CDS — PUSH_ACK batch | D2 | I3 | C2 | P3 | Batch rejouable J+1 · reprise manuelle tolérée |
| CDS — PUB_SUB | D3 | I2 | C2 | P2 | Événement manqué peut bloquer processus aval |
| Events — PUB_SUB | D3 | I2 | C2 | P2 | Retry broker structurel · quasi temps réel |
| Events — Batch MFT | D2 | I2 | C2 | P2 | Batch rejouable · MFT hors périmètre SAP |
| IDoc — tous patterns | D2 | I2 | C2 | P2 | Asynchrone · rejeu manuel BD87/WE19 |

> [!NOTE]
> D3 pour les patterns synchrones et événementiels quasi temps réel — un appel ou événement manqué bloque immédiatement. D2 pour les patterns batch et IDoc — reprise possible le lendemain, tolérance J-7.

## Règles communes à tous les connecteurs

| **#** | **Règle** | **Connecteurs** |
|---|---|---|
| 1 | CloudEvents 1.0 sur tout payload événementiel — garantit compatibilité RISE sans refonte | Events A, B · CDS Pattern C |
| 2 | Correlation-ID propagé sur tous les flux (batch, événement, synchrone) | Tous |
| 3 | Producteur ABAP = pur sortant — lecture CDS ou IDoc existant, jamais d'écriture dans le même programme | Events A, B, C |
| 4 | CDS source : toujours via CDS View avec DCL actif — jamais de lecture directe de table | CDS · Events · Batch |
| 5 | Aucun nouveau flux IDoc — OData + HIP Boomi iPass pour tout nouveau besoin EDI | IDoc |
| 6 | Évaluer les niveaux DICP flux par flux selon la sensibilité réelle des données | Tous |

## Pages détaillées par connecteur

- [CDS — connecteur d'intégration SAP](./cds-connecteur-d-integration-sap.md)
- [IDoc — connecteur d'intégration SAP](./idoc-connecteur-d-integration-sap.md)
- [Events & Messaging — connecteurs d'intégration SAP](./events-messaging-connecteurs-d-integration-sap.md)
