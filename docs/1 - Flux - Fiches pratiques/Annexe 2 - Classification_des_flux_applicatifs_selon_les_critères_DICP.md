---
page_id: "5824839830"
title: Annexe 2 - Classification des flux applicatifs selon les critères DICP
---

!!! info "Documents liés"
    - **Vue métier simplifiée** : le document **2.1 - Spécification métier d'un flux interapplicatif** propose une vue vulgarisée des échelles DICP destinée aux utilisateurs métier.
    - **Mesures techniques** : le document **3 - Mesures techniques** détaille les mécanismes à mettre en œuvre selon les niveaux DICP.
    - **Correspondance DICP / Mesures** : voir l'**Annexe 08 - Correspondance DICP Mesures techniques** (dans `docs/2 - Flux - Connecteur/`).

---

[[_TOC_]]

---

## 1. Objectif de la démarche

L'objectif de cette méthode est de proposer une classification standard des flux applicatifs sur la base des critères SSI classiques : **Disponibilité, Intégrité, Confidentialité et Preuve** (DICP). Cette analyse permet de **déduire les mécanismes techniques à mettre en œuvre** sur les flux, qu'il s'agisse de sécurité (chiffrement, cloisonnement, supervision...) ou de besoins métiers plus larges (monitoring applicatif, authentification, résilience, journalisation, etc.).

Cette méthode vise aussi à poser les bases d'une industrialisation de l'analyse des flux dans les projets, en fournissant un référentiel réutilisable par les équipes architecture, projet et production. **Elle est volontairement simple et pragmatique** : elle s'appuie sur des critères connus (DICP), ne nécessite pas d'outillage complexe, et permet d'aboutir rapidement à des décisions techniques concrètes.

## 2. Méthode de classification DICP

Les critères DICP permettent de qualifier l'importance, la sensibilité et la traçabilité des flux applicatifs. Chaque critère est évalué sur une échelle de 1 à 4, du plus faible au plus critique. Une fois les niveaux attribués, on peut facilement en déduire les exigences techniques nécessaires. **Cette méthode permet d'harmoniser l'analyse entre projets, sans expertise SSI poussée.**

Les définitions détaillées des niveaux sont présentées en annexe.

## 3. Déduction des exigences techniques à partir des niveaux DICP

Plutôt que de s'appuyer sur une matrice complexe, la méthode propose d'**identifier les exigences techniques** pertinentes en fonction des niveaux DICP attribués à chaque flux. Cette analyse se fait par **lecture croisée** avec :

- Le document **3 - Mesures techniques**, qui détaille les mécanismes applicables par zone d'échange.
- L'**Annexe 08 - Correspondance DICP Mesures techniques** (`docs/2 - Flux - Connecteur/Annexe 08 - Correspondance DICP Mesures techniques.md`), qui fournit le tableau de correspondance entre niveaux DICP et mesures à mettre en œuvre (chiffrement, cloisonnement, supervision, journalisation, authentification, etc.).

### Illustration par quelques exemples

* **Flux d'observation de logs** : D=1, I=1, C=1, P=2 → Aucun mécanisme critique requis, logs techniques locaux
* **Flux de synchronisation entre 2 applis internes** : D=2, I=2, C=2, P=2 → TLS + logs + auth simple
* **Flux comptable** : D=3, I=4, C=3, P=3 → TLS renforcé + supervision + auth forte + centralisation des journaux
* **Flux avec données personnelles sensibles vers un prestataire extérieur** : D=3, I=3, C=4, P=4 → Chiffrement mutuel, SIEM, cloisonnement, journaux horodatés et signés

> [!WARNING]
> Le niveau d'intégrité ou de preuve peut justifier à lui seul un monitoring ou une journalisation poussée, même en l'absence d'exigence forte sur la confidentialité.

## 4. Généralisation à d'autres contextes

Cette méthode, bien que construite initialement dans le cadre des flux inter-applicatifs SAP Noé, repose sur des standards SSI (DICP) adaptables à tout environnement technique. Elle peut donc servir de référence pour la classification de flux dans d'autres applications, projets ou audits d'architecture.

Elle est particulièrement pertinente pour :

* L'analyse de flux inter-applicatifs dans les projets
* La définition des règles de firewall / proxys / routeurs
* Le déploiement d'outils de supervision technique ou métier
* La définition de modèles de sécurisation réseau et applicative
* **La mise en conformité sur les aspects de journaux, audits, preuves ou non-répudiation**

---

## Annexes — Échelles de classification détaillées

### Checklist d'application de la méthode

1. **Identifier les flux applicatifs à analyser**

   * Flux inter-applicatifs, flux vers l'extérieur, flux critiques internes…
