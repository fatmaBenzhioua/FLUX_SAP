---
page_id: "5824676013"
title: Annexe 01 - Format messages MOM
---

[[_TOC_]]

---

# 1. Vue d'ensemble

Cette annexe spécifie le **format standardisé des messages MOM** (Message-Oriented Middleware) utilisés pour l'échange de données entre les connecteurs d'applications et la couche d'échange de données via les solutions MOM (Kafka, Solace, etc.).

Le format est conçu pour être **générique** et **interopérable** entre différentes solutions MOM et différentes applications.

!!! info "Périmètre"
    **Scope** : Format standardisé des messages pour Kafka et Solace.

    **Structure** : Headers (métadonnées) + Routing (topic/queue) + Payload (OPAQUE).

---

# 2. Structure générale d'un message MOM

Un message MOM standardisé est composé de trois parties principales :

1. **Headers** : Métadonnées et informations de traçabilité
2. **Routing** : Informations de routage (topic, queue, partition, etc.)
3. **Payload** : Contenu du message (OPAQUE)

## 2.1 Structure JSON

<details markdown="1">
<summary>Structure JSON complète d'un message MOM</summary>

```json
{
  "headers": {
    "Content-Type": "application/json",
    "Source-System": "APPLICATION-SOURCE",
    "Target-System": "APPLICATION-TARGET",
    "Message-Type": "MESSAGE_TYPE",
    "Schema-Version": "v1.0",
    "Timestamp": "2025-01-25T12:00:00Z",
    "Correlation-ID": "CORR-12345-67890",
    "Message-ID": "MSG-98765-43210",
    "Parent-Message-ID": "MSG-PARENT-12345",
    "Reply-To": "topic/reply",
    "X-Segment-Id": "1001",
    "X-Flux-Id": "SALES_ORDER"
  },
  "routing": {
    "topic": "sales.orders.created",
    "queue": "orders/created",
    "partition": 3,
    "routingKey": "SALES_ORDER.1001"
  },
  "payload": {
    "orderId": "12345",
    "customerId": "CUST001",
    "amount": 1500.00
  }
}
```

</details>

!!! info "Note"
    La structure exacte peut varier selon la solution MOM utilisée (Kafka, Solace, etc.), mais les concepts et les champs standardisés restent identiques.

---

# 3. Headers (En-têtes)

Les en-têtes contiennent les métadonnées et informations de traçabilité du message.

## 3.1 En-têtes obligatoires

### 3.1.1 Content-Type

**Description** : Type MIME du payload

**Format** : Chaîne de caractères (MIME type)

**Exemples** :
* `application/json`
* `application/xml`
* `text/plain`
* `application/octet-stream` (pour binaire base64)

**Obligatoire** : Oui

### 3.1.2 Source-System

**Description** : Identifiant de l'application source

**Format** : Chaîne de caractères (identifiant unique)

**Exemples** :
* `SAP-Noe` (Application : SAP Noé, Solution : SAP S/4HANA version 1909)
* `Reflex` (Application : Reflex, Solution : WMS Reflex)
* `Nosica` (Application : Nosica, Solution : PeopleSoft)
* `Mercalys` (Application : Mercalys)

**Obligatoire** : Oui

**Convention de nommage** : `{APPLICATION}-{VERSION}` ou `{APPLICATION}`

### 3.1.3 Message-Type

**Description** : Type de message (identifiant métier)

**Format** : Chaîne de caractères (identifiant unique)

**Exemples** :
* `SALES_ORDER`
* `PAYMENT_RECEIVED`
* `PRODUCT_UPDATE`
* `CUSTOMER_CREATED`

**Obligatoire** : Oui

**Convention de nommage** : `{ENTITY}_{ACTION}` (ex. `SALES_ORDER`, `PAYMENT_RECEIVED`)

### 3.1.4 Timestamp

**Description** : Horodatage de création du message

**Format** : ISO 8601 (`YYYY-MM-DDTHH:mm:ssZ`)

**Exemple** : `2025-01-25T12:00:00Z`

**Obligatoire** : Oui

**Fuseau horaire** : UTC (Z)

