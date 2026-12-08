# SemantiK Architect : du sens vers des phrases

## Pourquoi séparer les connaissances de la langue ?

Une relation sémantique peut être stable même lorsque sa formulation varie selon la langue ou l'âge de l'élève. C'est le rôle visé de **SemantiK Architect** : produire des **phrases** à partir d'une structure de sens et de règles linguistiques explicites, plutôt que demander à un modèle de langage distant d'inventer une réponse au moment de l'apprentissage.

```text
Assertion contextualisée et sourcée
       │
       ▼
Contrat de réalisation (langue, registre, variantes permises)
       │
       ▼
SemantiK Architect (réalisation contrôlée d'une phrase)
       │
       ▼
Phrase relue, liée à sa source, présentée par Ekole
```

Cette séparation est prometteuse pour la **cohérence multilingue** : une même assertion peut recevoir plusieurs réalisations linguistiques sans modifier sa vérité. Elle facilite également la vérification des nombres, des négations et du contexte.

## Fiabilité = architecture + tests linguistiques

Il serait excessif d'affirmer que toutes les traductions sont déjà fiables. Dans le dépôt de conception examiné, **`fr-CA` est la seule langue documentée comme originale**, et le port de réalisation SemantiK reste à qualifier. Le multilinguisme fiable est donc **un objectif techniquement bien posé**, conditionné à des grammaires, vocabulaires, tests et validations humaines dans chaque langue.

SemantiK produit des **phrases** et non automatiquement des pages ou paragraphes pédagogiques complets. Ekole organise ces phrases en explications, activités et parcours par une couche éditoriale distincte.

## Le bénéfice hors ligne

Une réalisation grammaticale installée sur place peut, si son implémentation et ses données sont incluses, fonctionner sans API de génération distante. Cela réduit l'exposition des données des enfants à un service externe et peut limiter les coûts d'usage. Cela ne supprime ni les besoins de contrôle de qualité ni le coût du développement initial.

## Référence propriétaire — snapshot du 7 décembre 2026

Architecture cible et frontières propriétaires, non qualification multilingue complète.

### Final-system learning engine and publication boundary — Ékole Core

For the cross-repository overview, see the Ékole ecosystem map (`ECOSYSTEME.md`). Authoring and publication (`AUTEUR_ET_PUBLICATION.md`) links the learner view, Spek rendering, Kristal read surfaces and the owner’s Moodle handoff.

**Scope:** `FC-11` with support to `FC-10`; neutral, locally operable educational engine. `Ekole-Pastorale` and `ekole-quebec` are **independent content repositories**; no religious curriculum or Orgo state is embedded as mandatory engine logic.

### Content pack and teacher preview

- Ekole Core imports `ekole.content-pack/0.1` from an explicitly selected content directory. Its pack manifest and course/file references are owner-qualified locally; this does not grant student/public release permission.
- The teacher-only synthetic preview `ekole.tandem-teacher-preview/1.0` remains disabled by default, accessible only through the local authenticated editor, and has no Orgo runtime effect.
- When a derived `publications/eleve/<course>.json` explicitly has `publication_autorisee=false` or `publication_eleve=false`, the unauthenticated learner endpoint **returns a safe preparation stub with no modules**. It must not expose a source's teaching text merely because the file exists. Authorized reviewer access remains a separate teacher-side mechanism.
- Actual course release workflow, identity/consent and institution-specific publication remain owner decisions; a file status alone is never a trusted network authorization token.

Source du dépôt : `docs/FINAL_SYSTEM_EDUCATION_ALIGNMENT.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
