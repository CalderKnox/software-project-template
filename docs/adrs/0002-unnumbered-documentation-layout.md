# 0002. Unnumbered documentation layout

- **Status:** accepted
- **Date:** 2026-11-30
- **Deciders:** template maintainers

## Context

ADR 0001 chose a numbered layout for `docs/`: `00-rfcs/` through
`08-archive/`, with numbered design subdirectories. Numeric prefixes sort the
tree by lifecycle, but they also couple directory names to link text, CI
order, and the structure checker. Renaming one section then invalidates the
checker, the section indexes, and every cross-link that names the path.

The repository is migrating to unnumbered directory names: `rfcs/`, `adrs/`,
`design/`, `api/`, `playbooks/`, `runbooks/`, `guides/`, `reference/`, and
`archive/`. Section order now comes from the `docs/README.md` table, not from
a numeric prefix. The same change removes numeric prefixes from `tests/`.

## Decision

Adopt unnumbered directory names under `docs/` and `tests/`. Keep section
order in the `docs/README.md` and `tests/README.md` tables. Update
`scripts/docs-check.sh`, the section indexes, `AGENTS.md`, `ADOPTING.md`, and
the CI comment in the same change. Do not rewrite ADR 0001 or existing
changelog history; record this decision here and in the changelog.

## Consequences

- Links and CI configuration no longer depend on numeric prefixes.
- Section order is the documented table order, not a filename sort.
- `scripts/docs-check.sh` must name the unnumbered paths and the new
  cross-link targets.
- A section rename now requires a repository-wide search for the old path.
- ADR 0001 remains the historical record of the numbered layout.