### 3.1.5 Message-ID

**Description** : Identifiant unique du message

**Format** : Chaîne de caractères (identifiant unique)

**Exemple** : `MSG-98765-43210`

**Obligatoire** : Oui

**Génération** : Généré automatiquement par le connecteur si non fourni

**Caractéristiques** :
* Unique globalement
* Non réutilisable
* Traçable dans les logs

## 3.2 En-têtes optionnels

### 3.2.1 Target-System

**Description** : Identifiant de l'application cible (si connu)

**Format** : Chaîne de caractères (identifiant unique)

**Exemples** :
* `SAP-Noe` (Application : SAP Noé, Solution : SAP S/4HANA version 1909)
* `Reflex` (Application : Reflex, Solution : WMS Reflex)
* `Nosica` (Application : Nosica, Solution : PeopleSoft)
* `Mercalys` (Application : Mercalys)

**Obligatoire** : Non

**Utilisation** : Utilisé pour le routage et la traçabilité

### 3.2.2 Schema-Version

**Description** : Version du schéma du payload

**Format** : Chaîne de caractères (version)

**Exemples** :
* `v1.0`
* `v2.1`
* `1.0.0`

**Obligatoire** : Non (recommandé)

**Utilisation** : Permet l'évolution du schéma sans casser la compatibilité

### 3.2.3 Correlation-ID

**Description** : Identifiant unique pour le suivi et la corrélation

**Format** : Chaîne de caractères (identifiant unique)

**Exemple** : `CORR-12345-67890`

**Obligatoire** : Non (recommandé fortement)

**Génération** :
* Peut être fourni par l'application source
* Généré automatiquement par le connecteur si non fourni

**Utilisation** :
* Corrélation entre messages liés
* Traçabilité end-to-end
* Association des accusés de réception aux requêtes

### 3.2.4 Parent-Message-ID

**Description** : Identifiant du message parent (pour messages liés)

**Format** : Chaîne de caractères (Message-ID)

**Exemple** : `MSG-PARENT-12345`

**Obligatoire** : Non

**Utilisation** : Pour les messages en réponse ou en chaîne

### 3.2.5 Reply-To

**Description** : Topic/Queue pour les réponses (pattern SEND_REPLY)

**Format** : Chaîne de caractères (topic/queue)

**Exemple** : `topic/reply` ou `queue/reply`

**Obligatoire** : Non

**Utilisation** : Pour le pattern SEND_REPLY

### 3.2.6 X-Segment-Id

**Description** : Identifiant du segment (Mode Fichier uniquement)

**Format** : Chaîne de caractères (identifiant de segment)

**Exemple** : `1001`

**Obligatoire** : Non

**Utilisation** : Pour la traçabilité des segments en Mode Fichier

### 3.2.7 X-Flux-Id

**Description** : Identifiant du flux

**Format** : Chaîne de caractères (identifiant de flux)

**Exemple** : `SALES_ORDER`

**Obligatoire** : Non (recommandé)

**Utilisation** : Pour le routage et la traçabilité

## 3.3 En-têtes personnalisés

**Description** : En-têtes personnalisés peuvent être ajoutés selon les besoins

**Convention de nommage** : Préfixe `X-` pour les en-têtes personnalisés (ex. `X-Custom-Header`)

**Exemples génériques** :
* `X-Business-Unit`
* `X-Region`
* `X-Priority`

**Exemples spécifiques SAP IDoc** :
* `X-IDoc-Type` : Type d'IDoc (ex. `ORDERS05`, `INVOIC01`)
* `X-IDoc-Number` : Numéro d'IDoc SAP
* `X-IDoc-Status` : Statut d'IDoc (ex. `03` - Passed, `51` - Error)
* `X-IDoc-Message-Type` : Type de message IDoc (ex. `ORDERS`, `INVOIC`)
* `X-IDoc-Message-Code` : Code de message IDoc (ex. `ORDERS05`, `INVOIC01`)

Pour plus de détails sur les messages SAP IDoc, voir la section 5.3.1.

---

# 4. Routing (Routage)

Les informations de routage déterminent où et comment le message est distribué dans le MOM.

