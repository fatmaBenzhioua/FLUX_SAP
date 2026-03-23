---
page_id: "5883002981"
title: Annexe 03 - Guide pratique IDoc import-export
---

[[_TOC_]]

# Import / Export d'IDocs via `/sap/bc/idoc_xml`

## SAP S/4HANA 1909 -- Guide de configuration et d'utilisation

Ce document décrit comment configurer et utiliser le service ICF standard `/sap/bc/idoc_xml` pour exporter et importer des IDocs (y compris les types IDoc personnalisés) via HTTP au format XML. Cette approche ne nécessite **aucun développement ABAP spécifique** -- uniquement de la configuration -- et préserve la structure hiérarchique complète des IDocs (en-tête, lignes, partenaires, segments imbriqués, etc.).

---

## Vue d'ensemble

Le endpoint `/sap/bc/idoc_xml` est un service ICF (Internet Communication Framework) standard SAP qui sérialise et désérialise les IDocs vers/depuis XML via HTTP. Il fonctionne avec **tout type d'IDoc** enregistré dans le système -- standard (`ORDERS05`, `MATMAS05`, `DESADV01`...) ou personnalisé (`ZMYCUSTOM01`...) -- car la sérialisation est entièrement **pilotée par les métadonnées**, en lisant la définition de l'IDoc depuis `WE30`/`WE31`.

**Avantages clés :**

