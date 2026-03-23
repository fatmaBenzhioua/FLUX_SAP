---
page_id: "5826281762"
title: Annexe 08 - Correspondance DICP → Mesures techniques
---

[[_TOC_]]

---

# 1. Vue d'ensemble

Cette annexe établit la correspondance entre les niveaux DICP (Disponibilité, Intégrité, Confidentialité, Preuve) et les mesures techniques à mettre en œuvre pour l'ensemble d'un flux interapplicatif.

**Référence** : Pour les définitions détaillées des niveaux DICP, voir `../1 - Flux - Fiches pratiques/003 - 5081104570 - 2_2_Classification_des_flux_applicatifs_selon_les_critères_DICP.md`.

!!! warning "Principe"
    Lorsqu'un flux a plusieurs critères DICP à niveaux différents, **appliquer les mesures les plus strictes** pour chaque catégorie sur **tous les composants** du flux.

**Référence aux mesures techniques** : Pour la description détaillée de chaque mesure technique, voir `Annexe 07 - Mesures techniques.md`.

!!! info "Périmètre"
    **Scope** : Correspondance entre niveaux DICP (1 à 4) et mesures techniques à appliquer.

    **Principe** : Appliquer les mesures les plus strictes pour chaque catégorie sur tous les composants du flux.

---

# 2. Tableaux de correspondance par niveau DICP

## 2.1 Disponibilité

| Niveau           | Mesures techniques                               | Composants concernés                       | Configuration                           |
| ---------------- | ------------------------------------------------ | ------------------------------------------ | --------------------------------------- |
| **1 - Minimal**  | • Retry basique (3 tentatives max)               | Connecteurs, MOM, Boomi                    | `retry.max_attempts: 3`                 |
|                  | • Pas de HA requise                              |                                            | `retry.initial_delay: 60s`              |
|                  | • Archivage optionnel                            |                                            | `history.retention.days: 0` (optionnel) |
|                  | • Monitoring basique                             |                                            |                                         |
| **2 - Standard** | • Retry avec backoff (5 tentatives)              | Connecteurs, MOM, Boomi, DataStage PX      | `retry.max_attempts: 5`                 |
|                  | • Archivage 7 jours                              |                                            | `retry.initial_delay: 60s`              |
|                  | • Monitoring standard                            |                                            | `history.retention.days: 7`             |
|                  | • Alertes basiques                               |                                            | `supervision.alertes: basic`            |
| **3 - Fort**     | • Retry avec backoff exponentiel                 | Connecteurs, MOM, Boomi, DataStage PX, MFT | `retry.max_attempts: 5`                 |
|                  | • HA recommandée                                 |                                            | `retry.initial_delay: 30s`              |
|                  | • Archivage 30 jours                             |                                            | `history.retention.days: 30`            |
|                  | • Monitoring renforcé                            |                                            | `supervision.alertes: enabled`          |
|                  | • Alertes configurées                            |                                            | `watermark.enabled: true`               |
|                  | • Watermark pour reprise                         |                                            |                                         |
| **4 - Maximal**  | • Retry avec backoff exponentiel (10 tentatives) | Tous les composants                        | `retry.max_attempts: 10`                |
|                  | • HA obligatoire                                 |                                            | `retry.initial_delay: 15s`              |
|                  | • Archivage 90 jours                             |                                            | `history.retention.days: 90`            |
|                  | • Monitoring critique                            |                                            | `supervision.alertes: critical`         |
|                  | • Alertes immédiates                             |                                            | `ha.enabled: true`                      |
|                  | • Redondance                                     |                                            | `watermark.enabled: true`               |
|                  | • Watermark obligatoire                          |                                            |                                         |

## 2.2 Intégrité