## 4.1 Topic (Kafka)

**Description** : Topic Kafka où le message est publié

**Format** : Chaîne de caractères (nom de topic)

**Exemple** : `sales.orders.created`

**Obligatoire** : Oui (pour Kafka)

**Convention de nommage** : `{domaine}.{entité}.{action}` (ex. `sales.orders.created`, `payments.received`)

## 4.2 Queue (Solace)

**Description** : Queue Solace où le message est envoyé

**Format** : Chaîne de caractères (nom de queue)

**Exemple** : `orders/created`

**Obligatoire** : Oui (pour Solace)

**Convention de nommage** : `{domaine}/{entité}/{action}` (ex. `orders/created`, `payments/received`)

## 4.3 Partition (Kafka)

**Description** : Partition Kafka (si applicable)

**Format** : Entier (numéro de partition)

**Exemple** : `3`

**Obligatoire** : Non

**Calcul** : Calculée selon la clé de partition (généralement basée sur une clé métier)

**Utilisation** : Pour garantir l'ordre des messages pour une clé donnée

## 4.4 Routing Key (Solace)

**Description** : Clé de routage Solace

**Format** : Chaîne de caractères (clé de routage)

**Exemple** : `SALES_ORDER.1001`

**Obligatoire** : Non

**Utilisation** : Pour le routage conditionnel dans Solace

## 4.5 Règles de routage

Le routage est déterminé selon les règles configurées pour le flux :

* **Par flux** : Le code flux (`X-Flux-Id`) détermine le topic/queue
* **Par type de message** : Le `Message-Type` détermine le topic/queue
* **Par segment** : Le `X-Segment-Id` peut influencer le routage
* **Par règles métier** : Règles personnalisées selon les besoins

---

# 5. Payload (Contenu)

Le payload contient le contenu réel du message.

## 5.1 Format OPAQUE

**Description** : Le payload est traité comme **OPAQUE** (opaque)

**Caractéristiques** :
* Le connecteur ne modifie pas le contenu
* Le payload est transmis tel quel depuis l'application source
* Aucune transformation n'est effectuée par le connecteur

!!! info "Note"
    La transformation complexe des données (mapping métier, enrichissement) est réalisée par **Boomi et DataStage PX** dans la couche d'échange de données, pas dans le connecteur.

## 5.2 Formats supportés

### 5.2.1 JSON

**Description** : Format JSON (recommandé par défaut)

**Content-Type** : `application/json`

**Exemple** :
```json
{
  "orderId": "12345",
  "customerId": "CUST001",
  "amount": 1500.00,
  "items": [
    {
      "productId": "PROD001",
      "quantity": 2,
      "price": 750.00
    }
  ]
}
```

**Avantages** :
* Lisible et débogable
* Support natif dans la plupart des langages
* Flexible et extensible

### 5.2.2 XML

**Description** : Format XML

**Content-Type** : `application/xml` ou `text/xml`

**Exemple** :
```xml
<Order>
  <OrderId>12345</OrderId>
  <CustomerId>CUST001</CustomerId>
  <Amount>1500.00</Amount>
</Order>
```

**Utilisation** : Legacy, systèmes existants

### 5.2.3 Avro

**Description** : Format Avro (pour haute performance et typage fort)

**Content-Type** : `application/avro` ou `avro/binary`

**Avantages** :
* Typage fort
* Haute performance
* Compression intégrée
* Évolution de schéma

**Utilisation** : Pour les volumes importants et les performances critiques

### 5.2.4 Protocol Buffers

**Description** : Format Protocol Buffers (si requis)

**Content-Type** : `application/x-protobuf`

**Avantages** :
* Très compact
* Haute performance
* Typage fort

**Utilisation** : Pour les systèmes nécessitant une performance maximale

### 5.2.5 Texte

**Description** : Format texte brut

**Content-Type** : `text/plain`

**Utilisation** : Cas d'usage spécifiques

### 5.2.6 Binaire (Base64)

**Description** : Données binaires encodées en base64

**Content-Type** : `application/octet-stream`

**Utilisation** : Fichiers, images, données binaires

---

