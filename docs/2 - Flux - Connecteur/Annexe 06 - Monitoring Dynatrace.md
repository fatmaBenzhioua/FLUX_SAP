---
page_id: "5824413810"
title: Annexe 06 - Monitoring Dynatrace
---

[[_TOC_]]

---

# 1. Vue d'ensemble

Cette annexe spécifie l'**intégration standardisée avec Dynatrace** pour le monitoring détaillé des performances, de la disponibilité et de la santé de tous les connecteurs d'applications.

Cette spécification est **générique et universelle**, applicable à tous les connecteurs.

!!! info "Périmètre"
    **Scope** : Monitoring standardisé via Dynatrace pour tous les connecteurs.

    **Composants** : Métriques applicatives, traces distribuées, alertes, dashboards, logs structurés.

---

# 2. Architecture de monitoring

## 2.1 Stack technique

**Frontend** :
* **Framework** : React avec TypeScript
* **Monitoring** : Dynatrace Real User Monitoring (RUM) pour le frontend

**Backend** :
* **POC** : Python (FastAPI ou Flask)
* **Production** : Python ou Java (Spring Boot)
* **Monitoring** : Dynatrace OneAgent pour le backend

## 2.2 Intégration Dynatrace

```mermaid
graph TD
    A["Frontend
    React/TypeScript"] -->|Dynatrace RUM| B[Dynatrace Platform]
    C["Backend
    Python/Java"] -->|Dynatrace OneAgent| B
```

---

# 3. Métriques standardisées

## 3.1 Métriques applicatives

### 3.1.1 Métriques par flux

| Métrique | Description | Unité |
|----------|-------------|-------|
| `flux.execution.count` | Nombre d'exécutions de flux | count |
| `flux.execution.duration` | Durée d'exécution d'un flux | ms |
| `flux.execution.success_rate` | Taux de succès des exécutions | % |
| `flux.segments.processed` | Nombre de segments traités | count |
| `flux.segments.failed` | Nombre de segments en échec | count |
| `flux.rows.exported` | Nombre de lignes exportées | count |
| `flux.files.generated` | Nombre de fichiers générés | count |

### 3.1.2 Métriques par segment

| Métrique | Description | Unité |
|----------|-------------|-------|
| `segment.extraction.duration` | Durée d'extraction depuis l'application source | ms |
| `segment.extraction.rows` | Nombre de lignes extraites | count |
| `segment.csv.generation.duration` | Durée de génération CSV | ms |
| `segment.compression.duration` | Durée de compression | ms |
| `segment.transfer.duration` | Durée de transfert MFT | ms |
| `segment.retry.count` | Nombre de tentatives de retry | count |

### 3.1.3 Métriques d'extraction (générique)

| Métrique | Description | Unité |
|----------|-------------|-------|
| `extraction.request.count` | Nombre de requêtes vers l'application source | count |
| `extraction.request.duration` | Durée des requêtes | ms |
| `extraction.request.error_rate` | Taux d'erreur des requêtes | % |
| `extraction.pagination.count` | Nombre de pages paginées | count |
| `extraction.response.size` | Taille des réponses | bytes |

### 3.1.4 Métriques de watermark

| Métrique | Description | Unité |
|----------|-------------|-------|
| `watermark.age` | Âge du watermark (délai depuis dernière extraction) | seconds |
| `watermark.update.count` | Nombre de mises à jour de watermark | count |
| `watermark.reset.count` | Nombre de réinitialisations de watermark | count |

### 3.1.5 Métriques de fichiers

| Métrique | Description | Unité |
|----------|-------------|-------|
| `file.size` | Taille des fichiers générés | bytes |
| `file.compression.ratio` | Ratio de compression | ratio |
| `file.transfer.duration` | Durée de transfert MFT | ms |
| `file.transfer.error_rate` | Taux d'erreur de transfert | % |

## 3.2 Métriques système

| Métrique | Description | Unité |
|----------|-------------|-------|
| `system.cpu.usage` | Utilisation CPU | % |
| `system.memory.usage` | Utilisation mémoire | % |
| `system.disk.usage` | Utilisation disque | % |
| `system.disk.io` | I/O disque | bytes/s |
| `system.network.io` | I/O réseau | bytes/s |

## 3.3 Métriques de latence

| Métrique | Description | Unité |
|----------|-------------|-------|
| `latency.end_to_end` | Latence end-to-end (Application → MFT/Cible) | ms |
| `latency.extraction` | Latence d'extraction depuis l'application source | ms |
| `latency.csv_generation` | Latence de génération CSV | ms |
| `latency.mft_transfer` | Latence de transfert MFT | ms |

