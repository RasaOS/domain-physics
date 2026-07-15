# Rasa · Domain · Physics

**Canonical name:** `rasa.domain.physics`
**Repo / folder:** `domain-physics`
**Kind:** `domain` (canon Spec §6) · **shape:** structural
**Contract:** Element Contract v1.3.0
**Version:** 0.1.0 (initial scaffold)
**Status:** Scaffold — canon-shaped shell + structure; subject content authored by hand.

## What this is

The **general-physics umbrella** for RasaOS — the knowledge domain over
the physics family. It carries the general corpus; the specialized work
lives in siblings:

| Element | Kind | Role in the family |
|---|---|---|
| `rasa.domain.physics` | domain | **This** — the general-physics umbrella. |
| `rasa.domain.ncg` | domain | The rigorous **noncommutative-geometry** substrate (spectral triples, NCG–SM). |
| `rasa.module.flavor` | module | The **flavor-problem** capability (Yukawa / flavor-mixing), mounted where needed. |
| `rasa.domain.alignment` | domain | CKR's **interpretive** crystalline-substrate framework. |

## Shape

A **structural knowledge domain** (the `domain.alignment` pattern):

| Path | What |
|---|---|
| `content/PHILOSOPHY.md` | The domain's stance + how the family is organized. |
| `content/framework/` | The cumulative concept files (one per concept). |
| `content/vocabulary.md` | The locked lexicon. |
| `content/skills/{sync,promote,whoami}/` | Inherited Element-mechanics. |
| `calculations/` | **Repo-root lab notebook** (adopted from `rasa.module.calculations`) — every quoted number traces to a `/calc` topic. |

## Dependencies

- **`rasa.module.calculations`** (`requires.elements[]`) — the `/calc`
  discipline; the repo-root `calculations/` was seeded from its scaffold.

## Status: scaffold

`PHILOSOPHY`, `framework/`, and `vocabulary` are **titled placeholders**
for the author to fill (see each file's scaffold note). The Element
shape, manifest, and wiring are complete and validated; the physics
knowledge is authored by hand.

## See also

- Canon Spec §6 — the `domain` kind.
- `content/README.md` — what installs where.
- `elements/REGISTRY.md` — this Element's registry row.
