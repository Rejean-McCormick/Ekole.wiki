# Installer et explorer Ekole

> **Actualisation — 7 décembre 2026:** Les lots du 11 et du 23 novembre étendent l’aperçu enseignant synthétique et corrigent les contrôles inter-dépôts ; aucune admission scolaire réelle. Voir [Tandem et validation interdepots](Tandem-et-validation-interdepots). Les éléments datés ci-dessous restent des références historiques dans leur périmètre.

> **Mise à jour du 27 octobre 2026 — vérifiée sur le code du moteur.** Cette page remplace l'ancien lancement monolithique `LANCER_EKOLE_3_APPS.bat`. Celui-ci se trouve dans les sources historiques `legacy/` et **n'est pas le point d'entrée conseillé** pour l'architecture actuelle.

## Trois dépôts séparés

```text
C:\mycode\Ekole\
├── ekole\             # moteur neutre
├── ekole-quebec\      # corpus scolaire, 202 cours déclarés
└── ecole-pastorale\   # corpus pastoral, 12 trames / 3 parcours déclarés
```

Le code fourni ne contient que le moteur `ekole`; les nombres ci-dessus viennent de son `README.md` et exigent les deux dépôts de contenu pour être vérifiés. Ne pas recopier les corpus dans `ekole/`.

## Démarrer localement

**Recommandé :** depuis le dépôt de contenu souhaité, lancer `LANCER.bat` :

- Québec : `..\ekole-quebec\LANCER.bat` — accueil `http://127.0.0.1:8765/`, élève `/eleve/`, éditeur sur `http://127.0.0.1:8766/`.
- Pastorale : `..\ecole-pastorale\LANCER.bat` — accueil `http://127.0.0.1:8775/`, élève `/eleve/`, éditeur sur `http://127.0.0.1:8776/`.

**Moteur seul** (depuis la racine `ekole/`) :

```powershell
py -3 launcher.py --contenu none
```

**Vérifier explicitement un corpus** (sans démarrer les serveurs) :

```powershell
py -3 launcher.py --contenu ..\ekole-quebec --verifier
```

Pour charger un corpus, utiliser `--contenu CHEMIN`. Le mode `--contenu auto` refuse de choisir arbitrairement lorsque **les deux** dépôts de contenu sont présents.

## Sécurité de l'éditeur

Le moteur écoute uniquement sur **127.0.0.1**. L'URL privée de l'éditeur (`/open?key=...`) est affichée dans le terminal lors du lancement : ne pas la publier ni l'inscrire dans un guide public. L'édition est **désactivée par défaut** ; `--edition` l'active localement, avec sauvegardes adjacentes. Le serveur de développement ne convient pas à une exposition publique multiutilisateur.

## Aperçu Tandem/Orgo (expérimental, enseignant uniquement)

Le paramètre `--tandem-preview FICHIER` sert exclusivement à charger une projection **synthétique** de démonstration consultable en lecture seule depuis la session enseignante (route `/api/tandem/preview.json`). Il ne réalise aucune connexion Orgo authentifiée, aucune admission scolaire et aucun lancement de mission enfant. Voir `docs/TANDEM_EKOLE_ORGO_PREVIEW_P1.md`.

## Validation et sources

Depuis le dépôt moteur :

```powershell
py -3 -m unittest discover -s tests -v
```

**Sources analysées :** `README.md`, `launcher.py`, `contracts/content-pack.schema.json`, `docs/TANDEM_EKOLE_ORGO_PREVIEW_P1.md`. Les corpus frères, leurs lanceurs et les tests ne sont pas exécutés par cette mise à jour documentaire.
