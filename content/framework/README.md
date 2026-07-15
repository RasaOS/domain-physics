# framework/ — the concept files

> **Scaffold — author fills this.** `framework/` holds the cumulative
> concept files that carry the physics corpus: one file per concept
> (mechanics, fields, symmetry, …), each with a short frontmatter
> (`sources:`, register) and the distilled content. This mirrors the
> `rasa.domain.alignment` `framework/` convention.

## Convention

- **One concept per file**, kebab-case (`gauge-symmetry.md`,
  `field-quantization.md`).
- Each file states its **register** (rigorous vs interpretive) and lists
  the `sources:` it draws from.
- Add a new file only when it opens a genuinely new concept; deepen an
  existing file when new material extends one already here.
- Numbers/equations that come out of scripted work go through `/calc`
  (the repo-root `calculations/` lab notebook) first — no orphan numbers
  in the framework.

## Index

TODO: table of concept files as they land (file · concept · register).