- Support complet des structures hiérarchiques (segments parent/enfant, segments répétitifs, toute profondeur d'imbrication)
- Fonctionne de manière identique pour les types IDoc standard et personnalisés
- Aucun code ABAP spécifique requis
- Supervision complète des IDocs via `WE05` / `BD87`
- Authentification SAP standard (Basic Auth, certificats, SSO)
- Compatible avec tout client HTTP (Python `requests`, `curl`, Postman, middleware...)

---

## Prérequis

Avant d'utiliser ce endpoint, cinq étapes de configuration doivent être réalisées dans le système SAP.

---

### Étape 1 -- Activer le service ICF

**Transaction :** `SICF`

Le service ICF doit être actif pour que la communication HTTP fonctionne.

**Procédure :**

1. Ouvrir la transaction `SICF`
2. Dans l'arborescence, naviguer vers : `default_host` > `sap` > `bc` > `idoc_xml`
3. Clic droit sur le noeud du service > **Activer le service**
4. L'icône doit passer au **vert** (actif)

**Vérification :**

Ouvrir un navigateur et accéder à :

```
https://<host>:<port>/sap/bc/idoc_xml
```

Une invite d'authentification (Basic Auth) doit apparaître. Après connexion, une réponse s'affiche (même s'il s'agit d'une erreur concernant des paramètres manquants -- cela confirme que le service est accessible).

**Considérations de sécurité :**

- Restreindre l'accès via l'objet d'autorisation du service ICF `S_ICF`
- Envisager l'attribution d'un utilisateur système dédié avec uniquement les autorisations liées aux IDocs
- Utiliser HTTPS (port 443 / 8443) -- jamais HTTP en clair en production

---

### Étape 2 -- Définir le système logique

**Transaction :** `SALE` (ou `BD54`)

Le système logique identifie le partenaire externe qui envoie ou reçoit des IDocs.

**Procédure :**

1. Ouvrir `SALE` > *Systèmes émetteur et récepteur* > *Systèmes logiques* > *Définir système logique*
2. Créer une nouvelle entrée, par exemple :

| Champ | Valeur |
|---|---|
| Système logique | `ZEXTERNAL_CLI` |
| Description | `External CLI/Python IDoc Client` |

3. Sauvegarder

!!! info "Remarque"
    Si vous disposez déjà d'un système logique pour votre application externe (par exemple, issu d'une connexion PI/PO), vous pouvez le réutiliser.

---

### Étape 3 -- Configurer les profils partenaires

**Transaction :** `WE20`

Les profils partenaires définissent **quels types d'IDoc** un partenaire est autorisé à envoyer et recevoir, ainsi que **la manière** dont ils sont traités.

#### 3a -- Créer le profil partenaire

1. Ouvrir `WE20`
2. Cliquer sur *Créer* (ou rechercher votre partenaire existant)
3. Renseigner :

| Champ | Valeur |
|---|---|
| N° partenaire | `ZEXTERNAL_CLI` (votre système logique) |
| Type de partenaire | `LS` (système logique) |
| Statut du partenaire | Actif |

#### 3b -- Ajouter les paramètres sortants (pour l'export)

Dans la section *Paramètres sortants*, cliquer sur *Ajouter* :

| Champ | Valeur | Notes |
|---|---|---|
| Type de message | ex. `ORDERS` | Le type de message métier |
| Port récepteur | `ZXML_HTTP` | (créé à l'étape 4) |
| Type IDoc (type de base) | ex. `ORDERS05` ou `ZMYCUSTOM01` | Le type de base IDoc |
| Mode de sortie | *Transférer l'IDoc immédiatement* | Ou collecter et envoyer par lot |

Répéter pour chaque type de message / type IDoc que vous souhaitez exporter.

#### 3c -- Ajouter les paramètres entrants (pour l'import)

Dans la section *Paramètres entrants*, cliquer sur *Ajouter* :

| Champ | Valeur | Notes |
|---|---|---|
| Type de message | ex. `ORDERS` | Doit correspondre à ce que vous envoyez en POST |
| Code traitement | ex. `ORDE` | Détermine le module fonction entrant |
| Type IDoc (type de base) | ex. `ORDERS05` ou `ZMYCUSTOM01` | Doit correspondre au contenu XML |

Le **code traitement** est lié au module fonction qui traite les données de l'IDoc et crée le document SAP correspondant (commande client, fiche article, etc.). Pour les IDocs personnalisés, vous définissez votre propre code traitement dans `WE42` pointant vers votre module fonction spécifique.

**Codes traitement standard courants :**

| Type de message | Code traitement | Crée |
|---|---|---|
| `ORDERS` | `ORDE` | Commande client |
| `MATMAS` | `MATM` | Fiche article |
| `DESADV` | `DELS` | Livraison |
| `DEBMAS` | `DEBM` | Fiche client |
| `CREMAS` | `CREM` | Fiche fournisseur |

---

### Étape 4 -- Configurer le port

**Transaction :** `WE21`

Les ports définissent le mécanisme de transport technique pour les IDocs.

#### Pour les flux sortants (export)

Créer un port **XML-HTTP** :

1. Ouvrir `WE21`
2. Sélectionner *XML-HTTP* dans l'arborescence gauche > cliquer sur *Créer*
3. Renseigner :

| Champ | Valeur |
|---|---|
| Port | `ZXML_HTTP` |
| Description | `XML HTTP Port for external client` |
| Type de contenu | `application/xml` |
| Destination HTTP | (destination RFC de type `G` pointant vers votre endpoint externe, si envoi poussé) |

!!! tip "Alternative pour l'export en mode tirage (pull)"
    Si votre outil externe récupère les IDocs plutôt que SAP ne les pousse, vous n'avez pas strictement besoin d'un port sortant. À la place, vous lisez les IDocs existants via `BAPI_IDOC_READ_COMPLETELY` ou les interrogez depuis les tables IDoc et sérialisez vous-même en XML. Cependant, avoir le port configuré active le mécanisme ALE standard en mode poussé (push).

#### Pour les flux entrants (import)

Les flux entrants ne nécessitent généralement pas de configuration de port séparée -- SAP utilise le port `TRFC` par défaut ou le service XML-HTTP gère lui-même le routage entrant en se basant sur le profil partenaire. L'essentiel est que le profil partenaire (étape 3c) dispose des paramètres entrants corrects.

---

### Étape 5 -- Modèle de distribution (optionnel mais recommandé)

**Transaction :** `BD64`

Le modèle de distribution définit quels types de messages circulent entre quels systèmes logiques. Bien que non strictement requis pour l'envoi HTTP entrant, c'est une bonne pratique pour les flux sortants et à des fins de documentation.

1. Ouvrir `BD64` > Passer en mode *Modification*
2. Créer ou sélectionner une vue de modèle
3. Ajouter le type de message :

| Champ | Valeur |
|---|---|
| Émetteur | Votre système logique SAP (ex. `S4H_100`) |
| Récepteur | `ZEXTERNAL_CLI` |
| Type de message | ex. `ORDERS` |

4. Sauvegarder et *Distribuer* le modèle (`BD64` > Environnement > Générer profils partenaires -- ou maintenir manuellement comme à l'étape 3)

---

## Utilisation

### Export d'IDocs (flux sortants)

Il existe deux modes d'export des IDocs au format XML.

#### Mode A -- Poussé (push) : SAP envoie automatiquement

C'est le mode ALE standard :

1. Un événement métier déclenche la création de l'IDoc (ex. modification de commande client, mise à jour de fiche article, ou un programme spécifique appelant `MASTER_IDOC_DISTRIBUTE`)
2. SAP crée l'IDoc et l'écrit dans les tables IDoc (`EDIDC`, `EDID4`)
3. En fonction du profil partenaire et du port, SAP sérialise l'IDoc en XML et l'envoie en POST vers la destination HTTP configurée
4. Le système externe reçoit le XML

**Déclenchement manuel pour les tests :**

- `WE19` -- Outil de test : créer et envoyer un IDoc manuellement
- `BD10` -- Envoyer une fiche article
- `BD12` -- Envoyer une fiche client

#### Mode B -- Tirage (pull) : le client externe récupère

Votre outil externe interroge SAP pour récupérer les IDocs au format XML :

**Option 1 -- Via BAPI (RFC ou wrapper OData) :**

Appeler `BAPI_IDOC_READ_COMPLETELY` avec le numéro d'IDoc. La BAPI retourne :

- `EDI_DC` -- Enregistrement de contrôle (direction, type de message, partenaire, statut...)
- `EDI_DD` -- Enregistrements de données (nom du segment, données du segment, niveau hiérarchique, segment parent)

Votre outil externe reçoit l'arborescence complète des segments et peut reconstituer la hiérarchie en utilisant `SEGNUM` (numéro de segment), `PSGNUM` (numéro de segment parent) et `HLEVEL` (niveau hiérarchique).

**Option 2 -- Via HTTP GET direct (si configuré) :**

```
GET https://<host>:<port>/sap/bc/idoc_xml/<idoc_type>/<idoc_number>
```

Authentification : Basic Auth avec un utilisateur système disposant des autorisations de lecture IDoc.

#### Exemple de structure XML en sortie

Pour un IDoc personnalisé `ZMYORDER01` avec en-tête, partenaires et postes :

```xml
<?xml version="1.0" encoding="UTF-8"?>
<ZMYORDER01>
  <IDOC BEGIN="1">
    <EDI_DC40 SEGMENT="1">
      <TABNAM>EDI_DC40</TABNAM>
      <MANDT>100</MANDT>
      <DOCNUM>0000000001234567</DOCNUM>
      <DIRECT>1</DIRECT>
      <IDOCTYP>ZMYORDER01</IDOCTYP>
      <MESTYP>ZMYORDER</MESTYP>
      <SNDPOR>SAPS4H</SNDPOR>
      <SNDPRT>LS</SNDPRT>
      <SNDPRN>S4H_100</SNDPRN>
      <RCVPOR>ZXML_HTTP</RCVPOR>
      <RCVPRT>LS</RCVPRT>
      <RCVPRN>ZEXTERNAL_CLI</RCVPRN>
    </EDI_DC40>

    <!-- Header segment (level 2) -->
    <Z1MYHEAD SEGMENT="1">
      <ORDER_NUMBER>4500012345</ORDER_NUMBER>
      <ORDER_DATE>20250301</ORDER_DATE>
      <CURRENCY>EUR</CURRENCY>

      <!-- Partner segments (level 3, repeating, children of header) -->
      <Z1MYPART SEGMENT="1">
        <PARTNER_ROLE>AG</PARTNER_ROLE>
        <PARTNER_NUMBER>0000001000</PARTNER_NUMBER>
        <PARTNER_NAME>ACME Corp</PARTNER_NAME>
      </Z1MYPART>

      <Z1MYPART SEGMENT="2">
        <PARTNER_ROLE>WE</PARTNER_ROLE>
        <PARTNER_NUMBER>0000001001</PARTNER_NUMBER>
        <PARTNER_NAME>ACME Warehouse</PARTNER_NAME>
      </Z1MYPART>

      <!-- Line item segments (level 3, repeating, children of header) -->
      <Z1MYITEM SEGMENT="1">
        <ITEM_NUMBER>000010</ITEM_NUMBER>
        <MATERIAL>MAT-001</MATERIAL>
        <QUANTITY>100.000</QUANTITY>
        <UOM>ST</UOM>
        <NET_PRICE>25.50</NET_PRICE>

        <!-- Schedule line (level 4, child of item) -->
        <Z1MYSCHED SEGMENT="1">
          <DELIVERY_DATE>20250315</DELIVERY_DATE>
          <SCHED_QUANTITY>60.000</SCHED_QUANTITY>
        </Z1MYSCHED>

        <Z1MYSCHED SEGMENT="2">
          <DELIVERY_DATE>20250330</DELIVERY_DATE>
          <SCHED_QUANTITY>40.000</SCHED_QUANTITY>
        </Z1MYSCHED>
      </Z1MYITEM>

      <Z1MYITEM SEGMENT="2">
        <ITEM_NUMBER>000020</ITEM_NUMBER>
        <MATERIAL>MAT-002</MATERIAL>
        <QUANTITY>50.000</QUANTITY>
        <UOM>KG</UOM>
        <NET_PRICE>12.00</NET_PRICE>

        <Z1MYSCHED SEGMENT="1">
          <DELIVERY_DATE>20250320</DELIVERY_DATE>
          <SCHED_QUANTITY>50.000</SCHED_QUANTITY>
        </Z1MYSCHED>
      </Z1MYITEM>

    </Z1MYHEAD>
  </IDOC>
</ZMYORDER01>
```

Cet exemple illustre quatre niveaux d'imbrication : contrôle > en-tête > partenaires/postes > échéances de livraison. Le XML reproduit fidèlement la hiérarchie des segments définie dans `WE30`.

---

### Import d'IDocs (flux entrants)

Votre outil externe envoie un IDoc XML en POST vers SAP, qui crée l'IDoc et déclenche son traitement.

#### Requête HTTP

```
POST https://<host>:<port>/sap/bc/idoc_xml
Content-Type: application/xml
Authorization: Basic <base64(user:password)>

<?xml version="1.0" encoding="UTF-8"?>
<ZMYORDER01>
  <IDOC BEGIN="1">
    <EDI_DC40 SEGMENT="1">
      <TABNAM>EDI_DC40</TABNAM>
      <DIRECT>2</DIRECT>
      <IDOCTYP>ZMYORDER01</IDOCTYP>
      <MESTYP>ZMYORDER</MESTYP>
      <SNDPOR>ZXML_HTTP</SNDPOR>
      <SNDPRT>LS</SNDPRT>
      <SNDPRN>ZEXTERNAL_CLI</SNDPRN>
      <RCVPOR>SAPS4H</RCVPOR>
      <RCVPRT>LS</RCVPRT>
      <RCVPRN>S4H_100</RCVPRN>
    </EDI_DC40>

    <Z1MYHEAD SEGMENT="1">
      <ORDER_NUMBER>NEW</ORDER_NUMBER>
      <ORDER_DATE>20250302</ORDER_DATE>
      <CURRENCY>EUR</CURRENCY>

      <Z1MYPART SEGMENT="1">
        <PARTNER_ROLE>AG</PARTNER_ROLE>
        <PARTNER_NUMBER>0000001000</PARTNER_NUMBER>
      </Z1MYPART>

      <Z1MYITEM SEGMENT="1">
        <ITEM_NUMBER>000010</ITEM_NUMBER>
        <MATERIAL>MAT-001</MATERIAL>
        <QUANTITY>200.000</QUANTITY>
        <UOM>ST</UOM>

        <Z1MYSCHED SEGMENT="1">
          <DELIVERY_DATE>20250401</DELIVERY_DATE>
          <SCHED_QUANTITY>200.000</SCHED_QUANTITY>
        </Z1MYSCHED>
      </Z1MYITEM>

    </Z1MYHEAD>
  </IDOC>
</ZMYORDER01>
```

**Champs clés de `EDI_DC40` pour les flux entrants :**

| Champ | Valeur | Signification |
|---|---|---|
| `DIRECT` | `2` | IDoc entrant |
| `IDOCTYP` | Votre type de base IDoc | Doit correspondre à la définition `WE30` |
| `MESTYP` | Type de message | Doit correspondre à la configuration entrante du profil partenaire |
| `SNDPRT` / `SNDPRN` | Type et numéro du partenaire émetteur | Doit correspondre à un profil partenaire dans `WE20` |
| `RCVPRT` / `RCVPRN` | Récepteur (votre système SAP) | Votre système logique SAP |

#### Réponse

SAP retourne une réponse XML indiquant le succès ou l'échec :

```xml
<?xml version="1.0" encoding="UTF-8"?>
<IDOC_RESPONSE>
  <IDOC_NUMBER>0000000001234568</IDOC_NUMBER>
  <STATUS>53</STATUS>
  <STATUS_TEXT>Application document posted</STATUS_TEXT>
</IDOC_RESPONSE>
```

**Codes de statut IDoc courants :**

| Statut | Signification | Action |
|---|---|---|
| `53` | Document applicatif créé avec succès | Terminé |
| `64` | IDoc prêt à être transféré à l'application | Nécessite un traitement |
| `51` | Document applicatif non créé (erreur) | Vérifier `WE05` / `BD87` |
| `56` | IDoc ajouté avec des erreurs | Vérifier les données des segments |

#### Flux de traitement

1. SAP reçoit le XML via `/sap/bc/idoc_xml`
2. Le XML est analysé et validé par rapport aux métadonnées du type IDoc
3. Un enregistrement IDoc est créé dans `EDIDC` / `EDID4`
4. Le profil partenaire est recherché > le code traitement entrant est déterminé
5. Le module fonction associé est appelé (ex. `IDOC_INPUT_ORDERS` pour les commandes standard, ou votre module fonction spécifique pour les IDocs personnalisés)
6. Le module fonction traite les données et crée le document métier
7. Le statut de l'IDoc est mis à jour (visible dans `WE05`)

---

## Supervision et résolution de problèmes

### Transactions clés

| Transaction | Utilisation |
|---|---|
| `WE05` | Liste des IDocs -- recherche par date, direction, statut, type de message, partenaire |
| `BD87` | Retraitement des IDocs -- sélectionner les IDocs en erreur et les retraiter |
| `WE19` | Outil de test -- créer et envoyer un IDoc manuellement |
| `WE02` | Affichage IDoc -- consulter l'enregistrement de contrôle, les segments de données, les enregistrements de statut |

### Problèmes courants et solutions

!!! warning "HTTP 401 / 403 -- Erreur d'authentification ou d'autorisation"
    Vérifier que l'utilisateur système dispose des objets d'autorisation : `S_IDOC_ALL` ou des autorisations `S_IDOC` spécifiques, ainsi que `S_ICF` pour le service.

!!! warning "HTTP 500 -- Erreur interne du serveur"
    Vérifier `SM21` (journal système) et `ST22` (analyse des dumps). Souvent causé par un profil partenaire manquant ou un service inactif.

!!! warning "IDoc statut 51 -- Document applicatif non créé"
    Ouvrir l'IDoc dans `WE02`, aller dans l'onglet *Enregistrements de statut*. Le message de statut explique généralement l'erreur (champ obligatoire manquant, données invalides, problème d'autorisation au niveau applicatif).

!!! warning "IDoc statut 56 -- IDoc avec erreurs"
    La validation des segments a échoué. Vérifier que votre structure XML correspond exactement à la définition de l'IDoc dans `WE30` (noms de segments, hiérarchie, longueurs de champs).

!!! warning "IDoc statut 64 -- Prêt mais non traité"
    Exécuter `BD87` pour déclencher le traitement, ou vérifier que le code traitement est correctement affecté dans le profil partenaire.

!!! warning "Profil partenaire introuvable"
    Vérifier que `SNDPRT` + `SNDPRN` dans votre XML correspond à un partenaire dans `WE20`, et que la combinaison type de message + type IDoc est configurée dans les paramètres entrants.

---

## Exemples de clients externes

### Python -- Export (lire un IDoc au format XML)

```python
import requests

SAP_HOST = "https://sap-host:8443"
AUTH = ("IDOC_USER", "password")

# Read a specific IDoc
idoc_number = "0000000001234567"
response = requests.get(
    f"{SAP_HOST}/sap/bc/idoc_xml",
    params={"idoc_number": idoc_number},
    auth=AUTH,
    verify=True  # SSL certificate validation
)

if response.status_code == 200:
    idoc_xml = response.text
    print(idoc_xml)
    # Parse with xml.etree.ElementTree or lxml for further processing
```

### Python -- Import (envoyer un IDoc XML en POST)

```python
import requests

SAP_HOST = "https://sap-host:8443"
AUTH = ("IDOC_USER", "password")

idoc_xml = """<?xml version="1.0" encoding="UTF-8"?>
<ZMYORDER01>
  <IDOC BEGIN="1">
    <EDI_DC40 SEGMENT="1">
      <TABNAM>EDI_DC40</TABNAM>
      <DIRECT>2</DIRECT>
      <IDOCTYP>ZMYORDER01</IDOCTYP>
      <MESTYP>ZMYORDER</MESTYP>
      <SNDPOR>ZXML_HTTP</SNDPOR>
      <SNDPRT>LS</SNDPRT>
      <SNDPRN>ZEXTERNAL_CLI</SNDPRN>
      <RCVPOR>SAPS4H</RCVPOR>
      <RCVPRT>LS</RCVPRT>
      <RCVPRN>S4H_100</RCVPRN>
    </EDI_DC40>
    <Z1MYHEAD SEGMENT="1">
      <ORDER_NUMBER>NEW</ORDER_NUMBER>
      <ORDER_DATE>20250302</ORDER_DATE>
      <CURRENCY>EUR</CURRENCY>
      <Z1MYITEM SEGMENT="1">
        <ITEM_NUMBER>000010</ITEM_NUMBER>
        <MATERIAL>MAT-001</MATERIAL>
        <QUANTITY>100.000</QUANTITY>
        <UOM>ST</UOM>
      </Z1MYITEM>
    </Z1MYHEAD>
  </IDOC>
</ZMYORDER01>"""

response = requests.post(
    f"{SAP_HOST}/sap/bc/idoc_xml",
    data=idoc_xml.encode("utf-8"),
    headers={"Content-Type": "application/xml"},
    auth=AUTH,
    verify=True
)

print(f"Status: {response.status_code}")
print(f"Response: {response.text}")
```

### curl -- Import

```bash
curl -X POST "https://sap-host:8443/sap/bc/idoc_xml" \
  -H "Content-Type: application/xml" \
  -u "IDOC_USER:password" \
  -d @my_idoc.xml
```

---

## Conversion XML vers/depuis JSON

Si vos outils externes préfèrent le JSON, effectuez la conversion côté externe. Le endpoint SAP communique toujours en XML, mais la conversion est simple.

### Exemple Python -- XML vers/depuis JSON

```python
import xmltodict
import json

# XML to JSON (after export)
with open("idoc_export.xml") as f:
    idoc_dict = xmltodict.parse(f.read())
idoc_json = json.dumps(idoc_dict, indent=2)

# JSON to XML (before import)
with open("idoc_import.json") as f:
    idoc_dict = json.load(f)
idoc_xml = xmltodict.unparse(idoc_dict, pretty=True)
```

Cette approche préserve la hiérarchie complète -- `xmltodict` gère les éléments imbriqués et les segments répétitifs (en les convertissant automatiquement en listes lorsque plusieurs éléments frères portent le même nom de balise).

---

## Synthèse

| Aspect | Détail |
|---|---|
| **Endpoint** | `/sap/bc/idoc_xml` |
| **Protocole** | HTTPS (POST pour l'import, GET pour l'export) |
| **Format** | XML, piloté par les métadonnées de `WE30`/`WE31` |
| **Types IDoc** | Tous -- standard et personnalisés |
| **Structures hiérarchiques** | Support complet (toute profondeur d'imbrication) |
| **Authentification** | Basic Auth, certificats X.509 ou SAP Logon Tickets |
| **Supervision** | `WE05`, `BD87`, `WE02` -- supervision IDoc standard |
| **Gestion des erreurs** | Codes de statut IDoc, retraitement via `BD87` |
| **Développement ABAP nécessaire** | Aucun pour le transport ; uniquement pour la logique de traitement entrant spécifique |
| **Version SAP** | Disponible dans S/4HANA 1909 et toutes les versions récentes |
