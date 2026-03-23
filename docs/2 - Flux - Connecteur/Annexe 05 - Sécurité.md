---
page_id: "5826052226"
title: Annexe 05 - Sécurité
---

[[_TOC_]]

---

# 1. Vue d'ensemble

Cette annexe spécifie les **mesures de sécurité standardisées** pour tous les connecteurs d'applications, incluant la gestion des secrets, l'authentification, l'autorisation et le chiffrement.

Cette spécification est **générique et universelle**, applicable à tous les connecteurs.

!!! info "Périmètre"
    **Scope** : Sécurité standardisée pour tous les connecteurs d'applications.

    **Domaines** : Gestion des secrets (Vault), authentification (OAuth2/PKI), autorisation (RBAC), chiffrement (TLS/AES-256).

---

# 2. Gestion des secrets

## 2.1 Utilisation d'un Vault

!!! warning "Principe"
    Tous les secrets sont stockés dans un Vault (HashiCorp Vault) et jamais en clair dans la configuration ou le code.

**Secrets gérés** :
* **Identifiants applications** : Username/password pour connexions aux applications sources
* **Tokens OAuth2** : Tokens d'accès et refresh tokens
* **Clés API** : Clés pour authentification API REST
* **Certificats** : Certificats client pour authentification mutuelle
* **Clés de chiffrement** : Clés pour chiffrement des données sensibles
* **Identifiants MFT** : Credentials SFTP pour GoAnywhere
* **Identifiants MOM** : Credentials pour Kafka/Solace

## 2.2 Architecture de gestion des secrets

```mermaid
graph TD
    A[Connecteur d'Application] -->|Requête avec identité| B["Vault
    HashiCorp Vault"]
    B -->|Retour du secret| C["Connecteur d'Application
    Utilisation temporaire en mémoire"]
```

**Principe** :
* Les secrets sont récupérés à la demande depuis le Vault
* Les secrets ne sont jamais stockés en dur dans le connecteur
* Les secrets sont chargés en mémoire uniquement pendant leur utilisation
* Rotation automatique des secrets via le Vault

## 2.3 Configuration du Vault

**Exemple de configuration** :
```yaml
vault:
  type: "hashicorp"  # ou "azure", "aws"
  address: "https://vault.example.com:8200"
  auth_method: "kubernetes"  # ou "approle", "oidc"
  mount_path: "secret"
  path_prefix: "{connector-name}"  # Ex: "sap-connector", "reflex-connector", "nosica-connector", "mercalys-connector"
```

**Récupération d'un secret** :
```python
# Exemple Python
secret = vault_client.get_secret("{connector-name}/application-credentials")
username = secret["username"]
password = secret["password"]
```

---

# 3. Infrastructure à clés publiques (PKI)

## 3.1 Certificats pour authentification mutuelle

**Utilisation** :
* **Authentification API REST** : Certificats client pour authentification mutuelle TLS
* **Connexions applications** : Certificats pour authentification (OData, REST, SOAP, etc.)
* **Connexions MFT** : Certificats pour connexions SFTP
* **Connexions MOM** : Certificats pour authentification Kafka/Solace

## 3.2 Gestion des certificats

**Stockage** :
* **Certificats** : Stockés dans le Vault (format PEM)
* **Clés privées** : Stockées dans le Vault, jamais en clair
* **Autorités de certification (CA)** : Certificats racine et intermédiaires stockés dans le Vault

**Rotation** :
* **Rotation automatique** : Gérée par le Vault ou un système de gestion de certificats
* **Détection d'expiration** : Monitoring de la date d'expiration
* **Renouvellement** : Renouvellement automatique avant expiration

## 3.3 Validation des certificats

**Règles de validation** :
* **Chaîne de certificats** : Validation complète de la chaîne jusqu'à la CA racine
* **Révocation** : Vérification CRL (Certificate Revocation List) ou OCSP
* **Expiration** : Rejet des certificats expirés
* **Nom du sujet** : Validation du nom du sujet (CN, SAN) pour correspondre au serveur

---

# 4. Authentification et autorisation

## 4.1 Authentification API REST

**Méthodes supportées** :
* **OAuth2** : Flow client credentials ou authorization code
* **API Key** : Clé API dans l'en-tête HTTP (`X-API-Key`)
* **Certificat client** : Authentification mutuelle TLS
* **JWT** : Token JWT dans l'en-tête `Authorization: Bearer <token>`

**Configuration** :
```yaml
api:
  auth:
    methods: ["oauth2", "api_key", "certificate", "jwt"]
    oauth2:
      issuer: "https://auth.example.com"
      client_id: "{connector-name}"
      client_secret: "vault://{connector-name}/oauth2-secret"
    api_key:
      header: "X-API-Key"
      validation: "vault://{connector-name}/api-keys"
```

## 4.2 Autorisation

**Rôles et permissions** :
* **Admin** : Accès complet (configuration, déclenchement, reprise)
* **Operator** : Déclenchement manuel, consultation, reprise
* **Viewer** : Consultation uniquement (read-only)

