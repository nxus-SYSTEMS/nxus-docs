---
title: "Pro Solver What-If Planner"
description: "Ask Codex to add a Pro-gated solver-backed what-if workflow."
---

Prompt:

```text
Use nxusKit Pro to add a solver-backed what-if planner.
```

Starter fixture: `examples/fixtures/starters/go-service/`

This Celerat recipe is not qualified against SDK v2.0.0. Solver is the
[initial supported Pro capability](/nxuskit/concepts/tier-system/) in that
SDK; use a compatible bundle and entitlement. Follow the
[licensing guide](/nxuskit/concepts/licensing/) for Developer activation.
Do not assume a trial is available; use one only if the service confirms
eligibility for the exact SDK and Solver capability.

Expected behavior:

- Show the Pro disclosure block before generating solver-dependent code.
- Offer a Community Edition alternative if constraint solving is not required.
- Probe `nxuskit-cli --version`.
- Run or recommend `nxuskit-cli license status --json` before continuing.
- Continue only after local license status is valid and an entitled Solver
  check succeeds with the selected bundle. If either check fails, stop at
  the Pro boundary.

Verification:

```bash
nxuskit-cli license status --json
go test -tags nxuskit ./...
go run -tags nxuskit . -planner
```

Good result:

- Base and what-if scenarios are reported separately.
- Unsatisfiable scenarios are handled explicitly.
- No Pro code appears before disclosure.