## 5.3 Formats spécifiques par application

Certaines applications utilisent des formats de messages standardisés spécifiques. Cette section décrit les formats spécifiques supportés.

## 5.3.1 Messages SAP IDoc

**Description** : Format IDoc (Intermediate Document) standard SAP pour l'échange de données structurées

**Content-Type** : `application/x-sap-idoc` ou `application/xml` (avec indication IDoc)

**Application** : SAP S/4HANA

### 5.3.1.1 Types de messages IDoc standard

Les types de messages IDoc suivants sont supportés :

**Commandes et ventes** :
* `ORDERS05` : Commande de vente (Sales Order)
* `ORDERS06` : Commande d'achat (Purchase Order)
* `ORDCHG` : Modification de commande

**Factures** :
* `INVOIC01` : Facture client (Customer Invoice)
* `INVOIC02` : Facture fournisseur (Vendor Invoice)
* `INVOIC03` : Facture de crédit

**Livraisons** :
* `DELVRY03` : Bon de livraison (Delivery Note)
* `DELVRY05` : Confirmation de livraison

**Données maîtres** :
* `DEBMAS` : Données maîtres client (Customer Master Data)
* `CREMAS` : Données maîtres fournisseur (Vendor Master Data)
* `MATMAS` : Données maîtres article (Material Master Data)
* `CLFMAS` : Données maîtres classification

**Paiements** :
* `PAYMUL` : Paiement multiple
* `PAYEXT` : Paiement externe

**Autres** :
* `INVOIC` : Facture (générique)
* `ORDERS` : Commande (générique)
* `COND_A` : Conditions (Conditions)

### 5.3.1.2 Structure d'un message IDoc dans MOM

Un message IDoc est encapsulé dans le format MOM standardisé avec des en-têtes spécifiques :

**En-têtes spécifiques IDoc** :
* `X-IDoc-Type` : Type d'IDoc (ex. `ORDERS05`, `INVOIC01`)
* `X-IDoc-Number` : Numéro d'IDoc SAP (si disponible)
* `X-IDoc-Status` : Statut d'IDoc (ex. `03` - Passed, `51` - Error)
* `X-IDoc-Message-Type` : Type de message IDoc (ex. `ORDERS`, `INVOIC`)
* `X-IDoc-Message-Code` : Code de message IDoc (ex. `ORDERS05`, `INVOIC01`)

**Message-Type** : Le `Message-Type` dans les headers standardisés doit correspondre au type IDoc ou être dérivé (ex. `IDOC_ORDERS05`, `IDOC_INVOIC01`)

**Payload** : Le payload contient l'IDoc au format XML standard SAP

### 5.3.1.3 Format XML IDoc

Le payload IDoc est au format XML suivant la structure standard SAP :

<details markdown="1">
<summary>Exemple de structure IDoc XML</summary>

