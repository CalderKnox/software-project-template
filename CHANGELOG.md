# Changelog

When copying this template, replace everything under Unreleased with the new project's history.

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- Restored template scaffolds for optional design areas and test layers: `docs/design/{api,data,operation,security,workflow}` with indexes and templates, and `tests/{acceptance,api,system}` with placeholders.
- Migrated the documentation and test directory layout from numeric prefixes (`00-rfcs` through `08-archive`) to unnumbered names (`rfcs`, `adrs`, `design`, `api`, `playbooks`, `runbooks`, `guides`, `reference`, `archive`, and `unit`, `integration`, `regression` in `tests/`). Updated `scripts/docs-check.sh`, the section indexes, `AGENTS.md`, `ADOPTING.md`, and the CI comment to match. See ADR 0002.
- `.gitignore` now targets entries named `.db` and `.sqlite` at any depth instead of every `.db` file.
- The editor ignore section no longer excludes `.orca`, `.omc`, or files named `.pi`; `.pi/` directories remain covered by the local agent-state section.
- The JetBrains IDE ignore rule now uses an explicit recursive pattern.
- The adoption check skips `ADOPTING.md` and gitignored files, and it fails on leftover template sentences: the README description, setup TODOs, the changelog adoption line, and any remaining `ADOPTING.md` reference. Command tokens are replaced in the toolchain change, not before a stack exists.
- CodeQL `init` and `analyze` are pinned to the `v4.39.1` commit. Both pins must move in the same change: CodeQL refuses to run when `init` and `analyze` report different versions. The prek CI action pin includes the prek 0.5.4 checksum list, so that binary is verified. `pre-commit-hooks` is pinned to the `v6.0.0` commit. Local install lines pin `prek==0.5.4`.
- `scripts/docs-check.sh` rejects a file placed directly in index-only `docs/02-design` or `docs/06-guides`. Architecture docs route to `02-design/00-architecture/`. Contributor onboarding routes to `06-guides/developer-guides/`.
- An ADR is a cross-cutting, hard-to-reverse, or durable commitment. A design decision is a component-local implementation trade-off. Accepted RFC outcomes record an ADR only when that test is true.
- `SECURITY.md` reports no release yet. Private vulnerability reporting, secret scanning, and push protection are adoption steps. The bug report form sends vulnerabilities to `SECURITY.md`.
- `Lint (prek)` runs on every pull request, and on every push to `main`. `Toolchain (not configured)` is an echo placeholder, not a build or test. Documentation structure is checked by `scripts/docs-check.sh` in the Documentation quality workflow. Markdown lint stays in that workflow.
- `tests/README.md` is English and says conditional layers are created when their enablement condition is true.
- `scripts/docs-check.sh` checks section and subsection indexes and required cross-links. Directories deeper than a subsection are not checked.
- Guides, playbooks, and runbooks each describe one kind of document. Configuration lookup stays in `07-reference/`; contributor onboarding stays in `06-guides/developer-guides/`.
- CodeQL analyzes GitHub Actions with `build-mode: none`. It runs on every push and pull request to `main`, and on its weekly schedule. Add a matrix row when the project gains a language.
- The CodeQL workflow header states that the scan covers GitHub Actions only until a language matrix row is added.
- prek is pinned to 0.5.4.
- The prek CI job relies on prek-action to install the binary and hook environments.
- Dependabot groups `github/codeql-action` version and security updates, so `init` and `analyze` move in the same Dependabot pull request.

### Fixed

- The architecture index starts new documents from its own scaffold.

### Added

- `tools/` is reserved for project-specific repository tooling.
- `AGENTS.md` notes that Cloud Agents have `prek` 0.5.4 and `markdownlint-cli2` 0.23.2 on `PATH`, and that this template has no application server.
- Initial project template with standardized directory structure and community health files.
- Pre-commit hooks via [prek](https://github.com/j178/prek): `.pre-commit-config.yaml` for local use and a `Lint (prek)` CI job that runs `prek run --all-files` on every pull request and on every push to `main`.
- Documentation skeleton (`docs/`): numbered sections in lifecycle order —
  `00-rfcs` through `08-archive` — each indexed by a `README.md`, with
  `_template.md` scaffolds for RFCs, ADRs, and design docs, and nested
  sections for architecture, modules, specs, and guides.
- Adoption checklist (`ADOPTING.md`) and `scripts/check-placeholders.sh`.
- `AGENTS.md` is the coding-agent instruction template. Replace its `{like this}` placeholders before relying on a command that still contains one.
- `scripts/docs-check.sh` checks documentation structure. prek runs it. Markdown lint stays in `.github/workflows/docs.yml`.
