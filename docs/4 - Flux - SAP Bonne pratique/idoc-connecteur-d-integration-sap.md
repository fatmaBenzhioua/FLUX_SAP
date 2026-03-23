---
page_id: "5881233504"
title: IDoc — Connecteur d'intégration SAP
---

# IDoc — Connecteur d'intégration SAP

## 1. Principe

Un IDoc (Intermediate Document) est le connecteur d'intégration asynchrone de Zone 1. Il structure les messages métier SAP sous forme normalisée (EDI), les stocke en base et les achemine vers les systèmes partenaires via un port de transport.

> [!IMPORTANT]
> **Position dans le référentiel :** l'IDoc est toléré pour les flux EDI legacy existants. Pour les nouveaux besoins, il convient d'utiliser OData V2 (lecture) ou RAP (écriture) sur une version récente ≥ S/4HANA 2021. Côté SAP, l'IDoc a été reclassifié en **niveau B** dans le cadre du Clean Core : il reste donc utilisable en l'absence d'une API OData standard ou d'un événement équivalent.

## 2. Structure — socle commun à tous les patterns

### 3 enregistrements fondamentaux

Identiques dans toutes les versions SAP depuis R/3.

| Enregistrement | Table SAP | Rôle |
|----------------|-----------|------|
| Control Record | EDIDC | En-tête : direction, partenaire, type de message, horodatage, numéro IDoc |
| Data Records | EDID4 | Corps : segments de données métier |
| Status Records | EDIDS | Historique : chaque changement d'état tracé avec timestamp |

## 3. Arbre de décision

### Q1 — L'IDoc est-il le bon connecteur ?

| Réponse | Décision |
|---------|----------|
| **Oui** — Flux EDI legacy existant avec partenaire externe | Maintenir le flux IDoc — ne pas recréer en OData |
| **Non** — Nouveau besoin d'intégration | OData V2 (lecture) ou RAP (écriture) — plus d'IDoc |

### Q2 — Quel volume et quelle temporalité ?

| Volume / Fréquence | Pattern | Connecteur | Annexe |
|---------------------|---------|------------|--------|
| < 10 000 IDoc/jour, quasi temps réel | PUSH\_ACK XML Fichier | XML Fichier → MFT GoAnywhere → Boomi iPass | A |
| > 10 000 IDoc/jour, batch planifié | PUSH\_ACK XML Fichier | XML Fichier → MFT GoAnywhere → Boomi iPass | A |
| Données de référence (article, tiers) | PUSH\_ACK ALE | Change Pointers → IDoc → ALE | B |
| Réception d'IDoc entrant | PUSH inbound | Port entrant → Function Module | C |

### Q3 — IDoc outbound ou inbound ?

| Direction | Déclencheur | Configuration |
|-----------|-------------|---------------|
| Outbound | Message Control (NAST), User Exit, ALE, job batch | WE20 + WE21 + BD64 |
| Inbound | Réception fichier ou tRFC | Port entrant + Process Code + WE20 |

## 4. Synthèse des patterns

| Pattern | Direction | Déclencheur | DICP standard | Connecteur Zone 2 | Annexe |
|---------|-----------|-------------|---------------|--------------------|--------|
| PUSH\_ACK NAST → Boomi | Outbound | Événement applicatif | D2-I2-C2-P2 | RFC (BOOMI) → tRFC → Boomi iPass | A |
| PUSH\_ACK NAST → fichier-cible | Outbound | Événement applicatif | D2-I2-C2-P2 | XML Fichier → MFT → Boomi → cible | A |
| PUSH\_ACK ALE Change Pointers | Outbound | Modification données référence | D2-I2-C2-P2 | RFC ou XML Fichier → Boomi iPass | B |
| PUSH\_ACK Inbound | Inbound | Réception partenaire EDI | D2-I2-C2-P2 | Boomi iPass → tRFC entrant ou XML → SAP | C |

### Classification DICP

Niveaux standard de départ — déduits de la nature asynchrone des flux IDoc. Réévaluer flux par flux selon la sensibilité des données. Référence : *2.2 - Classification des flux applicatifs selon les critères DICP.*

