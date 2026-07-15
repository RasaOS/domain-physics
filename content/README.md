# content/ — what `rasa.domain.physics` ships

A **structural knowledge domain** (the `domain.alignment` shape): the
subject lives in `PHILOSOPHY` + `framework/` + `vocabulary`, plus the
inherited Element-mechanics skills. Zero toolkit clutter.

| Path | Installs to | What it is |
|---|---|---|
| `PHILOSOPHY.md` | `.claude/physics/PHILOSOPHY.md` | The domain's stance + how the physics family is organized. |
| `framework/` | `.claude/physics/framework/` | The cumulative concept files (one per concept). |
| `vocabulary.md` | `.claude/physics/vocabulary.md` | The locked lexicon (+ mainstream counterparts). |
| `skills/{sync,promote,whoami}/` | `.claude/skills/…` | Inherited Element-mechanics (SA-024/025). |
| `skills/README.md` | `.claude/skills/README.md` | Skill-folder conventions. |

## Not in `content/`

- **`calculations/`** lives at the **repo root** (repo-side, like
  `reference/`) — the lab notebook, adopted from
  `rasa.module.calculations`. Every quoted number traces to a topic
  there via `/calc`.

This is a **scaffold** — `PHILOSOPHY`, `framework/`, and `vocabulary`
are titled placeholders for the author to fill. See each file's
scaffold note.
