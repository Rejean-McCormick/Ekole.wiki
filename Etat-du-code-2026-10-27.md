# État vérifié du code — 27 octobre 2026

> **Périmètre :** instantané local du code du 27 octobre 2026, comparé aux pages du wiki collectées. Les tests n’ont pas été réexécutés et aucun GitHub Wiki distant n’a été vérifié.

## Organisation vérifiée

Le dépôt `ekole` contient le moteur Python 3.10+ sans dépendances tierces; `ekole-quebec` et `ecole-pastorale` sont des dépôts de contenu *frères*, non inclus dans l'instantané de code du moteur. Le chargeur `launcher.py` attend un chemin de corpus explicite via `--contenu`, ou `none` pour le seul moteur; il refuse `auto` si les deux corpus sont présents.

## Accès et sécurité

Les ports par défaut du moteur sont 8765 (public apprenant) et 8766 (éditeur local) sur **127.0.0.1**. L'éditeur exige le lien de session privé affiché dans la console et est en lecture seule, sauf `--edition`. Les lanceurs de corpus recommandés dans le README configurent des ports distincts pour la déclinaison pastorale (8775/8776).

## Tandem P1 : non opérationnel

Le paramètre `--tandem-preview` charge une projection synthétique d'enseignant; la route `/api/tandem/preview.json` est réservée à la session enseignante. Il ne connecte pas l'API Orgo, n'identifie pas d'enfant, n'admet pas de tâche réelle et ne certifie aucune preuve scolaire. Le code est prévu pour la démonstration locale seulement.

## Références source

`README.md`, `launcher.py`, `missions_demo.py`, `contracts/content-pack.schema.json`, `docs/TANDEM_EKOLE_ORGO_PREVIEW_P1.md`, `tests/test_tandem_projection.py`.
