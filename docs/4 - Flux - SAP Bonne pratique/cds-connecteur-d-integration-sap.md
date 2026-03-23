---
page_id: "5880873104"
title: CDS — Connecteur d'intégration SAP
---

# CDS — Connecteur d'intégration SAP

## 1. Principe

Une CDS View est la couche de lecture standardisée des données HANA. Elle expose un objet métier sans jamais exposer directement les tables internes SAP.

> [!IMPORTANT]
> Règle absolue : la CDS reste en Zone 1 — aucune logique métier cross-applicative, aucun routage.

## 2. Modèle VDM — socle commun

3 couches obligatoires quelle que soit la version S/4HANA. Aucun raccourci.

| Couche | Préfixe | Rôle | Règle clé |
|---|---|---|---|
| **Basic Interface** | Z\_I\_ / I\_ | Accès table HANA | 1 table · pas de logique · jamais exposée directement |
| **Composite** | Z\_C\_ (interne) | Enrichissement, associations | Construit sur Basic uniquement |
| **Consumption** | Z\_C\_ (exposé) | Exposition API / UI / BI | @OData.publish ou @Analytics + DCL obligatoire |
| **Extension** | Z\_E\_ | Ajout de champs Z | EXTEND VIEW uniquement — jamais de copie |

## 3. Arbre de décision

3 questions pour identifier la bonne CDS, les annotations et le connecteur Zone 2.

### Q1 — Existe-t-il une CDS standard SAP qui couvre le besoin ?

| Réponse | Situation | Action |
|---|---|---|
| **Oui** | Elle couvre tous les champs nécessaires | Utiliser directement — ne pas recréer |
| **Part.** | Il manque des champs Z métier | CDS standard + EXTEND VIEW Z\_E\_xxx · voir Pattern E |
| **Non** | Besoin non couvert par SAP | Créer une CDS custom — passer à Q2 |

### Q2 — Quel est le type d'échange ?

| Type | Description | Pattern |
|---|---|---|
| **Sync** | Requête / réponse synchrone temps réel | Pattern A — SEND\_REPLY · Consumption Z\_C\_ · OData |
| **Batch** | Export planifié vers un système cible | Pattern B — PUSH\_ACK · voir Q3 pour la volumétrie |
| **Event** | Notification événementielle | Pattern C — PUB\_SUB · Basic Z\_I\_ + ABAP |
| **BI** | Analytics / alimentation BI — lecture seule | Pattern D — Reporting · Consumption analytique Z\_A\_ |

### Q3 — Quelle est la volumétrie quotidienne ? (Pattern B uniquement)

| Volume / Jour | CDS | Couche VDM | Connecteur Zone 2 |
|---|---|---|---|
| < 10 000 | Z\_C\_xxx | Consumption | OData v2 / v4 |
| 10 000 — 500 000 | Z\_C\_ ou Z\_I\_ | Consumption / Basic | ODP Delta + MFT |
| > 500 000 / Init Load | Z\_I\_ ou Z\_C\_ | Basic / Composite | ODP FULL + MFT |

## 4. Synthèse des patterns

| Pattern | Couche CDS | Annotations clés | Connecteur Zone 2 |
|---|---|---|---|
| **A — SEND\_REPLY** | Consumption Z\_C\_ | @OData.publish · @ObjectModel.etagMaster | OData v2 / v4 |
| **B — PUSH\_ACK** | Conso / Basic | LastChangeDateTime · ODP Delta | ODP + MFT |
| **C — PUB\_SUB** | Basic Z\_I\_ | @VDM.viewType: #BASIC · key stable | ABAP + broker |
| **D — Reporting** | Consumption Z\_A\_ | @Analytics.query · @Aggregation.default | Datasphere / BW |
| **E — Extension** | Extension Z\_E\_ | EXTEND VIEW · Nullable | Transparent A–D |

## 5. Classification DICP des patterns CDS

