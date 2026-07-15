# CHANGELOG — `rasa.domain.physics`

Reverse-chronological. Each entry is a version bump.

---

## 0.1.0 — INITIAL (2026-07-14)

First scaffold. The **general-physics umbrella** domain — the knowledge
domain over the physics family (`domain.ncg` rigorous substrate,
`module.flavor` capability, `domain.alignment` interpretive framework).

### Ships

- **Structural knowledge shape** (the `domain.alignment` pattern):
  `content/PHILOSOPHY.md`, `content/framework/` (concept files),
  `content/vocabulary.md` — all **titled scaffolds** for the author to
  fill. Domain-authoring baggage from the `domain-core` fork
  (codify/handoff/new-skill/onboard/resume/update-docs, `rules/`,
  `agents/`, `templates/`, `SHAPE.md`) stripped.
- Inherited Element-mechanics skills: `/sync`, `/promote`, `/whoami`.
- **`calculations/`** — the repo-root lab notebook, adopted from
  `rasa.module.calculations` (contract + `TEMPLATE.md` +
  `requirements.txt`).

### Shape + wiring

- `kind: domain`, `shape_pattern: structural`,
  `capabilities: [physics.philosophy, physics.framework, physics.vocabulary]`.
- `requires.elements[] → rasa.module.calculations >=0.1.0`.
- `contract_version: 1.3.0` (fleet convention — declares the last
  published contract; authored to the current v1.4.0 rules).
- Public.

### Not yet

The subject content (physics concepts, tenets, vocabulary) is authored
by hand — this release is the validated shell + structure only.