| Pattern | D | I | C | P | Tech / Transport | Mécanismes Zone 2 |
|---------|---|---|---|---|------------------|--------------------|
| P2 | D2 | I2 | C2 | P2 | RFC tRFC (BOOMI) ou Port XML Fichier → MFT GoAnywhere | SM58 · Correlation-ID = DOCNUM · Boomi Process Reporting |
| P2 | D2 | I2 | C2 | P2 | Change Pointers → IDoc → ALE (RFC ou XML Fichier) | Retry MFT/HIP · Monitoring MFT · Archivage BDCP |
| P2 | D2 | I2 | C2 | P2 | Port entrant (tRFC ou XML Fichier) → Process Code → FM | Surveillance statuts 51/68 · Rejeu BD87/WE19 · Idempotence |

> [!WARNING]
> Tous les patterns IDoc sont en D2 : mode asynchrone — SAP ne bloque pas, mais la reprise reste manuelle (BD87 / WE19). Monter à D3 si reprise < 24h exigée — implémenter alors un monitoring actif avec alerte automatique.

## 5. Trajectoire RISE

Les patterns A–C sont stables quelle que soit la version. Seule la technologie de transport sous-jacente évolue.

| Capacité | 1909 (actuel) | RISE (cible) |
|----------|---------------|--------------|
| IDoc outbound / inbound | Toléré — flux existants maintenus | Supporté mais pas recommandé pour nouveaux flux |
| ALE / Change Pointers | Fonctionnel | Maintenu — migration progressive vers Event Mesh |
| RFC tRFC → Boomi | Port RFC BOOMI → tRFC → Boomi iPass | Supporté — reconfigurer uniquement SM59 (URL Boomi) si changement infra |
| XML Fichier → MFT | Port XML Fichier → MFT GoAnywhere → Boomi iPass | Supporté sans modification — chemin SFTP/MFT à reconfigurer si changement infra |
| Monitoring | WE02 · WE05 · BD87 | HIP Boomi iPass Operations · dashboard unifié |
| Nouveaux flux EDI | Non recommandé — utiliser OData | SAP Business Accelerator Hub → API standards |

### Prérequis pour migrer sans friction

- Inventorier tous les flux IDoc actifs : WE05 + liste des Partner Profiles WE20
- Identifier les IDocs avec extensions Z — à re-mapper dans HIP Boomi iPass
- Aucun nouveau flux IDoc créé en 1909 — tout nouveau besoin passe par OData V2/RAP
- Archivage IDOC\_DATA en place — Migration Cockpit SAP ne prend pas les IDocs archivés

### Ce qu'on abandonne

- Nouveaux flux IDoc — aucun
- Port File plat (format propriétaire) — migrer progressivement vers Port XML File
- Port XML HTTP — déconseillé, ne pas activer

---

## Annexes techniques

*Flux · Configuration · Règles de production · DICP par pattern*

*Chaque annexe correspond à un pattern de l'arbre de décision.*

### Annexe A — PUSH\_ACK Outbound — Message Control (NAST) · D2-I2-C2-P2

#### Cas d'usage

SAP déclenche automatiquement un IDoc lors d'un événement applicatif (validation commande d'achat, création facture...). Deux transports possibles selon la cible.

#### Flux — chemin RFC (BOOMI)

SAP → Message Control (NAST) → IDoc (EDIDC/EDID4) → WE21 Port RFC transactionnel (BOOMI) → tRFC → Boomi iPass → partenaire EDI

#### Flux — chemin XML Fichier (TOPASE / WMS / MPS)

SAP → Message Control (NAST) → IDoc (EDIDC/EDID4) → WE21 Port XML Fichier → répertoire → MFT GoAnywhere (SFTP pickup) → Boomi iPass → cible

#### Comparatif des 2 chemins

| Critère | RFC tRFC (BOOMI) | XML Fichier → MFT |
|---------|------------------|--------------------|
| Cible | Boomi iPass direct | Systèmes fichier-cible (Topase, WMS, MPS) |
| Couplage | Faible — tRFC asynchrone · SM58 | Minimal — SAP ne connaît pas la cible · Mode Fichier 3.3 |
| Performance | Bonne — SAP ne bloque pas si Boomi est indisponible | Bonne — asynchrone, aucun impact dispatcher |
| Maintenance | Simple — SM58 · Boomi Process Reporting | Simple — XML lisible, mappable directement dans Boomi |
| RISE | Reconfigurer SM59 (URL Boomi) si changement infra | Reconfigurer chemin SFTP/MFT si changement infra |