---

# 4. Intégration Dynatrace OneAgent

## 4.1 Installation et configuration

**Python (POC/Production)** :

<details markdown="1">
<summary>Installation et configuration Python (OpenTelemetry)</summary>

```python
# Installation
pip install dynatrace-opentelemetry

# Configuration
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

# Configuration Dynatrace
trace.set_tracer_provider(TracerProvider())
tracer = trace.get_tracer(__name__)

# Export vers Dynatrace
otlp_exporter = OTLPSpanExporter(
    endpoint="https://<environment-id>.live.dynatrace.com/api/v2/otlp",
    headers={"Authorization": "Api-Token <token>"}
)
trace.get_tracer_provider().add_span_processor(BatchSpanProcessor(otlp_exporter))
```

</details>

**Java (Production)** :
```xml
<!-- Maven dependency -->
<dependency>
    <groupId>com.dynatrace.oneagent</groupId>
    <artifactId>oneagent-sdk</artifactId>
    <version>1.9.0</version>
</dependency>
```

## 4.2 Instrumentation manuelle

**Exemple Python** :
```python
from opentelemetry import trace

tracer = trace.get_tracer(__name__)

def extract_segment_data(segment_id, source_app):
    with tracer.start_as_current_span("extract_segment_data") as span:
        span.set_attribute("segment.id", segment_id)
        span.set_attribute("flux.id", "SALES_ORDER")
        span.set_attribute("source.application", source_app)
        
        # Extraction depuis l'application source
        with tracer.start_as_current_span("extraction_request") as extraction_span:
            # ... code d'extraction ...
            extraction_span.set_attribute("extraction.rows", row_count)
        
        return data
```

---

# 5. Métriques custom Dynatrace

## 5.1 Envoi de métriques custom

**Python** :
```python
from opentelemetry import metrics

meter = metrics.get_meter(__name__)

# Création d'une métrique custom
flux_execution_counter = meter.create_counter(
    "flux.execution.count",
    description="Nombre d'exécutions de flux"
)

# Utilisation
flux_execution_counter.add(1, {
    "flux.id": "SALES_ORDER",
    "source.application": "SAP",
    "status": "SUCCESS"
})
```

**Java** :
```java
import com.dynatrace.oneagent.sdk.api.*;

OneAgentSDK oneAgentSDK = OneAgentSDKFactory.createInstance();

// Création d'une métrique custom
Metric metric = oneAgentSDK.metrics().createMetric(
    "flux.execution.count",
    "Nombre d'exécutions de flux"
);

// Utilisation
metric.increment(1);
```

## 5.2 Métriques business

**Exemples de métriques business** :
* `business.orders.exported` : Nombre de commandes exportées
* `business.revenue.exported` : Montant total exporté
* `business.customers.exported` : Nombre de clients exportés

---

# 6. Dashboards Dynatrace

## 6.1 Dashboard principal

**Sections** :
1. **Vue d'ensemble** : État général des flux, taux de succès, volume
2. **Performance** : Latences, durées d'exécution, throughput
3. **Erreurs** : Taux d'erreur, types d'erreurs, segments en échec
4. **Ressources** : CPU, mémoire, disque, réseau
5. **Watermarks** : Âge des watermarks, mises à jour

## 6.2 Dashboard par connecteur

**Métriques spécifiques** :
* Exécutions par connecteur
* Segments traités/en échec
* Lignes exportées
* Fichiers générés
* Latence end-to-end

---

# 7. Alertes Dynatrace

## 7.1 Règles d'alerte

### 7.1.1 Alertes critiques

| Condition | Seuil | Action |
|-----------|-------|--------|
| Taux d'erreur > 10% | 10% | Email + Ticket incident |
| Latence end-to-end > 5 min | 5 min | Email + Ticket incident |
| Watermark age > 24h | 24h | Email |
| Espace disque < 10% | 10% | Email + Ticket incident |

### 7.1.2 Alertes warning

| Condition | Seuil | Action |
|-----------|-------|--------|
| Taux d'erreur > 5% | 5% | Email |
| Latence end-to-end > 2 min | 2 min | Email |
| Watermark age > 12h | 12h | Email |
| CPU usage > 80% | 80% | Email |

## 7.2 Configuration des alertes

