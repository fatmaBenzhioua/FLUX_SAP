---
page_id: "5881135242"
title: Events & Messaging — Connecteurs d'intégration SAP
---

# Events & Messaging — Connecteurs d'intégration SAP

## Principe

Ce document couvre les connecteurs événementiels et messaging disponibles en SAP S/4HANA 1909 et leur évolution sur RISE. Le pattern est présenté d'abord — les possibilités techniques par version sont détaillées dans les annexes.

> [!IMPORTANT]
> Règle en 1909 : SAP n'a pas de Business Events natifs. Toute architecture événementielle repose sur ABAP custom. L'enjeu est de choisir les connecteurs qui minimisent la dette avant RISE — et d'aligner les payloads sur CloudEvents 1.0 dès maintenant.

> [!TIP]
> Quand CDS ou IDoc existent déjà : si une CDS View ou un IDoc couvre le besoin, l'encapsuler dans le programme ABAP HTTP Client — ne pas re-lire les tables directement. Le producteur ABAP lit via CDS (avec DCL actif) ou récupère l'IDoc XML et publie le payload CloudEvents. C'est le seul moyen de rester Clean Core.

## Arbre de décision

### Q1 — Quel est le besoin ?

| Besoin | Description | Orientation |
|--------|-------------|-------------|
| **Événement** | Notifier un système externe d'un changement SAP | PUB\_SUB — passer à Q2 |
| **Batch** | Envoyer un fichier volumineux de manière asynchrone | Pattern C — PUSH\_ACK MFT · voir Annexe C |
| **EDI** | Envoyer un message EDI à un partenaire | Flux existant : maintenir IDoc · Nouveau flux : API + HIP Boomi iPass · voir doc IDoc |

### Q2 — Une réponse métier est-elle attendue ?

| Réponse | Description | Orientation |
|---------|-------------|-------------|
| **Non** | Pas de réponse — Fire & Forget | Pattern A — PUB\_SUB Fire & Forget · voir Annexe A |
| **Oui** | Réponse métier différée requise | Pattern B — PUB\_SUB + OData Callback · voir Annexe B |

## Synthèse des patterns

| Pattern | Usage | DICP standard | Annexe |
|---------|-------|---------------|--------|
| **A — PUB\_SUB Fire & Forget** | Notifier sans attendre de réponse — quasi temps réel | D3-I2-C2-P2 | A |
| **B — PUB\_SUB + OData Callback** | Notifier avec réponse métier différée | D3-I2-C2-P2 | B |
| **C — PUSH\_ACK Batch MFT** | Export volumétrique planifié | D2-I2-C2-P2 | C |

> [!NOTE]
> D3 pour PUB\_SUB (vs D2 pour Batch) : un événement manqué peut bloquer immédiatement un processus aval. Le retry automatique est structurel au paradigme broker — il ne dépend pas d'une action manuelle. C'est ce qui justifie D3. Sans retry actif configuré côté broker, D3 n'est pas atteint en pratique. Batch : reprise manuelle tolérée J+1 — D2 standard.

## Trajectoire RISE

Investissement clé dès aujourd'hui : **aligner tous les payloads sur CloudEvents 1.0.** En S/4HANA 2022+ (RISE), les Business Events SAP (RAP) remplacent le pattern ABAP custom. Si les payloads sont en CloudEvents 1.0 dès 1909, la migration se limite au remplacement du mécanisme de déclenchement — le format de message ne change pas.

| Connecteur | 1909 | Action avant RISE | RISE (S/4HANA 2022+) |
|------------|------|-------------------|----------------------|
| ABAP HTTP + Solace/Kafka | Acceptable — seule option | Aligner payload CloudEvents 1.0 | Remplacé par Business Events RAP natifs |
| MFT GoAnywhere | Hors périmètre SAP | Aucune | Maintenu — aucune dette |
| IDoc | Toléré — flux existants | Stop nouveaux flux | Supporté — migration HIP Boomi iPass |
| RAP Business Events | Indisponible | — | Natif — cible RISE |
| Enterprise Event Enablement | Non retenu | N/A | Non stratégique |

