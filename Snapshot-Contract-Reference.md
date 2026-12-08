# Contrats présents dans le snapshot

**Snapshot / référence : 2026-12-07.** Aperçu synthétique local et contrats de contenu ; aucune admission scolaire réelle.

Inventaire statique des descripteurs, pas un validateur. Les contraintes imbriquées et références doivent être résolues dans les fichiers originaux.

[Page de référence](Architecture-semantique) · [Home](Home)

## `contracts/ekole-tandem-teacher-preview.schema.json`

SHA-256: `10b382fe6df985b80ac1eeaac1178b615357b99cff054d1be075ecdcd6cede3b`

- `$id`: `"https://example.invalid/ekole/tandem-teacher-preview/1.0"`
- `title`: `"Ekole local synthetic teacher preview - not an Orgo API or IK profile"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="ekole.tandem-teacher-preview/1.0" |
| `mode` | yes | const="synthetic" |
| `authority` | yes | const="orgo" |
| `tenant_id` | yes | type="string"; format="uuid" |
| `world_id` | yes | type="string"; format="uuid" |
| `world_release_id` | yes | type="string"; format="uuid" |
| `scenario_ref` | yes | type="string"; pattern="^[A-Za-z0-9][A-Za-z0-9_-]{1,63}$" |
| `workflow_ref` | yes | type="string"; pattern="^[A-Za-z0-9][A-Za-z0-9_-]{1,63}$" |
| `tasks` | yes | type="array"; minItems=1; maxItems=50; items: type="object" |

## `contracts/content-pack.schema.json`

SHA-256: `276f6826573dc6187f522718a672c7d82cd245bb8e04f415059b54b857a04010`

- `title`: `"Ekole - paquet pédagogique indépendant"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `format` | yes | const="ekole.content-pack/0.1" |
| `id` | yes | type="string"; pattern="^[A-Za-z0-9_-]{1,80}$" |
| `nom` | yes | type="string"; minLength=1 |
| `description` | no | type="string" |
| `langue` | no | type="string" |
| `statut` | no | type="string" |
| `cours` | yes | type="array"; items: type="object" |
| `parcours` | yes | type="array"; items: type="object" |
| `parcours_mis_en_avant` | no | type="string" |
| `cours_a_decouvrir` | no | type="array"; items: type="string" |
| `personnages` | no | type="string"; pattern="^[A-Za-z0-9_-]+/catalogue\\.json$" |
| `personnages_compagnons_actifs` | no | type="boolean" |
