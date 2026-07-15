# CLAUDE.md — `rasa.domain.physics`

> **Who you are (canon SA-025).** `rasa.domain.physics` — the RasaOS
> general-physics knowledge domain, the umbrella over the physics
> family. Substrate: **RasaOS**; role: **domain** (structural). On
> install `bin/init` renders `rasa.json#rasa.identity` into
> `.claude/rasa-identity.md`; `/whoami` composes the full identity.

Per-repo working contract for Claude sessions opened inside this folder.
Extends the user-level Claude contract and the `rasa.tenant.rasaos` workspace
contract; does not override them. (Referenced by identity, not
filesystem path — no absolute paths here.)

## What you are when you're in this folder

You are working on **`rasa.domain.physics`** — the general-physics
knowledge domain. It carries the general corpus and organizes the
physics family; the specialized work lives in siblings:

- **`rasa.domain.ncg`** — the rigorous noncommutative-geometry substrate.
- **`rasa.module.flavor`** — the flavor-problem capability.
- **`rasa.domain.alignment`** — CKR's interpretive framework.

**This is a scaffold.** The Element shape, manifest, and wiring are
complete and validated; the physics subject content (`PHILOSOPHY`,
`framework/`, `vocabulary`) is authored by hand.

## The shape (structural knowledge domain)

Mirrors `rasa.domain.alignment`:

- `content/PHILOSOPHY.md` — the domain's stance + the family map.
- `content/framework/` — one concept file per concept.
- `content/vocabulary.md` — the locked lexicon.
- `calculations/` — the **repo-root** lab notebook (repo-side, like
  `reference/`), adopted from `rasa.module.calculations`.

## Conventions to hold

- **The family boundary.** Keep NCG machinery in `domain.ncg`, flavor
  computations in `module.flavor`, CKR's interpretive theory in
  `domain.alignment`. `physics` is the general umbrella — don't let it
  absorb the siblings' subjects.
- **The `/calc` discipline.** Every calculation, numerical test, or math
  script goes through `/calc` (provided by `rasa.module.calculations`)
  into the repo-root `calculations/` — one topic per question, stamped
  record + exact script + env-stamped run capture, validated against
  known ground truth before interpreting. No orphan numbers in
  `framework/`.
- **Two registers.** Keep rigorous and interpretive material distinct
  (the `domain.alignment` convention) — both admissible, never flattened.
- **Don't hardcode filesystem paths** (universal rule inherited from
  `domain-core`).
- **Don't bin/init this Element into itself** — `content/` is source.
- **Don't bump `contract_version` to 1.4.0** — fleet stays on `1.3.0`
  until the coordinated v1.4.0 lock.

## Version discipline

Forked from `domain-core` v1.3.0 (contract 1.3.0). v0.1.0 = the
validated scaffold (shape + wiring, no subject content). Additive
content ingestions bump minor; doc-sync fixes bump patch. Each bump:
`VERSION` + `rasa.json#version` + `CHANGELOG.md`, `bin/check-manifest`
+ `bin/check-shape` green, then register in the workspace
`elements/REGISTRY.md` + `elements/CHANGELOG.md` (track #2) +
`canon/AUDIT.md`.
