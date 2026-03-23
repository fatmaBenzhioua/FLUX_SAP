---
page_id: "5825298636"
title: 1 - Création / Modification d’un flux
---

[[_TOC_]]

---

!!! info "Documents liés"
    Ce document décrit le **processus de création et de gouvernance** des flux. Pour les étapes de spécification et d'implémentation, voir :
    - **2.1 - Spécification métier d'un flux interapplicatif** → Cadrage métier
    - **2.2 - Spécification fonctionnelles d'un flux interapplicatif** → Détail fonctionnel
    - **2.3 - Spécification de l'architecture du flux** → Architecture technique
    - **2.4 - Rédaction du Contrat d'Interface (CI)** → Formalisation du CI
    - **3 - Mesures techniques** → Implémentation des mesures de sécurité et d'exploitation
    - **Annexe 1 - Responsabilités** → Matrice des responsabilités par type de flux
    - **Annexe 2 - Classification DICP** → Grille de classification des flux
    - **Annexe 3 - Stockage des CI** → Règles de stockage, nommage et versioning

---

# Étape préalable obligatoire

Toute création ou modification de **flux inter-applicatif** (entrant, sortant ou bidirectionnel) doit obligatoirement faire l’objet d’une **étude préalable avec un architecte système**.

Objectifs :

* Maintenir une **vision cohérente** des échanges inter-applicatifs.
* Éviter la prolifération de flux point-à-point en privilégiant **formats pivot** et **patterns standardisés**.
* Garantir une **documentation fiable et complète** (volumétrie, supervision, DICP, etc.) dans LeanIX.
* Préserver la **robustesse, la supervision et la maintenabilité** des intégrations à moyen et long terme.

**Action** : contacter l’architecte système **avant tout début de création ou modification** de flux.

# Création de la fiche flux dans LeanIX

## Quand faut-il créer ou modifier un flux dans LeanIX ?

Un flux doit être **créé dans LeanIX** dans les cas suivants :

* Sur un flux existant : Une **nouvelle source** ou une **nouvelle destination** de données apparaît.
* Il s’agit d’un **échange de données inédit** entre deux systèmes.

Dans ce cas, un **nouveau code de flux** (type **FLxxxx**) doit être généré.

Un flux existant doit être **modifié dans LeanIX** dans les cas suivants :

* Un **nouveau type de données** est transporté par un flux déjà existant.

Dans ce cas, il suffit de **mettre à jour la fiche du flux** dans LeanIX, en ajoutant l’information dans la rubrique **Objets de données**, sans créer un nouveau flux.

## Comment créer le flux dans LeanIX

1. Le **Responsable Applicatif / Solution Lead (RA/SL)**, avec l’appui de l’architecte système, crée la **fiche LeanIX** du flux.
2. Cette fiche génère la **référence unique du flux** sous la forme : `FLxxxx`.
3. La fiche LeanIX doit contenir :

   * Description du flux (source, cible, type de données, DICP, protocole, volumétrie, fréquence, supervision, etc.)
   * Référence vers le fichier **Contrat d’Interface (CI)** stocké dans le répertoire central.

![TODO][STATUS-GRAY] Compléter avec la liste exacte des champs à saisir dans la fiche LeanIX

La **maintenance de la fiche LeanIX** suit les **mêmes règles que le CI** (voir section **Responsabilités** du CI et **Annexe 1 - Responsabilités**).

# Création et maintenance du Contrat d’Interface (CI)

## Définition

Le **Contrat d’Interface (CI)** est le document officiel décrivant :

* Les données échangées (structure, format, règles de mapping).
* Les modalités techniques (protocole, fréquence, volumétrie, sécurité, DICP).
* Les responsabilités associées au flux.

## Responsabilités

* **Flux sortant de Noé** → CI maintenu par le **RA/SL Noé**.
* **Flux entrant depuis une application interne STIME** → CI maintenu par le **RA/SL de l’application source**.
* **Flux entrant depuis une application externe (sans RA/SL interne)** → CI maintenu par le **RA/SL de l’application cible** (Noé ou autre).

!!! info "Détail des responsabilités"
    Pour une matrice complète des responsabilités selon le type de flux (sortant, entrant interne, entrant externe), voir **Annexe 1 - Responsabilités**.

## Règles de nommage

* **Nom de fichier :** `FLxxxx-vnnn`

  + `FLxxxx` = identifiant du flux généré par LeanIX
  + `vnnn` = version du contrat (exemple : `v001`, `v002`, etc.)
* Pour les flux en **Y**, utiliser des **raccourcis (shortcuts)** pointant vers le même fichier CI.

**Exemples :**

* `FL1234-v001`
* `FL5678-v002`
* `FL9012-v001` (avec raccourcis pour d’autres flux liés)

!!! info "Référence complète"
    Pour les règles détaillées de nommage, versioning, convention DRAFT et stockage, voir **Annexe 3 - Stockage des Contrats d’Interface (CI)**.

---

# Stockage des fichiers CI

!!! info "Référence"
    Les règles de stockage, nommage, versioning, convention DRAFT, gestion des flux en Y et mise en oeuvre du répertoire sont détaillées dans **Annexe 3 - Stockage des Contrats d’Interface (CI)**.

**En résumé** :

* Les CI des flux **sortants de Noé** et **entrants de l’extérieur** sont stockés dans un **répertoire central Teams/SharePoint**.
* Les CI des flux entrants depuis une application interne STIME sont stockés dans le périmètre du **RA/SL de l’application source**.
* Chaque fiche flux dans LeanIX doit contenir un **lien direct vers le fichier** CI dans le répertoire.

## Droits d’accès

Deux groupes gèrent l’accès au répertoire central :

| Groupe                  | Mode d’accès              | Description                                  |
| ----------------------- | ------------------------- | -------------------------------------------- |
| **Noé-CI-Consultation** | Lecture seule (Read Only) | Consultation des CI sans modification        |
| **Noé-CI-Modification** | Lecture/Écriture (R/W)    | Création, modification et mise à jour des CI |

---

# Gouvernance et cycle de vie

1. **Création** : tout nouveau flux → CI et fiche LeanIX obligatoires.
2. **Maintenance** : les RA/SL sont responsables de maintenir CI et LeanIX à jour lors de toute évolution du flux.
3. **Versioning** : conserver les versions précédentes des CI dans le répertoire pour assurer la traçabilité (voir **Annexe 3** pour la convention `FLxxxx-vnnn`).
4. **Référencement** : LeanIX doit toujours pointer vers la **dernière version** du CI.
5. **Décommissionnement** : lorsqu’un flux est supprimé ou remplacé, le CI doit être archivé (non supprimé) et la fiche LeanIX mise à jour en conséquence.

---

# Étape suivante

> [!NOTE]
> Une fois le flux créé dans LeanIX et le CI initialisé, les étapes de spécification peuvent débuter.
>
> Voir : **2.1 - Spécification métier d’un flux interapplicatif**

