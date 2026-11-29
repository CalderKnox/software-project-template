# Documentation

Start here. This directory holds everything beyond the README: proposals,
decisions, design, reference, and operational material.

## Contents

The table lists directories in lifecycle order, from proposing a change to
operating the built system:

| Directory                      | Purpose                                            |
| ------------------------------ | -------------------------------------------------- |
| [rfcs/](rfcs/)           | Proposals for significant changes, open for review |
| [adrs/](adrs/)           | Architecture decision records (ADRs)               |
| [design/](design/)       | System design: components, diagrams, data flows    |
| [api/](api/)             | API contracts and schema reference                 |
| [playbooks/](playbooks/) | How-to guides for recurring engineering tasks      |
| [runbooks/](runbooks/)   | Operational procedures: deploy, monitor, respond   |
| [guides/](guides/)       | Developer, user, and tutorial guides               |
| [reference/](reference/) | Reference material: glossary, configuration        |
| [archive/](archive/)     | Superseded and historical documents                |

Each directory that holds documents has a `README.md` describing what belongs
there. Templates are directory-specific. They use ATX headings, ISO
dates, and lowercase status words. Doc scaffolds use `{like this}`
placeholders.

## Conventions

- One topic per file, named in kebab-case with a `.md` extension. RFCs
  and ADRs use `NNNN-<slug>.md` numbering.
- Keep the metadata block immediately below the title. Use ISO dates
  (`YYYY-MM-DD`), lowercase lifecycle statuses, and links rather than copied
  text.
- `README.md` indexes section and subsection directories. GitHub renders it
  automatically when a reader opens the directory. `_template.md` files are
  scaffolds, not documents.
- Prefer linking from prose over duplicating content.

## Document quality

[`scripts/docs-check.sh`](../scripts/docs-check.sh) checks this tree.
`docs/README.md` is required. `docs/_template.md` must not exist. Each
immediate child of `docs/` needs a `README.md`. Index-only sections
`design/` and `guides/` must not contain `_template.md` or any other
file beside `README.md`. Every other section must contain `_template.md`.

Each subsection (`docs/<section>/<subsection>/`) needs both
`README.md` and `_template.md`. Directories deeper than that need neither
`README.md` nor `_template.md`.

CI also runs Markdown linting with the repository's
[.markdownlint.yaml](../.markdownlint.yaml) configuration.

## ADRs versus design decisions

These are complementary records with different levels of authority:

| Use | `adrs/` | `design/decision/` |
| --- | --- | --- |
| Scope | Cross-cutting, hard to reverse, or a durable compatibility, security, or operational commitment | Component-local implementation trade-off |
| Authority | Durable project decision with named deciders | Working design note that the design/code author owns |
| Change policy | Append a superseding ADR. Do not rewrite history | Update the note as the design evolves, keeping a short history |
| Required context | Alternatives, consequences, and governance rationale | Constraints, chosen option, and implementation impact |
| Relationship | Design docs may link to the ADR | Link to the governing ADR when one exists |

If a design note gains cross-cutting impact, security/compliance weight, or a
long-lived compatibility promise, promote it to an ADR. In that case, leave a
link in the original note. An ADR should not be used for a transient choice
that is only relevant to one module.

## ADR example

Copy [adrs/_template.md](adrs/_template.md). Replace every
placeholder. See
[adrs/0001-documentation-layout.md](adrs/0001-documentation-layout.md)
for a completed ADR.

## Where does my document go?

| You want to...                                       | Put it in                     |
| ---------------------------------------------------- | ----------------------------- |
| Propose a significant change before building it      | `rfcs/`                    |
| Record a cross-cutting, hard-to-reverse, or durable commitment | `adrs/`          |
| Record a component-local implementation trade-off    | `design/decision/`     |
| Describe how the system works                        | `design/architecture/`  |
| Define an interface, schema, or API contract       | `api/`                     |
| Explain a recurring engineering task step by step    | `playbooks/`               |
| Document how to operate the system in production     | `runbooks/`                |
| Onboard a contributor or explain team workflow       | `guides/developer-guides/` |
| Teach a guided lesson                                | `guides/tutorials/`        |
| Explain a task to a user of the software            | `guides/user-guides/`      |
| Find terms, configuration, or environment details | `reference/`               |
| Find superseded or retired documents                 | `archive/`                 |