Les niveaux ci-dessous sont des **niveaux standard de départ**, déduits de la nature de chaque pattern — pas du contenu des données. Le niveau maximal atteignable est 4 sur chaque critère. Réévaluer flux par flux selon la sensibilité réelle des données. Pour les définitions complètes des échelles, se référer à : ***2.2 - Classification des flux applicatifs selon les critères DICP.***

| Pattern | D | I | C | P | Tech / Connecteur | Mécanismes Zone 2 | Exemple |
|---|---|---|---|---|---|---|---|
| **A — SEND\_REPLY** | D3 | I3 | C3 | P3 | OData v2 (1909) · OData v4 / RAP (RISE) | TLS 1.3 · OAuth2 · Monitoring actif · Logs centralisés | Commandes clients · Stock temps réel · Fiche tiers |
| **B — PUSH\_ACK** | D2 | I3 | C2 | P3 | ODP Delta / FULL · MFT GoAnywhere | Correlation-ID · Retry + alerte · Logs horodatés | Export produits WMS · Synchro ERP tiers · Chargement initial |
| **C — PUB\_SUB** | D3 | I2 | C2 | P2 | ABAP + Solace (1909) · Event Mesh (RISE) · CloudEvents v1.0 | SHA256 obligatoire · Déduplication Zone 2 · Logs BAL | Création commande · Modif. stock → ERP · Changement statut |
| **D — Reporting** | D1 | I1 | C2 | P1 | OData Analytics · Datasphere / BW | DCL actif · Accès restreint · Logs standards | Dashboard ventes · Alimentation BI |

> [!WARNING]
> Si les données sont sensibles (RGPD, financier, stratégique) : monter C et P à 3 ou 4 et appliquer les mécanismes correspondants de la section 5.1.

### 5.1 Niveaux détaillés par critère

Pour chaque critère et chaque niveau, le tableau indique exactement **ce qu'il faut ajouter en Zone 1 (annotations CDS)** et **ce qu'il faut activer en Zone 2 (mécanismes techniques)**. Légende : **●** = obligatoire · **○** = recommandé.

#### D — Disponibilité

| Niveau | Description | Zone 1 — Annotations CDS | Zone 2 — Mécanismes à activer |
|---|---|---|---|
| **D1** | **Minimal** — Aucune contrainte. Interruption sans impact. | ○ — | ○ — |
| **D2** | **Standard** — Reprise < 7 jours. Perte J-7 tolérée. | ● $skiptoken sur OData si > 1 000 lignes · ○ @VDM.viewType: #CONSUMPTION — ODP activable si besoin | ○ Monitoring basique · alerte manuelle · ○ Batch rejouable J+1 |
| **D3** | **Fort** — Rétablissement < 24h. Perte J-1 max. | ● $skiptoken obligatoire (données perdues sans lui) · ● @ObjectModel.etagMaster: 'LastChangeDateTime' · ○ key stable exposée | ● Monitoring actif + alerte automatique < 24h · ● Retry automatique avec backoff · ○ Supervision flux Zone 2 |
| **D4** | **Maximal** — Haute disponibilité. Zéro tolérance. | ● $skiptoken + @ObjectModel.etagMaster · ● key immuable exposée | ● Architecture HA · bascule automatique · ● RPO = 0 · zéro perte de données · ● Supervision temps réel + PCA déclaré |

#### I — Intégrité

| Niveau | Description | Zone 1 — Annotations CDS | Zone 2 — Mécanismes à activer |
|---|---|---|---|
| **I1** | **Minimal** — Lecture seule ou données sans impact. | ● key définie — minimum structurel CDS | ○ — |
| **I2** | **Standard** — Contrôles a posteriori. Rejeu possible. | ● key obligatoire · ● LastChangeDateTime exposé · ○ @ObjectModel.etagMaster si update possible | ○ Validation schéma côté consommateur · ○ Idempotence recommandée |
| **I3** | **Fort** — Intégrité critique. Détection + retour arrière. | ● key stable immuable · ● LastChangeDateTime exposé · ● @ObjectModel.etagMaster: 'LastChangeDateTime' — HTTP 412 si conflit · ● SHA256 dans payload (PUB\_SUB) | ● Idempotence via Correlation-ID · ● Validation schéma à la réception · ● Rejet + alerte si checksum KO |
| **I4** | **Maximal** — Authenticité garantie. Non-répudiation. | ● key + @ObjectModel.etagMaster · ● LastChangeDateTime — horodatage source | ● Signature cryptographique du payload · ● Non-répudiation · contrôle d'origine · ● Stockage immuable côté consommateur |