| Niveau           | Mesures techniques                  | Composants concernés                  | Configuration                      |
| ---------------- | ----------------------------------- | ------------------------------------- | ---------------------------------- |
| **1 - Minimal**  | • Validation basique                | Connecteurs                           | `signature.enabled: false`         |
|                  | • Pas de signature requise          |                                       | `validation.basic: true`           |
|                  | • Checksums optionnels              |                                       | `validation.checksums: optional`   |
| **2 - Standard** | • Validation des données            | Connecteurs, MFT, Boomi               | `signature.enabled: false`         |
|                  | • Checksums MD5/SHA256 obligatoires |                                       | `validation.checksums: md5,sha256` |
|                  | • Validation du manifest            |                                       | `validation.manifest: basic`       |
|                  | • Détection de modification basique |                                       |                                    |
| **3 - Fort**     | • Validation renforcée              | Connecteurs, MFT, Boomi, DataStage PX | `signature.enabled: optional`      |
|                  | • Checksums SHA256 obligatoires     |                                       | `validation.checksums: sha256`     |
|                  | • Signature optionnelle             |                                       | `validation.manifest: strict`      |
|                  | • Détection de modification         |                                       | `validation.schema: enabled`       |
|                  | • Manifest checksum obligatoire     |                                       | `manifest.checksum: required`      |
|                  | • Validation de schéma              |                                       |                                    |
| **4 - Maximal**  | • Validation stricte                | Tous les composants                   | `signature.enabled: true`          |
|                  | • Signature numérique obligatoire   |                                       | `signature.non_repudiation: true`  |
|                  | • Non-répudiation                   |                                       | `validation.strict: true`          |
|                  | • Horodatage certifié               |                                       | `validation.schema: strict`        |
|                  | • Manifest signé obligatoire        |                                       | `timestamp.certified: true`        |
|                  | • Validation de schéma stricte      |                                       | `manifest.signature: required`     |

## 2.3 Confidentialité

| Niveau           | Mesures techniques                               | Composants concernés                               | Configuration                       |
| ---------------- | ------------------------------------------------ | -------------------------------------------------- | ----------------------------------- |
| **1 - Minimal**  | • Pas de chiffrement requis                      | Connecteurs                                        | `encryption.enabled: false`         |
|                  | • Données publiques                              |                                                    | `authentication.required: false`    |
|                  | • Authentification optionnelle                   |                                                    |                                     |
| **2 - Standard** | • TLS/SSL en transit obligatoire                 | Connecteurs, MOM, API Gateway                      | `encryption.in_transit: tls`        |
|                  | • Authentification simple (API Key)              |                                                    | `authentication.method: api_key`    |
|                  | • Validation Source-System                       |                                                    | `validation.source_system: true`    |
| **3 - Fort**     | • TLS/SSL renforcé (TLS 1.3)                     | Connecteurs, MOM, API Gateway, Boomi, DataStage PX | `encryption.in_transit: tls_1.3`    |
|                  | • Chiffrement au repos optionnel                 |                                                    | `encryption.at_rest: optional`      |
|                  | • Authentification forte (OAuth2, PKI)           |                                                    | `authentication.method: oauth2,pki` |
|                  | • Validation Source-System stricte               |                                                    | `validation.source_system: strict`  |
| **4 - Maximal**  | • TLS/SSL renforcé obligatoire (TLS 1.3)         | Tous les composants                                | `encryption.in_transit: tls_1.3`    |
|                  | • Chiffrement au repos obligatoire (AES-256-GCM) |                                                    | `encryption.at_rest: aes_256_gcm`   |
|                  | • Authentification mutuelle (PKI)                |                                                    | `authentication.method: pki_mutual` |
|                  | • Cloisonnement réseau                           |                                                    | `network.isolation: true`           |
|                  | • Chiffrement du manifest                        |                                                    | `manifest.encryption: enabled`      |

## 2.4 Preuve

| Niveau           | Mesures techniques                  | Composants concernés    | Configuration                                                  |
| ---------------- | ----------------------------------- | ----------------------- | -------------------------------------------------------------- |
| **1 - Aucun**    | • Logs techniques locaux optionnels | Connecteurs             | `supervision.logs.enabled: optional`                           |
|                  | • Pas de traçabilité requise        |                         | `supervision.logs.retention.days: 7`                           |
|                  | • Pas de Correlation-ID requis      |                         | `correlation.id: optional`                                     |
| **2 - Standard** | • Logs structurés locaux            | Connecteurs, MOM, Boomi | `supervision.logs.enabled: true`                               |
|                  | • Correlation-ID obligatoire        |                         | `supervision.logs.structured: true`                            |
|                  | • Rétention 30 jours                |                         | `supervision.logs.retention.days: 30`                          |
|                  | • Monitoring standard               |                         | `correlation.id: required`, `supervision.monitoring: standard` |
| **3 - Fort**     | • Logs centralisés                  | Tous les composants     | `supervision.logs.centralized: true`                           |
|                  | • Correlation-ID obligatoire        |                         | `supervision.logs.retention.days: 90`                          |
|                  | • Traces distribuées                |                         | `supervision.traces: enabled`                                  |
|                  | • Rétention 90 jours                |                         | `timestamp.reliable: true`                                     |
|                  | • Horodatage fiable                 |                         | `supervision.monitoring: enhanced`                             |
|                  | • Monitoring renforcé               |                         |                                                                |
| **4 - Maximal**  | • Logs centralisés sécurisés        | Tous les composants     | `supervision.logs.centralized: true`                           |
|                  | • Traces distribuées complètes      |                         | `supervision.logs.secure: true`                                |
|                  | • Horodatage légal                  |                         | `supervision.logs.signed: true`                                |
|                  | • Signature des logs                |                         | `supervision.logs.retention.days: 365`                         |
|                  | • Audit externe possible            |                         | `timestamp.legal: true`                                        |
|                  | • Rétention 1 an minimum            |                         | `audit.external: enabled`                                      |
|                  | • Non-répudiation                   |                         | `non_repudiation: true`                                        |