#### Règles de production

- MEDIUM = 6 (EDI) — ne jamais utiliser MEDIUM = A (impression)
- Vérifier Partner Profile WE20 avant activation — un profil manquant bloque silencieusement l'envoi
- Correlation-ID = DOCNUM — propager dans les logs Zone 2
- Output Mode = Transfer IDoc Imm. par défaut — éviter Collect IDocs sauf volume élevé justifié

> [!WARNING]
> Un WE20 manquant ou mal configuré bloque l'envoi sans erreur visible.

> [!WARNING]
> **Collect IDocs (envoi regroupé) :** les IDocs s'accumulent silencieusement en WE02 jusqu'à l'exécution du job RSEOUT00. Si ce job rate, aucun IDoc ne part sans alerte visible — risque de D2 qui devient D1 en pratique. N'utiliser que si volume élevé justifié ET RSEOUT00 planifié avec alerte sur échec.

### Annexe B — PUSH\_ACK Outbound — Change Pointers (ALE Delta) · D2-I2-C2-P2

#### Cas d'usage

Distribution automatique des données de référence (articles, clients, fournisseurs) vers un système satellite quand l'objet est modifié dans SAP.

#### Flux

Modification objet SAP → Change Pointer (BDCP/BDCPS) → Job RBDMIDOC → IDoc (EDIDC/EDID4) → WE21 Port RFC ou XML Fichier → Zone 2 → système satellite

#### Activation (si pas encore fait)

- `BD61` — Activer Change Pointers globalement
- `BD50` — Activer par Message Type (MATMAS, DEBMAS, CREMAS...)

#### Règles de production

- Archiver régulièrement la table BDCP (SARA / objet IDOC\_DATA) — croissance rapide
- Planifier RBDMIDOC hors pics de charge SAP — peut générer des centaines d'IDocs en une exécution
- Correlation-ID = DOCNUM — propager dans les logs Zone 2

> [!TIP]
> Change Pointers > extraction par date : aucune modification manquée même si le job rate une exécution. Une extraction par date peut rater des modifications en cas de rollback système.

### Annexe C — PUSH\_ACK Inbound — réception d'IDoc partenaire · D2-I2-C2-P2

#### Cas d'usage

SAP reçoit un IDoc d'un partenaire externe (commande client EDI, avis d'expédition logisticien...) et le traite automatiquement.

#### Flux inbound

Partenaire → fichier EDI / tRFC → Port entrant SAP → IDoc stocké EDIDC/EDID4 (statut 50 = prêt) → Process Code → FM de traitement → Application SAP mise à jour → Statut IDoc : 53 = OK / 51 = erreur applicative / 68 = erreur syntaxe

#### Règles de production

- Surveiller statuts 51 et 68 — ne pas laisser s'accumuler
- Process Code inbound doit être idempotent — un IDoc peut être rejoué plusieurs fois (ex : timeout réseau)
- Correlation-ID = DOCNUM — propager dans les logs Zone 2

> [!TIP]
> BD87 pour rejeu en lot · WE19 pour test et rejeu unitaire avec modification du contenu.

---

## DICP — Implémentation Zone 1 et Zone 2

| Critère | Zone 1 — IDoc | Zone 2 — Complément |
|---------|---------------|---------------------|
| D — Disponibilité | Port asynchrone · Output Mode = Transfer IDoc Imm. (défaut) · Rejeu BD87/WE19 · Job Change Pointers planifié · Risque Collect IDocs : IDocs bloqués silencieusement si RSEOUT00 rate | Retry backoff HIP · Monitoring MFT · Archivage 30j |
| I — Intégrité | DOCNUM unique · Statuts EDIDS traçables · Idempotence Process Code | Checksum MD5/SHA256 sur fichier XML · Validation schéma Boomi |
| C — Confidentialité | Contrôle partenaire WE20 — pas de données sensibles en clair dans les segments | Chiffrement fichier XML en transit (SFTP/TLS MFT) |
| P — Preuve | DOCNUM + CREDAT/CRETIM en EDIDC · Historique complet EDIDS · Logs SM58 | Correlation-ID = DOCNUM · Logs centralisés · Rétention 30j minimum |

---

*Références : 2.2 - Classification des flux DICP · 3.3 - Spécification architecture flux · Annexe 4 - Exigences DICP · CDS comme connecteur d'intégration SAP*