### Ce qu'on abandonne

- Nouveaux flux IDoc — aucune création
- Enterprise Event Enablement — non retenu
- SAP ne consomme jamais un broker directement en 1909 (pas de framework listener ABAP natif — risque dispatcher)
- Pattern Polling (job ABAP interroge périodiquement) — à éviter sauf absence d'alternative

---

## Annexes techniques

*Chaque annexe présente d'abord le pattern, puis les possibilités techniques selon la version S/4HANA.*

### Annexe A — PUB\_SUB Fire & Forget

*Quasi temps réel · D3-I2-C2-P2*

#### Pattern

SAP publie un événement dès qu'un objet change. Aucune réponse attendue. Le consommateur traite de son côté.

SAP --> détection changement --> construction payload CloudEvents 1.0 --> publication --> broker (Solace / Kafka / Event Mesh) --> consommateur Zone 2

#### Implémentation par version

| Version | Source données | Producteur ABAP | Broker Zone 2 | Note |
|---------|----------------|-----------------|---------------|------|
| **1909** | CDS View Z\_I\_xxx (DCL actif) ou IDoc XML si flux existant | ABAP HTTP Client custom — lecture CDS ou récupération IDoc, construction payload, appel HTTP | Solace · Kafka | Payload CloudEvents 1.0 obligatoire — garantit compatibilité RISE |
| **2022+ / RISE** | CDS View ou RAP Business Object | Business Events RAP — déclenchement natif, plus d'ABAP custom | SAP Event Mesh (BTP) | Mécanisme remplacé — payload CloudEvents inchangé si aligné en 1909 |

#### Payload CloudEvents v1.0 — obligatoire

```json
{
  "specversion": "1.0",
  "type": "com.entreprise.sap.salesorder.changed",
  "source": "SAP NOE",
  "id": "<correlation-id-unique>",
  "time": "2026-03-10T10:00:00Z",
  "datacontenttype": "application/json",
  "checksum": "<sha256-du-data>",
  "data": {
    "salesOrder": "0000012345",
    "soldToParty": "1000001"
  }
}
```

#### Règles de production

- CloudEvents 1.0 obligatoire sur tout nouveau développement
- SHA256 obligatoire dans le champ `checksum` du payload
- `id` CloudEvents = Correlation-ID — propager dans tous les logs Zone 2
- Producteur ABAP = pur sortant : lecture CDS (ou récupération IDoc) + construction payload + appel HTTP. Jamais d'écriture SAP dans le même programme
- Déduplication obligatoire côté consommateur — un même `id` peut arriver deux fois en cas de rejeu broker

> [!TIP]
> Si CDS ou IDoc existe déjà : l'encapsuler dans le producteur ABAP. Ne pas relire les tables directement. C'est la seule façon de rester Clean Core.

---

### Annexe B — PUB\_SUB + OData Callback

*Réponse asynchrone différée · D3-I2-C2-P2*

#### Pattern

SAP publie un événement et expose une API OData. Le consommateur traite puis rappelle SAP via cette API. SAP ne consomme jamais directement le broker.

SAP --> publication CloudEvents 1.0 --> broker --> consommateur Zone 2 --> consommateur traite --> appel OData callback entrant --> SAP met à jour

#### Implémentation par version

| Version | Publication | Callback entrant | Note |
|---------|-------------|------------------|------|
| **1909** | ABAP HTTP Client custom — même logique que Pattern A | OData V2 exposé via CDS Consumption Z\_C\_ + `@OData.publish: true` | SAP expose, ne consomme jamais le broker |
| **2022+ / RISE** | Business Events RAP natifs | OData V4 / RAP Action | Mécanisme publication remplacé — OData callback inchangé |

#### Pourquoi SAP ne doit pas écouter le broker en 1909

- Pas de framework listener ABAP natif — développement custom non supporté
- Gestion des threads non supportée en standard
- Risque de blocage du dispatcher SAP

> [!WARNING]
> Ne jamais faire consommer le broker directement par ABAP en 1909 — risque blocage dispatcher.

#### Règles de production