#### C — Confidentialité

| Niveau | Description | Zone 1 — Annotations CDS | Zone 2 — Mécanismes à activer |
|---|---|---|---|
| **C1** | **Minimal** — Données publiques ou sans valeur sensible. | ○ @AccessControl.authorizationCheck: #NOT\_REQUIRED acceptable | ○ — |
| **C2** | **Standard** — Protection de base. Divulgation sans conséquence majeure. | ● @AccessControl.authorizationCheck: #CHECK · ● DCL actif avec rôle PFCG défini · ○ @EndUserText.label renseigné | ● Auth applicative (user technique dédié) · ○ TLS 1.2+ |
| **C3** | **Fort** — Données sensibles ou internes. Cloisonnement requis. | ● @AccessControl.authorizationCheck: #CHECK · ● DCL strict — restriction par SalesOrg / User / Rôle · ● Champs sensibles exclus explicitement (pas de SELECT \*) · ○ @PersonalData.isPotentiallySensitive: true si données perso | ● TLS 1.3 obligatoire · ● OAuth2 · Validation du SourceSystem · ● Cloisonnement réseau Zone 2 |
| **C4** | **Maximal** — RGPD · financier · stratégique · réglementé. | ● @AccessControl.authorizationCheck: #CHECK · ● DCL strict + restriction maximale · ● @PersonalData.isPotentiallySensitive: true · ● Champs sensibles masqués ou exclus | ● Chiffrement mutuel (mTLS) · ● SIEM + alertes temps réel · ● Cloisonnement strict · audit d'accès |

#### P — Preuve (Traçabilité)

| Niveau | Description | Zone 1 — Annotations CDS | Zone 2 — Mécanismes à activer |
|---|---|---|---|
| **P1** | **Aucun** — Aucune exigence de traçabilité. | ○ — | ○ — |
| **P2** | **Standard** — Logs locaux techniques suffisants. | ● @EndUserText.label — identifie la donnée dans les logs · ○ @API.state: #RELEASED — version stable de l'interface | ○ Logs applicatifs locaux conservés · ○ Correlation-ID recommandé |
| **P3** | **Fort** — Logs centralisés · horodatage fiable · rétention 90j. | ● @EndUserText.label obligatoire · ● LastChangeDateTime exposé — horodatage source · ● key stable exposée — traçabilité de l'objet | ● Correlation-ID dans tous les flux (batch + event) · ● Logs BAL centralisés · rétention 90 jours · ● Horodatage fiable (NTP synchronisé) |
| **P4** | **Maximal** — Non-répudiation · horodatage légal · audit externe. | ● LastChangeDateTime exposé · ● key immuable exposée | ● Horodatage légal certifié · ● Signature des logs · ● Stockage immuable · audit externe possible · ● SIEM avec alertes |

> [!NOTE]
> Référence complète des mécanismes Zone 2 : 2.2 - Classification des flux applicatifs selon DICP · Annexe 4 - Exigences DICP

## 6. Trajectoire

Les patterns A–E sont stables quelle que soit la version. Seule la technologie sous-jacente évolue.

| Pattern | 1909 | 2022+ | RISE / 2025+ |
|---|---|---|---|
| A — SEND\_REPLY | OData v2 | OData v2 / v4 | OData v4 + RAP |
| B — PUSH\_ACK | ODP + MFT | ODP + MFT | ODP + Integration Suite BTP |
| C — PUB\_SUB | ABAP + Solace | ABAP + Event Mesh option | Business Events + Event Mesh |
| D — Reporting | OData Analytics | OData Analytics + Datasphere | Datasphere natif |
| E — Extension | EXTEND VIEW Z\_E\_ | EXTEND VIEW Z\_E\_ | Extend View ou Side-by-Side BTP |