**Exemple de configuration Dynatrace** :
```yaml
alerts:
  - name: "High Error Rate"
    condition: "flux.execution.error_rate > 10"
    severity: "CRITICAL"
    actions:
      - type: "email"
        recipients: ["team@connectors.com"]
      - type: "slack"
        channel: "#alerts"
      - type: "pagerduty"
        service: "{connector-name}"
```

---

# 8. Traces distribuées

## 8.1 Traçage des requêtes

**Flux de traçage** :
```
Frontend (React) → API REST → Backend → Application Source → Backend → CSV Generation → MFT Transfer
```

**Corrélation** :
* **Trace ID** : Identifiant unique de la trace
* **Span ID** : Identifiant de chaque opération
* **Parent Span ID** : Lien parent-enfant entre opérations

## 8.2 Exemple de trace

```
Trace: abc123
├─ Span: frontend-request (100ms)
│  └─ Span: api-call (50ms)
│     └─ Span: backend-processing (2000ms)
│        ├─ Span: extraction-request (1500ms)
│        ├─ Span: csv-generation (400ms)
│        └─ Span: mft-transfer (100ms)
```

---

# 9. Logs structurés

## 9.1 Format des logs

**Format JSON** :
```json
{
  "timestamp": "2025-09-25T12:00:00Z",
  "level": "INFO",
  "service": "{connector-name}",
  "trace_id": "abc123",
  "span_id": "def456",
  "flux_id": "SALES_ORDER",
  "segment_id": "1001",
  "source_application": "SAP",
  "message": "Segment extraction completed",
  "metrics": {
    "rows": 500000,
    "duration_ms": 1500
  }
}
```

## 9.2 Intégration avec Dynatrace

**Envoi des logs** :
* **Logs applicatifs** : Envoyés vers Dynatrace Logs
* **Corrélation** : Logs corrélés avec les traces via trace_id
* **Recherche** : Recherche de logs par flux, segment, erreur, application source, etc.

---

# 10. Configuration

## 10.1 Configuration Dynatrace

<details markdown="1">
<summary>Configuration Dynatrace complète (YAML)</summary>

```yaml
monitoring:
  dynatrace:
    enabled: true
    environment_id: "<environment-id>"
    api_token: "vault://{connector-name}/dynatrace-api-token"
    endpoint: "https://<environment-id>.live.dynatrace.com"

  metrics:
    interval: 60  # secondes
    custom_metrics_enabled: true

  traces:
    enabled: true
    sampling_rate: 1.0  # 100% pour POC, ajustable en production

  logs:
    enabled: true
    level: "INFO"
    format: "json"
```

</details>

---

# 11. Métriques spécifiques par mode d'échange

## 11.1 Mode Fichier

**Phase d'extraction** :
* `extraction.request.count`
* `extraction.request.duration`
* `extraction.rows.count`
* `extraction.pagination.count`

**Phase de génération** :
* `generation.csv.duration`
* `generation.csv.rows.count`
* `generation.compression.duration`
* `generation.compression.ratio`

**Phase de transfert** :
* `transfer.mft.duration`
* `transfer.mft.size`
* `transfer.mft.error_rate`

## 11.2 Mode Message

**Production** :
* `message.production.count`
* `message.production.duration`
* `message.production.error_rate`

**Consommation** :
* `message.consumption.count`
* `message.consumption.duration`
* `message.consumption.error_rate`

## 11.3 Mode API

**Appels sortants** :
* `api.request.count`
* `api.request.duration`
* `api.request.error_rate`

**Appels entrants** :
* `api.response.count`
* `api.response.duration`
* `api.response.error_rate`

## 11.4 Métriques de santé

* `health.overall.status` : 0 (healthy), 1 (degraded), 2 (unhealthy)
* `health.segments.pending` : Nombre de segments en attente
* `health.segments.failed` : Nombre de segments en échec
* `health.watermark.stale` : Nombre de watermarks obsolètes

---

# 12. Références

* **Vue d'ensemble** : `1 - Vue d'ensemble des modes d'échange.md`
* **Mode fichier - Export** : `2.1 - Mode fichier - Application vers fichier.md`
* **Mode fichier - Import** : `2.2 - Mode fichier - fichier vers Application.md`
* **Mode MOM - Production** : `3.1 - Mode MOM - Application vers MOM.md`
* **Mode MOM - Consommation** : `3.2 - Mode MOM - MOM vers Application.md`
* **Gestion des erreurs et reprise** : `Annexe 04 - Gestion des erreurs et reprise.md`
* **Mesures techniques** : `Annexe 07 - Mesures techniques.md`

