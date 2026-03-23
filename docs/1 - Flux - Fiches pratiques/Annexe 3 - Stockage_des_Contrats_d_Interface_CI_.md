---
page_id: "5824577748"
title: Annexe 3 - Stockage des Contrats d'Interface (CI)
---

Ce document constitue la **référence officielle** pour le stockage et la gestion des Contrats d'Interface (CI) liés aux flux SAP Noé.

!!! info "Documents liés"
    - **Contenu d'un CI** : voir le document **2.4 - Rédaction du Contrat d'Interface (CI)**
    - **Processus de création** : voir le document **1 - Création / Modification d'un flux**

---

[[_TOC_]]

---

# Objectif

Ce document définit les règles de **stockage** et de **responsabilité** concernant les **Contrats d'Interface (CI)** relatifs aux flux inter-applicatifs impliquant SAP Noé.

# Règles de stockage

* Les **CI des flux sortants de Noé** et des **flux entrants depuis l'extérieur** doivent être stockés dans un **répertoire central Teams**, adossé à une bibliothèque **SharePoint**.
* Pour les **flux entrants depuis des applications internes STIME**, le CI est stocké dans le périmètre du **RA/SL de l'application source**.
* Chaque CI doit être **référencé dans LeanIX** via un **lien direct vers le fichier** stocké dans le répertoire.


# Répertoire central

Teams

Lien : [Contrats Interface](https://mousquetaires.sharepoint.com/:f:/r/sites/NOE-Contratsdinterface/Documents%20partages/Contrats%20Interface?csf=1&web=1&e=yJgYhx)

!!! warning "Maintenance du lien"
    L'URL SharePoint ci-dessus doit être vérifiée périodiquement. En cas de réorganisation du site SharePoint, le RA/SL responsable du répertoire doit mettre à jour ce document et les liens LeanIX correspondants.

SharePoint

Accessible également via la synchronisation **OneDrive for Business** (les fichiers restent stockés dans SharePoint ; OneDrive offre un accès local synchronisé).

# Nommage et versioning des fichiers de flux

## Convention de nommage

`FLxxxx-vnnn`

* **FLxxxx** : identifiant du flux généré dans LeanIX.
* **vnnn** : version du contrat, par exemple `v001`, `v002`, etc.

## Gestion des versions

* Les versions précédentes doivent être **conservées** pour assurer la **traçabilité**.
* Exemple :

  + `FL0123-v001`
  + `FL0123-v002`

## Cas particuliers : flux en Y

Lorsqu'un **même CI (Contrat d'Interface)** est partagé par plusieurs flux :

* Le CI est **stocké une seule fois**.
* Pour chaque flux supplémentaire qui doit pointer vers ce même CI (`FL5678`, `FL9012`…), on crée un **raccourci** dans SharePoint :

  + Ouvrir SharePoint → clic droit sur le fichier → **« Ajouter un raccourci à OneDrive »** ou **« Copier le lien »**.
  + Créer un **lien symbolique** (fichier .url ou raccourci SharePoint) dans le sous-répertoire du flux concerné.
  + Ainsi, tous les flux liés renvoient vers le **même document source**, garantissant unicité et cohérence.

## Fichiers en cours de création (DRAFT)

* Une **extension spécifique** est utilisée pour distinguer les fichiers non finalisés :

  + `FLxxxx-vnnn-DRAFT`
* Exemple :

  + `FL0456-v001-DRAFT` (fichier de travail)
  + une fois finalisé → `FL0456-v001`

# Responsabilités

* Le **Responsable Applicatif / Solution Lead (RA/SL)** est responsable :

  + De la **création et de la mise à jour** du CI.
  + De l'archivage et du suivi des versions.
  + Du **référencement du CI dans LeanIX**.
  + De la **gestion des accès** au répertoire (validation des demandes).
* L'**architecte système** accompagne le RA/SL lors de la création initiale du CI et garantit la cohérence globale.

# Bénéfices

* **Centralisation** et accès simplifié via Teams et SharePoint.
* **Double visibilité** : usage simple depuis Teams, usage avancé et liens directs depuis SharePoint.
* **Référencement unique** : LeanIX peut pointer directement vers le fichier CI en SharePoint (URL pérenne).
* **Gestion des flux en Y** : simplification grâce à des raccourcis, évitant la duplication des CI.
* **Robustesse** : SharePoint assure le versioning et la traçabilité.
* **Unicité** des CI et élimination des doublons.
* **Responsabilités explicites** pour la création, la mise à jour et l'accès.

