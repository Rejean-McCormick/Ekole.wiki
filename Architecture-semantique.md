# Architecture sémantique d'Ekole

<!-- koa-wiki-source-review-20261223:topic -->
> **Complément du 23 décembre 2026.** Le moteur résout les variantes de thèmes sur les slots déclarés; les packs Québec et Pastorale restent propriétaires des cours et des autorisations. Le Pack 009 est candidat, non une validation réelle du rendu. [État vérifié du snapshot — 23 décembre 2026](Etat-du-snapshot-2026-12-23).


## Architecture collaborative : du scénario à la preuve d’apprentissage

Le lot multicanal du 11 novembre est une implémentation partielle testable. Il sépare trois circuits, qui ne doivent pas devenir un seul état partagé.

| Circuit | Propriétaire | Produit ou projection |
|---|---|---|
| Conception | Kontexte / Kompose | Mission versionnée, cartes, suggestions pseudonymisées de rôles |
| Exécution | Orgo / Orgo_Worlds | Case, Task, WorldRelease, transitions et affectations autorisées |
| Apprentissage | Ékole / enseignant | Activités, journal local de preuves, revue, portfolio candidat |
| Collaboration | Konnaxion | Projet, équipe, messages, ressources ; projection des tâches Orgo en lecture seule dans le pilote |
| Présentation | Kor / Kamel / Web | Vue autorisée ou support imprimé ; jamais une nouvelle autorité |

La préparation locale peut produire `plan-enseignant.json`, `cartes.json` et `cartes-impression.html`. Le fichier de participants est pseudonymisé. Un QR informatif n'ouvre aucun droit. Le journal SQLite local et le portfolio candidat ne constituent ni un bulletin homologué ni une publication. Une `Task` terminée ne vaut pas maîtrise.

Avant un pilote avec élèves : sessions et Worlds autorisés, admission runtime Orgo, événements de preuve authentifiés, revue enseignante, qualification de la confidentialité et de la modération. Les étapes locales ne prouvent aucune de ces conditions. Voir [Tandem et validation interdepots](Tandem-et-validation-interdepots).

### Repères dans le snapshot (lecture statique)

- `tandem/projection.py` — `PreviewError`, `validate_synthetic_preview`, `load_synthetic_preview`
- `tandem/portfolio_ledger.py` — `connect`, `session`, `attribuer`, `preuve`
- `tools/preparer_mission_collaborative.py` — `prepare`, `main`
- `tests/test_portfolio_ledger.py` — `EvidenceLedgerTest`
- `tests/test_tandem_projection.py` — `ProjectionTests`

Documentation propriétaire: `docs/architecture-collaborative/01_CARTOGRAPHIE_ET_AUTORITES.md`, `docs/architecture-collaborative/11_LOT_CODE_MULTICANAL_2026_11_11.md`. Les fichiers de test sont des références présentes, non des tests réexécutés.

## Référence des contrats

[Contrats présents dans le snapshot](Snapshot-Contract-Reference). Aperçu synthétique local et contrats de contenu ; aucune admission scolaire réelle.

**Sources du snapshot :** `contracts/ekole-tandem-teacher-preview.schema.json`, `contracts/content-pack.schema.json`.


> **Actualisation — 7 décembre 2026:** Les lots du 11 et du 23 novembre étendent l’aperçu enseignant synthétique et corrigent les contrôles inter-dépôts ; aucune admission scolaire réelle. Voir [Tandem et validation interdepots](Tandem-et-validation-interdepots). Les éléments datés ci-dessous restent des références historiques dans leur périmètre.

## L'idée : séparer les faits, les explications et les applications

Ekole cherche à **séparer ce qui est connu de la manière dont on l'enseigne**. La source de vérité d'un domaine est son Kristal; le cours, l'interface et l'exercice sont des vues qui l'utilisent sous des contrats explicites.

```text
Kristals autonomes (domaines : sociétés, sciences, temps, etc.)
      │ notions, assertions sourcées, relations, périodes
      ├──────────────────────────┐
      ▼                          ▼
Kristals de cours          Navigation Konstellation
      │ objectifs                 │ graphe de découverte
      ▼                           │
Projection pédagogique ───────────┘
      ├── Présentation Élève + ressources visuelles
      ├── Réalisation linguistique SemantiK (intégration progressive)
      ├── Exercices MiniLab avec réponses déterministes
      └── Outils de revue et de publication Enseignant/Core
```

## Un Kristal n'est pas un cours

Un **Kristal** peut porter des classes, des événements, des rôles, des tâches, des ressources, des perspectives, des assertions ou des règles. Par exemple, `societes-autochtones-quebec` peut servir indépendamment du cours `qc-pri-us-009`. Le cours référence une **sélection contextualisée** plutôt que de devenir propriétaire de l'encyclopédie.

Les modèles peuvent être polymorphes : graphe, événement, état, contrat, contenu éducatif. Le projet n'impose donc pas un schéma scolaire unique aux connaissances du monde.

## Relations d'abord, mais relations typées

Une relation **historique** (« échange avec »), une relation **conceptuelle** (« partie de »), une relation **de provenance** (« attesté par ») et une relation **pédagogique** (« nécessite de comprendre ») n'ont pas le même sens. L'absence d'une assertion n'établit pas sa fausseté.

Chaque assertion sensible devrait conserver au minimum : identifiant stable, contexte temporel, auteur ou perspective, provenance, statut de revue et restrictions éventuelles.

## Projection plutôt que duplication

Ekole peut composer des vues statiques d'un contenu déjà préparé. La source canonique reste dans le Kristal. Une projection élève **ne doit pas divulguer** les banques de corrigés, les sources de travail confidentielles ni les ressources non autorisées.

Le chemin vers des [standards RDF/JSON-LD](Web-semantique-et-standards.md) est une **perspective d'interopérabilité**, pas une certification que l'ensemble des Kristals est déjà une base RDF native.
