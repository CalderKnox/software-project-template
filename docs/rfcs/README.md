# RFCs (Requests for Comments)

Proposals for significant changes, circulated for discussion before any code
is written.

## Contents

_None yet — number proposals sequentially as `NNNN-<slug>.md`, starting from
`0001`._

| RFC | Title | Status |
| --- | ----- | ------ |

## Writing an RFC

Copy [_template.md](_template.md) to `NNNN-<slug>.md` and fill it in. Add a
row to the table above and keep its status current.

## Lifecycle

`draft → review → accepted / rejected → implemented`

A replaced RFC stays in this directory and is marked `superseded`. Leave it
here rather than moving it to [`archive/`](../archive/).

Once an RFC is accepted, move implementation detail into
[design/architecture/](../design/architecture/),
[design/module/](../design/module/),
[design/specs/](../design/specs/), or
[api/](../api/). Record an ADR in [adrs/](../adrs/) when the
outcome is cross-cutting, difficult to reverse, or a durable compatibility,
security, or operational commitment. Otherwise record a design decision under
[design/decision/](../design/decision/). Leave accepted RFC
text in place.