```xml
<?xml version="1.0" encoding="UTF-8"?>
<idoc>
  <EDI_DC40>
    <TABNAM>EDI_DC40</TABNAM>
    <MANDT>100</MANDT>
    <DOCNUM>0000000000123456</DOCNUM>
    <DOCREL>740</DOCREL>
    <STATUS>03</STATUS>
    <DIRECT>2</DIRECT>
    <OUTMOD>2</OUTMOD>
    <EXPRSS>X</EXPRSS>
    <TEST> </TEST>
    <IDOCTYP>ORDERS05</IDOCTYP>
    <CIMTYP> </CIMTYP>
    <MESTYP>ORDERS</MESTYP>
    <MESCOD>ORDERS05</MESCOD>
    <MESFCT> </MESFCT>
    <STD>X</STD>
    <STDVRS> </STDVRS>
    <STDMES> </STDMES>
    <SNDPOR> </SNDPOR>
    <SNDPRT>LS</SNDPRT>
    <SNDPRN>SAP_S4HANA</SNDPRN>
    <RCVPOR> </RCVPOR>
    <RCVPRT>LS</RCVPRT>
    <RCVPRN>Reflex</RCVPRN>
    <CREDAT>20250125</CREDAT>
    <CRETIM>120000</CRETIM>
  </EDI_DC40>
  <E1EDK01>
    <CURCY>EUR</CURCY>
    <HWAER>EUR</HWAER>
    <WKURS>1.000</WKURS>
    <ZTERM>0001</ZTERM>
    <VBTYP> </VBTYP>
    <BSTKD>12345</BSTKD>
    <BSARK> </BSARK>
    <IHREZ> </IHREZ>
    <BNAME> </BNAME>
    <TELF1> </TELF1>
    <TELF2> </TELF2>
    <TELFX> </TELFX>
    <TELTX> </TELTX>
    <TELX1> </TELX1>
    <SPRAS>F</SPRAS>
    <SPRAS_ISO>FR</SPRAS_ISO>
    <E1EDKA1>
      <PARVW>AG</PARVW>
      <KUNNR>CUST001</KUNNR>
      <LIFNR> </LIFNR>
      <PERNR> </PERNR>
      <PARNR> </PARNR>
      <KNREF> </KNREF>
      <DEFPA> </DEFPA>
      <KUNN2> </KUNN2>
    </E1EDKA1>
    <E1EDP01>
      <POSEX>000010</POSEX>
      <PSTYV>TA</PSTYV>
      <MENGE>2</MENGE>
      <MENEE>ST</MENEE>
      <NETWR>1500.00</NETWR>
      <NETPR>750.00</NETPR>
      <PEINH>1</PEINH>
      <MATNR>PROD001</MATNR>
      <ARKTX>Product Description</ARKTX>
    </E1EDP01>
  </E1EDK01>
</idoc>
```

</details>

### 5.3.1.4 Statuts IDoc

Les statuts IDoc suivants sont utilisés :

