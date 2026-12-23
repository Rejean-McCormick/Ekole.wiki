# Tandem et validation interdepots

<!-- koa-wiki-source-review-20261223:topic -->
> **Complément du 23 décembre 2026.** Les sources contiennent des outils de préparation de séance et de mission collaborative et une interface enseignant révisée. Kontexte décrit, Kompose compose, Akor propose la revue; Orgo possède le cycle des tâches et Konnaxion les projets/équipes/portfolios. Ékole garde les décisions pédagogiques. [État vérifié du snapshot — 23 décembre 2026](Etat-du-snapshot-2026-12-23).


## Résultat local V11 — 8 décembre 2026

Les validateurs propriétaires Kontexte, Kompose, Ékole, Akor et le planificateur Orgo ont été exécutés sur les 17 missions du snapshot. Sept missions (63 étapes) passent les contrôles de conception, l'intention P2 et la demande P3 Akor ; les dix autres (29 étapes) sont refusées à l'export car les trois garanties explicites de sécurité ne sont pas établies. Les sept plans Orgo sont `REVIEW_ONLY` avec un rapport Worlds **simulé**, sans admission ni publication ; Orgo_Worlds est absent des archives. Onze cas négatifs ont été refusés. Les suites Ékole ciblées projection, registre de preuves et gate de publication passent 22 tests. Il ne s'agit ni d'une évaluation scolaire ni d'une exécution navigateur. La validation de forme P1 permet cinq états d'affichage ; elle ne vérifie pas l'état initial, contrôle supplémentaire assuré par Kompose/Akor. Voir [Architecture sémantique](Architecture-semantique).

**État du snapshot au 7 décembre 2026.** Les lots du 11 et du 23 novembre étendent l’aperçu enseignant synthétique et corrigent les contrôles inter-dépôts ; aucune admission scolaire réelle.

## Aperçu enseignant
Le portail accepte de 1 à 50 tâches conformes au contrat fermé P1 ; il n’est plus limité aux 11 tâches de `fete-sorciere`. `/api/tandem/preview.json` reste réservé à l’éditeur autorisé. Aucun compte élève, World, séance ou droit de libérer un indice n’est créé par cet aperçu.

## Preuves locales rapportées
Le vérificateur en lecture seule a rapproché 17 missions (92 étapes), 38 rôles Kolor, 17 fixtures Orgo et sept intentions Orgo_Worlds conformes. Dix missions historiques ne satisfont pas encore toutes les gardes ; les 52 nouvelles étapes n’ont pas de `curriculum_ids`. Le catalogue `ekole.personnages/4` contient 3 040 ressources suivies et 304 illustrations libres ; le chiffre historique de 608 n’est plus la référence publique.

```powershell
python tools/verifier_ecosysteme_tandem.py
node --test tests/test_tandem_teacher_ui.cjs
python -m unittest discover -s tests -v
```

Les dépôts frères manquants rendent les campagnes concernées incomplètes. Ne pas remplacer `qc-pri-ma-006` par `qc-pri-ma-008` sans décision pédagogique. Orgo reste l’autorité opérationnelle ; la validation pédagogique, les permissions réelles et le journal scolaire restent des gates distincts.

## Sources du dépôt

- `docs/LOT_COORDONNE_TANDEM_2026_11_11.md`
- `docs/VALIDATION_LOT4_INTERDEPOTS_2026-11-23.md`
- `tools/verifier_ecosysteme_tandem.py`

Les résultats ci-dessus sont les preuves historiques des propriétaires. Voir le contrôle V11 ci-dessous pour les nouvelles exécutions.