---

# 3. Règles de combinaison des niveaux DICP

Lorsqu'un flux a plusieurs critères DICP à niveaux différents, **appliquer les mesures les plus strictes** pour chaque catégorie sur **tous les composants** du flux.

## 3.1 Exemple 1 : Flux D=2, I=4, C=2, P=3

**Mesures à appliquer sur tous les composants** :
* **Disponibilité (2)** : Retry backoff, archivage 7 jours, monitoring standard
* **Intégrité (4)** : Signature numérique obligatoire, validation stricte, checksums SHA256, validation de schéma stricte
* **Confidentialité (2)** : TLS/SSL, authentification API Key
* **Preuve (3)** : Logs centralisés, traces, rétention 90 jours

**Pattern recommandé** : SEND_REPLY (en raison du niveau d'intégrité 4)

**Configuration** :

<details markdown="1">
<summary>Configuration pour flux D=2, I=4, C=2, P=3</summary>

```yaml
retry:
  max_attempts: 5
  initial_delay: 60s
history:
  retention.days: 7
signature:
  enabled: true
  non_repudiation: true
validation:
  strict: true
  checksums: sha256
  schema: strict
encryption:
  in_transit: tls
authentication:
  method: api_key
supervision:
  logs:
    centralized: true
    retention.days: 90
  traces: enabled
timestamp:
  certified: true
manifest:
  signature: required
```

</details>

## 3.2 Exemple 2 : Flux D=4, I=4, C=4, P=4

**Mesures à appliquer** :
* Toutes les mesures maximales pour tous les critères
* HA obligatoire, signature obligatoire, chiffrement complet, logs signés

**Pattern obligatoire** : SEND_REPLY

**Configuration** :

<details markdown="1">
<summary>Configuration pour flux D=4, I=4, C=4, P=4</summary>

```yaml
retry:
  max_attempts: 10
  initial_delay: 15s
ha:
  enabled: true
history:
  retention.days: 90
signature:
  enabled: true
  non_repudiation: true
validation:
  strict: true
  checksums: sha256
  schema: strict
encryption:
  in_transit: tls_1.3
  at_rest: aes_256_gcm
authentication:
  method: pki_mutual
network:
  isolation: true
supervision:
  logs:
    centralized: true
    secure: true
    signed: true
    retention.days: 365
  traces: enabled
timestamp:
  legal: true
audit:
  external: enabled
non_repudiation: true
```

</details>

---

# 4. Patterns d'échange recommandés par niveau DICP

| Niveau DICP moyen | Pattern recommandé | Justification                                    |
| ----------------- | ------------------ | ------------------------------------------------ |
| **1-2**           | PUB_SUB            | Pas d'exigence de réponse ou d'acquittement      |
| **2-3**           | PUSH_ACK           | Besoin d'acquittement pour traçabilité           |
| **3-4**           | SEND_REPLY         | Besoin de réponse métier et traçabilité complète |

!!! info "Note"
    Le niveau de Preuve peut justifier l'utilisation de SEND_REPLY même si les autres critères sont à niveau 2.

---

# 5. Références

## 5.1 Documents principaux

* **Classification DICP** : `../1 - Flux - Fiches pratiques/003 - 5081104570 - 2_2_Classification_des_flux_applicatifs_selon_les_critères_DICP.md`
* **Mesures techniques** : `Annexe 07 - Mesures techniques.md`

## 5.2 Annexes techniques

* **Gestion des erreurs et reprise** : `Annexe 04 - Gestion des erreurs et reprise.md`
* **Sécurité** : `Annexe 05 - Sécurité.md`
* **Monitoring Dynatrace** : `Annexe 06 - Monitoring Dynatrace.md`

