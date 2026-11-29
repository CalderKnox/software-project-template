# Tests

The layer order is the suggested CI order once a toolchain exists. The `.github/workflows/ci.yml` job `Toolchain (not configured)` does not run these layers.

Create a conditional layer only when its Enable cell is true. The template
ships `.gitkeep` placeholders for optional layers; replace them when you
enable a layer. Always-on layers are `unit`, `integration`, and `regression`.

```text
tests/
├── README.md
├── unit/
├── integration/
├── regression/
├── acceptance/
├── api/
├── system/
├── fixtures/
└── helpers/
```

## Layers

| Directory | What it verifies | Enable |
| --- | --- | --- |
| unit/ | A single function or class | Always |
| integration/ | Module collaboration and real I/O | Always |
| api/ | External API or schema stability | When there is an external interface |
| property/ | Invariants over arbitrary input | When there is a parser, round-trip, or hand-written loop |
| snapshot/ | Stable output structure | When the output format is fixed |
| regression/ | One real incident does not return (comment the cause and the fix commit) | Always |
| visual/ | UI rendering and accessibility | Frontend or mobile only |
| e2e/ | A core user journey. If you use BDD, keep feature files in acceptance/ | When there is a user flow |
| acceptance/ | BDD acceptance scenarios | When you use BDD |
| system/ | Cross-component behavior in a full system | When there is a deployable system |
| smoke/ | Environment health after deploy | When there is a deploy step |
| load/ | Capacity ceiling | When there is a capacity target |
| performance/ | No regression against a baseline | When there is an SLO path |
| quarantine/ | Isolated flaky tests. Exclude this layer from the normal test run | When the first flaky test appears |

`fixtures/` and `helpers/` are not layers. They hold shared static data and factories, fakes, clocks, and scrubbers.
