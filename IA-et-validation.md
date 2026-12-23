# IA, qualité, provenance et revue pédagogique

<!-- koa-wiki-source-review-20261223:topic -->
> **Complément du 23 décembre 2026.** Une tâche terminée n’est pas une maîtrise scolaire; la provenance de l’observation, les critères et la validation humaine restent nécessaires. Aucune admission d’élève ni publication automatique n’est déduite. [État vérifié du snapshot — 23 décembre 2026](Etat-du-snapshot-2026-12-23).


## Évaluation et preuve locale ne sont pas la publication

Le registre `tandem/portfolio_ledger.py` distingue attribution, observation, revue enseignant et candidats au portfolio. Une répétition identique de `event_ref` est idempotente ; une réutilisation avec un contenu différent est refusée. Le rapport conserve `maitrise_automatique: false` et l’export des candidats conserve `publication_authorized: false` et `konnaxion_portfolio_written: false`. Les 22 tests ciblés V11 (projection, registre, gate de publication) passent ; aucune autorité scolaire réelle n’est déduite. Voir [Tandem et validation interdepots](Tandem-et-validation-interdepots).

## Preuves locales et publication : comportement du journal Tandem

Le journal local `tandem/portfolio_ledger.py` sépare `preuve`, `revue` et `portfolio_candidates`. Une preuve lie références d’événement, séance, élève, tâche et source, niveau d’assistance et observation (800 caractères au maximum). Le contenu est haché : rejouer le même événement avec le même contenu retourne `False` sans duplication ; réutiliser l'identifiant avec un contenu différent déclenche une erreur. Le hash n’est pas une authentification de l’émetteur.

La revue est un enregistrement séparé avec décision, réviseur et objectif facultatif. `portfolio_candidates` sélectionne la dernière décision `validee` par événement, renvoie des références et non la copie du dossier complet, et force `scope=private_teacher_review_only`, `publication_authorized=false` et `konnaxion_portfolio_written=false`. Une seconde décision explicite est nécessaire pour publier. Ces garde-fous locaux ne remplacent ni l’identité scolaire, ni les reçus authentifiés, ni une validation pédagogique. Voir [Architecture semantique](Architecture-semantique).

### Repères dans le snapshot (lecture statique)

- `tandem/portfolio_ledger.py` — `connect`, `session`, `attribuer`, `preuve`
- `tests/test_portfolio_ledger.py` — `EvidenceLedgerTest`

Documentation propriétaire: `docs/architecture-collaborative/11_LOT_CODE_MULTICANAL_2026_11_11.md`. Les fichiers de test sont des références présentes, non des tests réexécutés.

Ekole explore une méthode de **production assistée par IA** : proposition d'objectifs, rédaction de notions, scénarisation des explications, génération de questions et suggestions d'activités. La méthode expérimentale et beaucoup de contenus ont été conçus avec l'aide de l'IA, **sans constituer une pédagogie officiellement validée**.

## Le point crucial : produire n'est pas approuver

Un texte peut être fluide, convaincant et pourtant faux ou trop difficile. Une activité peut fonctionner techniquement tout en évaluant une compétence différente de celle annoncée. Le contrôle doit donc distinguer :

- **validité logicielle** : fichiers lisibles, références résolues, réponses déterministes;
- **exactitude du contenu** : source, contexte, ambiguïtés, anachronismes;
- **adéquation pédagogique** : niveau, progression, formulation, rétroaction;
- **droits, sécurité et accessibilité** : médias autorisés, protection de l'enfant, adaptations nécessaires.

## Provenance et historique

Les assertions importantes doivent conserver des références, leur période et leur statut. Dans un Kristal de société, une **norme déclarée**, une **pratique décrite** et un **événement attesté** doivent être séparés. Une information absente n'est pas automatiquement fausse.

Les contenus touchant des Premières Nations et les Inuit nécessitent une attention particulière : **les nations ne forment pas un groupe homogène**, les sources coloniales ont une perspective, et certains savoirs ne sont pas librement publiables sans accords appropriés.

## Qui valide ?

Un outil automatique peut confirmer l'intégrité et certaines réponses d'exercices. Il ne peut remplacer à lui seul des enseignants, historiens, linguistes, personnes responsables de l'accessibilité ou représentants des communautés concernées. Les **202 cours ne sont pas certifiés dans leur ensemble**. Les traductions et l'efficacité en classe demandent des essais documentés.