## Annexes techniques

*Annotations complètes · Exemples de code · Règles de production*

*Chaque annexe correspond à un pattern de l'arbre de décision.*

### Pattern A — SEND\_REPLY

*Consumption Z\_C\_ · OData synchrone · D3-I3-C3-P3*

**Cas d'usage** : Requête / réponse en temps réel pour un objet précis (commande, stock, tiers).

**CDS / Connecteur** : Couche Consumption (Z\_C\_) · Connecteur OData v2 (1909) → OData v4 / RAP (RISE)

#### Annotations obligatoires

| Annotation / Règle | Valeur |
|---|---|
| @API.state | #RELEASED |
| @VDM.viewType | #CONSUMPTION |
| @OData.publish | true |
| @AccessControl.authorizationCheck | #CHECK |
| @ObjectModel.etagMaster | LastChangeDateTime — HTTP 412 si conflit |
| @EndUserText.label | Libellé fonctionnel |

#### Exemple

```abap
@API.state: #RELEASED
@VDM.viewType: #CONSUMPTION
@OData.publish: true
@AccessControl.authorizationCheck: #CHECK
@ObjectModel.etagMaster: 'LastChangeDateTime'
define view Z_C_SalesOrderAPI
  as select from I_SalesOrder {
    key SalesOrder,
    SoldToParty,
    TotalNetAmount,
    LastChangeDateTime
}
```

#### Règles de production

- `$filter` sur clé métier + `$top` obligatoires à chaque appel
- `$skiptoken` si résultats > 1 000 lignes — sinon données perdues
- DCL actif · TLS 1.3 · OAuth2 · Logs centralisés (P3)

> [!WARNING]
> `$skiptoken` absent = données perdues au-delà de la page 1.

#### Stabilité de l'interface — Release Contract

Toute CDS exposée comme connecteur doit avoir un **contrat de stabilité déclaré**. Ce contrat est l'engagement que l'interface ne cassera pas les consommateurs lors d'une mise à jour S/4HANA.

- **C1** : Compatibility Contract 1 — Usage interne système — Standard pour tout développement custom
- **C2** : Compatibility Contract 2 — API distante externe — Réservé aux vues SAP standard livrées officiellement

**En pratique :** pour du custom, **C1 est la règle**. C2 n'est pas un objectif à atteindre pour les projets clients — c'est un contrat géré par SAP sur ses propres livrables.

> [!WARNING]
> **Sur S/4HANA 1909**, la pose du contrat est possible mais purement déclarative — aucun contrôle automatique. **Sur 2022+**, le contrat est enforced automatiquement par l'ATC au transport.

### Pattern B — PUSH\_ACK

*Consumption / Basic · ODP batch · D2-I3-C2-P3*

**Cas d'usage** : Export planifié vers WMS, ERP tiers, BI. Seuls les enregistrements modifiés sont envoyés.

#### CDS selon volumétrie

| Volume | CDS | Couche | Connecteur |
|---|---|---|---|
| < 10 000 | Z\_C\_xxx | Consumption | OData / ODP Delta |
| 10k — 500k | Z\_C\_ / Z\_I\_ | Consumption / Basic | ODP Delta + MFT |
| > 500k / Init | Z\_I\_ / Z\_C\_ | Basic / Composite | ODP FULL + MFT |

#### Annotations obligatoires

| Annotation / Règle | Valeur |
|---|---|
| @API.state | #RELEASED |
| @VDM.viewType | #CONSUMPTION ou #BASIC selon volume |
| @EndUserText.label | Libellé fonctionnel |
| LastChangeDateTime | Obligatoire — base du calcul delta |

#### Exemple

```abap
@API.state: #RELEASED
@VDM.viewType: #CONSUMPTION
define view Z_C_ProductExport
  as select from I_Product {
    key Product,
    ProductDescription,
    BaseUnit,
    LastChangeDateTime
}
```

#### Règles de production

- Correlation-ID dans le nom de fichier ET dans l'en-tête
- Fenêtre batch planifiée — pas d'appel ad hoc en production
- `SELECT *` interdit · Logs horodatés centralisés (P3)