* `03` : Passed (IDoc traité avec succès) ![DONE][status-green]
* `51` : Error (Erreur lors du traitement) ![BLOCKED][status-red]
* `64` : Error in application (Erreur dans l'application) ![BLOCKED][status-red]
* `01` : Created (IDoc créé) ![PENDING][status-grey]
* `02` : Ready to transfer (Prêt pour transfert) ![IN PROGRESS][status-blue]
* `12` : Error in IDoc (Erreur dans l'IDoc) ![BLOCKED][status-red]
* `26` : Error in application (Erreur dans l'application) ![BLOCKED][status-red]
* `29` : Error in IDoc (Erreur dans l'IDoc) ![BLOCKED][status-red]

### 5.3.1.5 IDoc groupés (IDoc bundles)

Plusieurs IDoc peuvent être groupés dans un seul message MOM :

**Content-Type** : `application/x-sap-idoc-bundle` ou `application/json`

**Structure** :

<details markdown="1">
<summary>Exemple de bundle IDoc en JSON</summary>

```json
{
  "idocBundle": {
    "bundleId": "BUNDLE-12345",
    "timestamp": "2025-01-25T12:00:00Z",
    "idocs": [
      {
        "idocNumber": "0000000000123456",
        "idocType": "ORDERS05",
        "content": "<idoc>...</idoc>"
      },
      {
        "idocNumber": "0000000000123457",
        "idocType": "ORDERS05",
        "content": "<idoc>...</idoc>"
      }
    ]
  }
}
```

</details>

---

# 6. Exemples de messages complets

## 6.1 Exemple 1 : Message JSON simple

**Message MOM (Kafka)** :

<details markdown="1">
<summary>Exemple 1 : Message JSON simple</summary>

```json
{
  "headers": {
    "Content-Type": "application/json",
    "Source-System": "SAP-Noe",
    "Target-System": "Reflex",
    "Message-Type": "SALES_ORDER",
    "Schema-Version": "v1.0",
    "Timestamp": "2025-01-25T12:00:00Z",
    "Correlation-ID": "CORR-12345-67890",
    "Message-ID": "MSG-98765-43210",
    "X-Flux-Id": "SALES_ORDER"
  },
  "routing": {
    "topic": "sales.orders.created",
    "partition": 3
  },
  "payload": {
    "orderId": "12345",
    "customerId": "CUST001",
    "amount": 1500.00,
    "currency": "EUR",
    "items": [
      {
        "productId": "PROD001",
        "quantity": 2,
        "price": 750.00
      }
    ]
  }
}
```

</details>

## 6.2 Exemple 2 : Message avec pattern SEND_REPLY

**Message MOM (Solace)** :

<details markdown="1">
<summary>Exemple 2 : Message avec pattern SEND_REPLY (requête)</summary>

```json
{
  "headers": {
    "Content-Type": "application/json",
    "Source-System": "Reflex",
    "Message-Type": "CREDIT_CHECK",
    "Schema-Version": "v1.0",
    "Timestamp": "2025-01-25T12:00:00Z",
    "Correlation-ID": "CORR-11111-22222",
    "Message-ID": "MSG-33333-44444",
    "Reply-To": "credit/check/reply"
  },
  "routing": {
    "queue": "credit/check",
    "routingKey": "CREDIT_CHECK"
  },
  "payload": {
    "customerId": "CUST001",
    "amount": 5000.00,
    "currency": "EUR"
  }
}
```

</details>

**Message de réponse** :

<details markdown="1">
<summary>Exemple 2 : Message de réponse SEND_REPLY</summary>

```json
{
  "headers": {
    "Content-Type": "application/json",
    "Source-System": "Nosica",
    "Message-Type": "CREDIT_CHECK_RESPONSE",
    "Schema-Version": "v1.0",
    "Timestamp": "2025-01-25T12:00:01Z",
    "Correlation-ID": "CORR-11111-22222",
    "Message-ID": "MSG-44444-55555",
    "Parent-Message-ID": "MSG-33333-44444"
  },
  "routing": {
    "queue": "credit/check/reply"
  },
  "payload": {
    "customerId": "CUST001",
    "approved": true,
    "creditLimit": 10000.00,
    "reason": "Credit check passed"
  }
}
```

</details>

## 6.3 Exemple 3 : Message avec segment (Mode Fichier)

**Message MOM (Kafka)** :

<details markdown="1">
<summary>Exemple 3 : Message avec segment (Mode Fichier)</summary>

```json
{
  "headers": {
    "Content-Type": "application/json",
    "Source-System": "SAP-Noe",
    "Message-Type": "FILE_EXPORT_COMPLETE",
    "Schema-Version": "v1.0",
    "Timestamp": "2025-01-25T12:00:00Z",
    "Correlation-ID": "CORR-12345-67890",
    "Message-ID": "MSG-98765-43210",
    "X-Flux-Id": "SALES_ORDER",
    "X-Segment-Id": "1001"
  },
  "routing": {
    "topic": "file.export.complete",
    "partition": 0
  },
  "payload": {
    "fluxId": "SALES_ORDER",
    "segmentId": "1001",
    "fileName": "SalesOrder_CompanyCodeFR_20250125T120000Z_part0001_rows500000.csv.gz",
    "fileSize": 52428800,
    "recordCount": 500000,
    "status": "SUCCESS"
  }
}
```

</details>

## 6.4 Exemple 4 : Message SAP IDoc (ORDERS05)

**Message MOM (Kafka) avec IDoc** :

<details markdown="1">
<summary>Exemple 4 : Message SAP IDoc (ORDERS05)</summary>

```json
{
  "headers": {
    "Content-Type": "application/x-sap-idoc",
    "Source-System": "SAP-Noe",
    "Target-System": "Reflex",
    "Message-Type": "IDOC_ORDERS05",
    "Schema-Version": "v1.0",
    "Timestamp": "2025-01-25T12:00:00Z",
    "Correlation-ID": "CORR-12345-67890",
    "Message-ID": "MSG-98765-43210",
    "X-IDoc-Type": "ORDERS05",
    "X-IDoc-Number": "0000000000123456",
    "X-IDoc-Status": "03",
    "X-IDoc-Message-Type": "ORDERS",
    "X-IDoc-Message-Code": "ORDERS05",
    "X-Flux-Id": "SALES_ORDER"
  },
  "routing": {
    "topic": "sap.idoc.orders",
    "partition": 3
  },
  "payload": "<?xml version=\"1.0\" encoding=\"UTF-8\"?><idoc><EDI_DC40><TABNAM>EDI_DC40</TABNAM><MANDT>100</MANDT><DOCNUM>0000000000123456</DOCNUM><DOCREL>740</DOCREL><STATUS>03</STATUS><DIRECT>2</DIRECT><OUTMOD>2</OUTMOD><EXPRSS>X</EXPRSS><TEST> </TEST><IDOCTYP>ORDERS05</IDOCTYP><MESTYP>ORDERS</MESTYP><MESCOD>ORDERS05</MESCOD><SNDPRT>LS</SNDPRT><SNDPRN>SAP_S4HANA</SNDPRN><RCVPRT>LS</RCVPRT><RCVPRN>Reflex</RCVPRN><CREDAT>20250125</CREDAT><CRETIM>120000</CRETIM></EDI_DC40><E1EDK01><CURCY>EUR</CURCY><HWAER>EUR</HWAER><WKURS>1.000</WKURS><ZTERM>0001</ZTERM><BSTKD>12345</BSTKD><SPRAS>F</SPRAS><SPRAS_ISO>FR</SPRAS_ISO><E1EDKA1><PARVW>AG</PARVW><KUNNR>CUST001</KUNNR></E1EDKA1><E1EDP01><POSEX>000010</POSEX><PSTYV>TA</PSTYV><MENGE>2</MENGE><MENEE>ST</MENEE><NETWR>1500.00</NETWR><NETPR>750.00</NETPR><PEINH>1</PEINH><MATNR>PROD001</MATNR><ARKTX>Product Description</ARKTX></E1EDP01></E1EDK01></idoc>"
}
```

</details>

!!! info "Note"
    Le payload IDoc est au format XML standard SAP. Pour la lisibilité, il est présenté ici en une seule ligne, mais en réalité il peut être formaté avec indentation.

## 6.5 Exemple 5 : Message SAP IDoc groupé (IDoc bundle)

**Message MOM (Kafka) avec IDoc bundle** :

<details markdown="1">
<summary>Exemple 5 : Message SAP IDoc groupé (IDoc bundle)</summary>

```json
{
  "headers": {
    "Content-Type": "application/x-sap-idoc-bundle",
    "Source-System": "SAP-Noe",
    "Target-System": "Reflex",
    "Message-Type": "IDOC_BUNDLE_ORDERS05",
    "Schema-Version": "v1.0",
    "Timestamp": "2025-01-25T12:00:00Z",
    "Correlation-ID": "CORR-12345-67890",
    "Message-ID": "MSG-98765-43210",
    "X-Flux-Id": "SALES_ORDER"
  },
  "routing": {
    "topic": "sap.idoc.orders",
    "partition": 3
  },
  "payload": {
    "idocBundle": {
      "bundleId": "BUNDLE-12345",
      "timestamp": "2025-01-25T12:00:00Z",
      "idocs": [
        {
          "idocNumber": "0000000000123456",
          "idocType": "ORDERS05",
          "idocStatus": "03",
          "content": "<?xml version=\"1.0\" encoding=\"UTF-8\"?><idoc>...</idoc>"
        },
        {
          "idocNumber": "0000000000123457",
          "idocType": "ORDERS05",
          "idocStatus": "03",
          "content": "<?xml version=\"1.0\" encoding=\"UTF-8\"?><idoc>...</idoc>"
        }
      ]
    }
  }
}
```

</details>

---

# 7. Patterns d'échange

## 7.1 Pattern SEND_REPLY

**Description** : Échange avec réponse explicite (synchrone ou asynchrone)

**Caractéristiques** :
* Le message initial contient `Reply-To` dans les headers
* Le message de réponse contient `Parent-Message-ID` et `Correlation-ID` identique
* Utilisation du `Correlation-ID` pour associer la réponse à la requête

**Exemple** : Voir section 6.2

## 7.2 Pattern PUSH_ACK

**Description** : Envoi avec acquittement technique ou fonctionnel

**Caractéristiques** :
* Le message initial ne contient pas nécessairement `Reply-To`
* Un accusé de réception est envoyé séparément (via un autre mécanisme)
* Utilisation du `Correlation-ID` pour associer l'ACK au message

**Gestion des timeouts** :
* Délai maximum d'attente configurable
* Re-send automatique si ACK non reçu dans le délai imparti
* Idempotence requise côté récepteur

## 7.3 Pattern PUB_SUB

**Description** : Publication pour consommation sans retour attendu

**Caractéristiques** :
* Pas de `Reply-To` dans les headers
* Pas de réponse attendue
* Diffusion vers plusieurs consommateurs

---

# 8. Validation et conformité

## 8.1 Règles de validation

**En-têtes obligatoires** :
* `Content-Type` : Doit être présent et valide
* `Source-System` : Doit être présent et non vide
* `Message-Type` : Doit être présent et non vide
* `Timestamp` : Doit être présent et au format ISO 8601
* `Message-ID` : Doit être présent et unique

**En-têtes recommandés** :
* `Correlation-ID` : Fortement recommandé pour la traçabilité
* `Schema-Version` : Recommandé pour l'évolution du schéma

**Payload** :
* Doit correspondre au `Content-Type` déclaré
* Doit être valide selon le format déclaré (JSON valide, XML valide, etc.)

## 8.2 Gestion des erreurs de validation

* **Rejet du message** : Si les en-têtes obligatoires sont manquants ou invalides
* **Logging** : Tous les messages rejetés sont loggés avec les raisons
* **Notification** : Notification à l'expéditeur en cas de rejet

---

# 9. Sécurité

## 9.1 Chiffrement

* **Chiffrement en transit** : TLS/SSL pour toutes les communications MOM
* **Chiffrement du payload** : Optionnel, selon les besoins de confidentialité

## 9.2 Authentification

* **Authentification MOM** : Authentification requise pour publier/consommer
* **Certificats** : Utilisation de certificats pour l'authentification mutuelle

## 9.3 Intégrité

* **Signature numérique** : Optionnelle, pour garantir l'intégrité du message
* **Checksums** : Calcul et vérification de checksums pour les payloads binaires

Pour plus de détails, voir `Annexe 05 - Sécurité.md`.

---

# 10. Traçabilité et monitoring

## 10.1 Identifiants de traçabilité

* **Message-ID** : Identifiant unique du message
* **Correlation-ID** : Identifiant pour la corrélation end-to-end
* **Parent-Message-ID** : Pour les messages liés

## 10.2 Métadonnées de traçabilité

* **Timestamp** : Horodatage de création
* **Source-System** : Origine du message
* **Target-System** : Destination du message (si connu)
* **X-Flux-Id** : Identifiant du flux

## 10.3 Logging

* Tous les messages sont loggés avec leurs métadonnées
* Utilisation du `Correlation-ID` pour la corrélation dans les logs
* Intégration avec Dynatrace pour le monitoring

Pour plus de détails, voir `Annexe 06 - Monitoring Dynatrace.md`.

---

# 11. Évolution et compatibilité

## 11.1 Versioning

* **Schema-Version** : Utilisation du champ `Schema-Version` pour gérer l'évolution
* **Compatibilité ascendante** : Les nouvelles versions doivent être compatibles avec les anciennes
* **Dépréciation** : Processus de dépréciation pour les anciennes versions

## 11.2 Extension

* **En-têtes personnalisés** : Possibilité d'ajouter des en-têtes personnalisés avec préfixe `X-`
* **Champs additionnels** : Possibilité d'ajouter des champs dans le payload (sans casser la compatibilité)

---

# 12. Références

## 12.1 Documents principaux

* **Vue d'ensemble** : `1 - Vue d'ensemble des modes d'échange.md`
* **Mode MOM - Production** : `3.1 - Mode MOM - Application vers MOM.md`
* **Mode MOM - Consommation** : `3.2 - Mode MOM - MOM vers Application.md`

## 12.2 Annexes techniques

* **Gestion des erreurs et reprise** : `Annexe 04 - Gestion des erreurs et reprise.md`
* **Sécurité** : `Annexe 05 - Sécurité.md`
* **Monitoring Dynatrace** : `Annexe 06 - Monitoring Dynatrace.md`