- OData callback doit être idempotent — la réponse peut arriver plusieurs fois
- Correlation-ID propagé de la publication jusqu'au callback — traçabilité bout en bout
- SHA256 sur le payload de publication — même règle que Pattern A

---

### Annexe C — PUSH\_ACK Batch

*MFT GoAnywhere · D2-I2-C2-P2*

#### Pattern

Export planifié de données SAP vers un système cible, avec confirmation de réception. Volumes massifs, pas de temps réel requis.

SAP (programme ABAP producteur pur) --> extraction via CDS ou IDoc XML --> génération fichier (CSV, XML...) --> dépôt SFTP --> MFT GoAnywhere (pickup) --> Boomi iPass --> système cible

#### Implémentation par version

| Version | Source données | Programme ABAP | MFT | Note |
|---------|----------------|----------------|-----|------|
| **1909** | CDS View Z\_C\_xxx ou IDoc XML existant | Programme ABAP sortie pur — extraction, génération fichier, dépôt SFTP | GoAnywhere | Aucune dette — MFT hors périmètre SAP |
| **2022+ / RISE** | CDS View ou ODP | Inchangé — même programme | GoAnywhere | Supporté sans modification |

#### Règles de production

- Toujours passer par MFT GoAnywhere — pas de dépôt fichier direct vers le système cible
- Checksum MD5/SHA256 dans le nom de fichier ou l'en-tête
- Correlation-ID dans le nom de fichier ET dans l'en-tête
- Fenêtre batch planifiée — pas d'appel ad hoc en production
- Programme ABAP = producteur pur : si CDS ou IDoc existe, l'utiliser comme source — ne pas relire les tables directement

> [!NOTE]
> MFT GoAnywhere est hors périmètre SAP — aucune dette RISE, aucune action nécessaire avant migration.

---

## DICP — Niveaux détaillés par critère

Pour chaque critère et chaque niveau, le tableau indique exactement **ce qu'il faut implémenter en Zone 1 (SAP / ABAP)** et **ce qu'il faut activer en Zone 2 (broker + HIP)**. Légende : ● = obligatoire · ○ = recommandé. Niveaux standard de départ — réévaluer flux par flux selon la sensibilité des données.

> [!NOTE]
> Référence définitions des échelles : [2.2 - Classification des flux applicatifs selon les critères DICP](../1%20-%20Flux%20-%20Fiches%20pratiques/Annexe%202%20-%20Classification_des_flux_applicatifs_selon_les_crit%C3%A8res_DICP.md)

### D — Disponibilité

| Niveau | Description | Zone 1 — SAP / ABAP | Zone 2 — Mécanismes à activer |
|--------|-------------|----------------------|-------------------------------|
| **D1** | **Minimal** — Aucune contrainte. | ○ — | ○ — |
| **D2** | **Standard** — Reprise < 7 jours. Perte J-7 tolérée. | ○ Programme ABAP = producteur pur (sortie uniquement) | ○ Monitoring basique · alerte manuelle · ○ Batch rejouable J+1 |
| **D3** | **Fort** — Rétablissement < 24h. Perte J-1 max. | ● Publication asynchrone — ABAP HTTP ne bloque jamais · ● CloudEvents `id` unique par publication — base du retry · ○ Timestamp `time` précis dans le payload | ● Retry automatique broker (Solace/Kafka/Event Mesh) — structurel D3 · ● Monitoring actif + alerte automatique < 24h · ○ Dead Letter Queue pour événements non consommés |
| **D4** | **Maximal** — Haute disponibilité. Zéro tolérance. | ● Publication asynchrone — aucun appel bloquant | ● HA broker · bascule automatique · ● RPO = 0 · zéro perte d'événement · ● Supervision temps réel + PCA déclaré |

### I — Intégrité