> [!TIP]
> Delta token ODP préféré à LastChangeDateTime pour gros volumes.

### Pattern C — PUB\_SUB

*Basic Z\_I\_ · événementiel ABAP · D3-I2-C2-P2*

**Cas d'usage** : Notification quasi temps réel dès qu'un objet SAP change. La CDS détecte le delta — l'ABAP publie.

**CDS / Connecteur** : Couche Basic (Z\_I\_) — détection delta · Connecteur ABAP → Solace (1909) / Event Mesh (RISE)

#### Annotations obligatoires

| Annotation / Règle | Valeur |
|---|---|
| @API.state | #RELEASED |
| @VDM.viewType | #BASIC |
| key | Clé stable — identifiant unique de l'objet |
| LastChangeDateTime | Ou champ de détection équivalent |

#### Exemple

```abap
define view Z_I_SalesOrderDelta
  as select from VBAK {
    key VBELN as SalesOrder,
    ERDAT as CreationDate,
    AEDAT as LastChangeDate
}
```

Payload CloudEvents :

```json
{
  "specversion": "1.0",
  "id": "<corr-id>",
  "checksum": "<SHA256>"
}
```

#### Règles de production

- CloudEvents v1.0 — compatible Event Mesh RISE
- SHA256 obligatoire · Correlation-ID = id CloudEvents · Déduplication Zone 2

> [!TIP]
> CloudEvents v1.0 dès aujourd'hui = compatibilité Event Mesh RISE garantie.

### Pattern D — Reporting / Analytics

*Consumption Z\_A\_ · lecture seule · D1-I1-C2-P1*

**Cas d'usage** : Alimentation BI (Datasphere, BW). Données agrégées, lecture seule.

#### Annotations obligatoires

| Annotation / Règle | Valeur |
|---|---|
| @API.state | #RELEASED |
| @VDM.viewType | #CONSUMPTION |
| @Analytics.query | true |
| @Aggregation.default | #SUM / #MAX / #MIN |
| @AccessControl.authorizationCheck | #CHECK + DCL actif |

#### Exemple

```abap
@Analytics.query: true
define view Z_A_SalesPerRegion
  as select from Z_C_SalesOrder {
    SalesRegion,
    @Aggregation.default: #SUM
    TotalNetAmount
}
```

> [!IMPORTANT]
> Lecture seule — jamais pour flux transactionnel ou export batch.

### Pattern E — Extension Z\_E\_

*Champs Z sans modifier la vue d'origine*

#### Annotations / Règles

| Annotation / Règle | Valeur |
|---|---|
| EXTEND VIEW | Obligatoire — jamais de copie |
| Champ nullable | Tout champ Z\_E\_ doit être nullable côté consommateur |
| Business Context | Passer par Business Context SAP — pas de table Z isolée |

#### Exemple

```abap
extend view Z_I_SalesOrder with Z_E_SalesOrder {
    _SalesOrder.ZZ_CustomField1 as CustomField1
}
```

> [!WARNING]
> Le flux doit fonctionner si le champ Z\_E\_ est vide ou absent.

## Checklist — valable toutes versions

| # | Règle | Réf. |
|---|---|---|
| 1 | VDM strict — Basic → Composite → Consumption — zéro raccourci | Toutes |
| 2 | @API.state · @VDM.viewType · @AccessControl · @EndUserText.label | Toutes |
| 3 | DCL actif sur toutes les Consumption Views exposées | A, B, D |
| 4 | Zéro accès direct table depuis une Consumption View | Toutes |
| 5 | CloudEvents v1.0 sur les flux PUB\_SUB | C |
| 6 | Champs Z\_E\_ nullables et facultatifs côté consommateur | E |
| 7 | Correlation-ID sur tous les flux batch et événementiels | B, C |
| 8 | Évaluer les niveaux DICP flux par flux selon sensibilité des données | Sect. 5 |

---

*Références : 2.2 - Classification des flux DICP · 3.3 - Spécification architecture flux · Annexe 4 - Exigences DICP*