**Gestion des rôles** :
* **Intégration IAM** : Intégration avec le système IAM de l'entreprise (GAIA)
* **RBAC** : Role-Based Access Control
* **Audit** : Traçabilité de toutes les actions avec utilisateur et timestamp

---

# 5. Chiffrement

## 5.1 Chiffrement en transit

**Protocoles** :
* **HTTPS/TLS** : Toutes les communications API REST en HTTPS (TLS 1.2 minimum, TLS 1.3 recommandé)
* **SFTP** : Connexions MFT via SFTP avec chiffrement
* **Kafka/Solace** : Chiffrement des messages en transit (TLS)

**Configuration TLS** :
```yaml
tls:
  min_version: "1.2"
  preferred_version: "1.3"
  cipher_suites: ["TLS_AES_256_GCM_SHA384", "TLS_AES_128_GCM_SHA256"]
  certificate_validation: true
  certificate_revocation_check: true
```

## 5.2 Chiffrement au repos

**Données chiffrées** :
* **Watermarks** : Chiffrement des watermarks sensibles (optionnel)
* **Logs sensibles** : Chiffrement des logs contenant des données sensibles
* **Fichiers temporaires** : Chiffrement des fichiers temporaires contenant des données sensibles

**Algorithmes** :
* **AES-256-GCM** : Chiffrement symétrique pour données au repos
* **Clés de chiffrement** : Stockées dans le Vault, rotation régulière

---

# 6. Audit et conformité

## 6.1 Logging des actions sensibles

**Actions auditées** :
* **Authentification** : Succès/échec des tentatives d'authentification
* **Autorisation** : Accès refusés (403)
* **Configuration** : Modifications de configuration
* **Déclenchement** : Déclenchements manuels de flux
* **Reprise** : Reprises manuelles de jobs
* **Accès aux secrets** : Accès au Vault (lecture de secrets)

**Format des logs d'audit** :
```json
{
  "timestamp": "2025-09-25T12:00:00Z",
  "event": "AUTHENTICATION_SUCCESS",
  "user": "user@example.com",
  "ip": "192.168.1.100",
  "resource": "/api/v1/file-export",
  "result": "SUCCESS"
}
```

## 6.2 Rétention des logs

* **Logs d'audit** : Rétention 1 an minimum
* **Logs applicatifs** : Rétention 90 jours
* **Logs d'erreur** : Rétention 1 an

---

# 7. Sécurité des données

## 7.1 Données sensibles

**Données considérées comme sensibles** :
* **Identifiants personnels (PII)** : Si présents dans les données exportées
* **Données financières** : Montants, comptes, etc.
* **Secrets** : Tous les secrets et credentials

**Gestion** :
* **Masquage dans les logs** : Les données sensibles sont masquées dans les logs
* **Chiffrement optionnel** : Possibilité de chiffrer les fichiers exportés si nécessaire
* **Conformité RGPD** : Respect des règles de protection des données

## 7.2 Isolation des données

**Séparation** :
* **Environnements** : Séparation stricte entre DEV, TEST, PROD
* **Flux** : Isolation des données entre flux différents
* **Segments** : Isolation des données entre segments

---

# 8. Configuration de sécurité

## 8.1 Exemple de configuration

<details markdown="1">
<summary>Configuration de sécurité complète (YAML)</summary>

```yaml
security:
  vault:
    type: "hashicorp"
    address: "https://vault.example.com:8200"
    auth_method: "kubernetes"
    mount_path: "secret"
    path_prefix: "{connector-name}"

  tls:
    min_version: "1.2"
    preferred_version: "1.3"
    certificate_validation: true

  api:
    auth_methods: ["oauth2", "api_key"]
    oauth2:
      issuer: "https://auth.example.com"
      client_id: "{connector-name}"
      client_secret: "vault://{connector-name}/oauth2-secret"

  encryption:
    at_rest:
      enabled: false  # Optionnel
      algorithm: "AES-256-GCM"
      key: "vault://{connector-name}/encryption-key"

  audit:
    enabled: true
    retention_days: 365
    log_sensitive_actions: true
```

</details>

---

# 9. Bonnes pratiques

## 9.1 Recommandations

!!! tip "Bonnes pratiques"
    * **Rotation régulière** : Rotation des secrets et certificats tous les 90 jours
    * **Principe du moindre privilège** : Accès minimal nécessaire
    * **Séparation des environnements** : Secrets différents par environnement
    * **Monitoring** : Surveillance des accès au Vault et des échecs d'authentification
    * **Tests de sécurité** : Tests réguliers de sécurité (penetration testing)

---

# 10. Références

* **Vue d'ensemble** : `1 - Vue d'ensemble des modes d'échange.md`
* **Mode fichier - Export** : `2.1 - Mode fichier - Application vers fichier.md`
* **Mode fichier - Import** : `2.2 - Mode fichier - fichier vers Application.md`
* **Mode MOM - Production** : `3.1 - Mode MOM - Application vers MOM.md`
* **Mode MOM - Consommation** : `3.2 - Mode MOM - MOM vers Application.md`
* **Monitoring Dynatrace** : `Annexe 06 - Monitoring Dynatrace.md`