| Niveau | Description | Zone 1 — SAP / ABAP | Zone 2 — Mécanismes à activer |
|--------|-------------|----------------------|-------------------------------|
| **I1** | **Minimal** — Lecture seule ou données sans impact. | ○ Programme ABAP = producteur pur | ○ — |
| **I2** | **Standard** — Contrôles a posteriori. Rejeu possible. | ● Clé métier stable dans le payload (ex : `salesOrder`) · ● `checksum` SHA256 dans le payload CloudEvents · ○ Timestamp source dans le payload | ○ Validation schéma CloudEvents côté consommateur · ○ Idempotence recommandée |
| **I3** | **Fort** — Intégrité critique. Détection + retour arrière. | ● Clé métier stable + immuable dans le payload · ● `checksum` SHA256 obligatoire · ● Rejet si checksum KO — ne jamais traiter un événement corrompu | ● Idempotence obligatoire côté consommateur · ● Validation schéma à la réception · rejet + alerte si KO · ● Déduplication sur CloudEvents `id` — un `id` ne peut être traité qu'une fois |
| **I4** | **Maximal** — Authenticité garantie. Non-répudiation. | ● `checksum` SHA256 + clé métier immuable | ● Signature cryptographique du payload · ● Non-répudiation · contrôle d'origine · ● Stockage immuable côté consommateur |

### C — Confidentialité

| Niveau | Description | Zone 1 — SAP / ABAP | Zone 2 — Mécanismes à activer |
|--------|-------------|----------------------|-------------------------------|
| **C1** | **Minimal** — Données publiques ou sans valeur sensible. | ○ — | ○ — |
| **C2** | **Standard** — Protection de base. | ● Programme ABAP = producteur pur — pas de données sensibles en clair · ● Lecture via CDS avec DCL actif (`@AccessControl.authorizationCheck: #CHECK`) | ● Auth applicative (token dédié par topic) · ○ TLS 1.2+ |
| **C3** | **Fort** — Données sensibles ou internes. | ● CDS avec DCL strict — restriction par SalesOrg / User / Rôle · ● Champs sensibles exclus du payload (pas de `SELECT *`) · ○ `@PersonalData.isPotentiallySensitive: true` sur CDS si données perso | ● TLS 1.3 obligatoire vers broker · ● OAuth2 · Validation du SourceSystem · ● Cloisonnement topics par domaine métier |
| **C4** | **Maximal** — RGPD · financier · stratégique. | ● DCL strict + restriction maximale · ● Champs sensibles masqués ou exclus du payload | ● Chiffrement mutuel (mTLS) vers broker · ● SIEM + alertes temps réel · ● Audit d'accès aux topics |

### P — Preuve (Traçabilité)

| Niveau | Description | Zone 1 — SAP / ABAP | Zone 2 — Mécanismes à activer |
|--------|-------------|----------------------|-------------------------------|
| **P1** | **Aucun** — Aucune exigence de traçabilité. | ○ — | ○ — |
| **P2** | **Standard** — Logs locaux techniques suffisants. | ● `id` CloudEvents unique — identifie chaque événement · ○ `time` dans le payload — horodatage source | ○ Logs applicatifs locaux conservés · ○ Correlation-ID = CloudEvents `id` recommandé |
| **P3** | **Fort** — Logs centralisés · horodatage fiable · rétention 90j. | ● `id` CloudEvents obligatoire · ● `time` dans le payload — horodatage source fiable · ● `source` dans le payload — identifie le système émetteur | ● Correlation-ID = CloudEvents `id` dans tous les logs bout en bout · ● Logs broker centralisés · rétention 90 jours · ● Horodatage NTP synchronisé |
| **P4** | **Maximal** — Non-répudiation · horodatage légal · audit externe. | ● `id` + `time` + `source` obligatoires | ● Horodatage légal certifié · ● Signature des logs · ● Stockage immuable · audit externe possible · ● SIEM avec alertes |

> [!NOTE]
> Référence complète des mécanismes Zone 2 : 2.2 - Classification des flux applicatifs selon DICP · Annexe 4 - Exigences DICP

---

*Références : 2.2 - Classification des flux DICP · 3.3 - Spécification architecture flux · Annexe 4 - Exigences DICP · [CDS comme connecteur d'intégration SAP](./cds-connecteur-d-integration-sap.md) · [IDoc comme connecteur d'intégration SAP](./idoc-connecteur-d-integration-sap.md)*