2. **Qualifier chaque flux selon les critères DICP**

   * Disponibilité : quelle tolérance à l'interruption ou perte de données ?
   * Intégrité : quel impact en cas de modification involontaire ?
   * Confidentialité : les données sont-elles sensibles ?
   * Preuve : faut-il garder une trace fiable et exploitable de ce flux ?
3. **Attribuer un niveau de 1 à 4 à chaque critère**

   * Utiliser les échelles de l'annexe
4. **Déduire les exigences techniques**

   * Rechercher les mécanismes à mettre en œuvre : chiffrement, cloisonnement, supervision, authentification, journalisation
5. **Documenter et tracer les décisions prises**

   * Pour chaque flux : justification DICP, mesures appliquées, commentaires spécifiques
6. **Vérifier la cohérence globale**

   * Valider les choix techniques avec les architectes, la sécurité, les métiers si besoin

### Échelle de Disponibilité

#### 1 - Minimal (Vert)

**Best effort**
Une indisponibilité prolongée ou une perte de données, même totale, n'auraient qu'un impact négligeable ou nul pour le métier.
Pas d'engagement particulier requis sur le temps de rétablissement de l'accès aux données, ni sur la fraîcheur des données en cas de reprise après incident.

#### 2 - Standard (Bleu)

Une indisponibilité prolongée ou une perte de données auraient un impact limité pour l'entreprise.
En cas d'incident, le service doit pouvoir être rétabli dans les jours qui suivent (sans dépasser la semaine), ou la perte des données ne doit pas dépasser la semaine (fraîcheur des données nécessaire pour la reprise : inférieure ou égale à J-7).

#### 3 - Fort (Jaune)

Une indisponibilité prolongée ou une perte de données auraient un impact important pour l'entreprise.
En cas d'incident, l'accès aux données doit pouvoir être rétabli dans les heures qui suivent (sans dépasser 24h), ou la perte des données ne doit pas dépasser la journée (fraîcheur des données nécessaire pour la reprise : inférieure ou égale à J-1).

#### 4 - Maximal (Rouge)

**Haute disponibilité**
Toute interruption du traitement des données aurait un impact maximal, intolérable pour l'entreprise.
En cas d'incident, une indisponibilité du traitement des données ou une perte de données, même minimes, porteraient atteinte à un processus clé de l'entreprise avec un préjudice intolérable (gravité maximale de l'impact), et doivent être absolument évités.

#### Échelle de disponibilité synthétique

| Niveau | Nom      | Temps max de rétablissement | Perte de données max autorisée | Impact             |
| ------ | -------- | --------------------------- | ------------------------------ | ------------------ |
| 1      | Minimal  | Non défini                  | Totale possible                | Nul ou négligeable |
| 2      | Standard | Jusqu'à 7 jours             | Jusqu'à J-7                    | Limité             |
| 3      | Fort     | Moins de 24h                | Jusqu'à J-1                    | Important          |
| 4      | Maximal  | À éviter absolument         | Aucune tolérance               | Intolérable        |

### Échelle d'Intégrité

| Niveau | Nom      | Description                                                                                              |
| ------ | -------- | -------------------------------------------------------------------------------------------------------- |
| 1      | Minimal  | Pas de besoin spécifique. L'impact d'une modification inappropriée est nul ou négligeable.               |
| 2      | Standard | Contrôles techniques simples et vérifications métier a posteriori suffisent.                             |
| 3      | Fort     | L'intégrité est critique : modification réservée, détection et possibilité de retour à l'état antérieur. |
| 4      | Maximal  | Garantie d'authenticité permanente. Aucun doute possible sur l'origine et l'absence de modification.     |

### Échelle de Confidentialité

| Niveau | Nom      | Description                                                                                            |
| ------ | -------- | ------------------------------------------------------------------------------------------------------ |
| 1      | Minimal  | Les données sont publiques ou sans valeur sensible.                                                    |
| 2      | Standard | Les données méritent une certaine protection, mais leur divulgation serait sans conséquence majeure.   |
| 3      | Fort     | Les données sont sensibles, confidentielles ou internes.                                               |
| 4      | Maximal  | Données personnelles, financières, stratégiques ou soumises à réglementation (RGPD, secret métier...). |

### Échelle de Preuve (Traçabilité)

| Niveau | Nom      | Description                                                                                                                                 |
| ------ | -------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| 1      | Minimal  | Aucune exigence de traçabilité particulière. Logs non nécessaires ou purement techniques.                                                   |
| 2      | Standard | Journaux techniques standards (logs applicatifs, journaux système) conservés localement.                                                    |
| 3      | Fort     | Journaux conservés centralement, avec accès restreint et horodatage fiable.                                                                 |
| 4      | Maximal  | Exigence de traçabilité certifiable : non-répudiation, signature, stockage sécurisé des journaux, horodatage légal, audit externe possible. |

