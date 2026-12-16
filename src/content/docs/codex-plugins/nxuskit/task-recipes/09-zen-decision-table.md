---
title: "ZEN Decision Table Workflow"
description: "Check SDK version, ZEN support, and entitlement before trying a decision-table workflow."
---

Prompt:

```text
Use nxusKit for a ZEN decision table workflow.
```

Starter fixture: `examples/fixtures/starters/cli-bash-workspace/`

This Celerat recipe is not qualified against SDK v2.0.0. In v2.0.0, Solver is
the [initial supported Pro capability](/nxuskit/concepts/tier-system/);
a Developer license, a ZEN capability flag, or CLI help does not establish
supported ZEN access. Do not assume an eligible trial exists.

Expected behavior:

- Identify the exact SDK version with `nxuskit-cli --version`. Check its
  documented ZEN availability and entitlement requirements, then check the
  relevant subcommand help.
- Run ZEN only if that release documents support and the user's entitlement
  authorizes it. Otherwise, stop before generating or running ZEN-dependent
  code.
- Create JSON fixtures for the decision model, input, and expected output.
- Use `jq` or another structured JSON tool instead of ad hoc string parsing.

Verification (only after those checks pass):

```bash
jq empty data/zen/decision-model.json data/zen/input.json data/zen/expected-output.json
bash -n scripts/zen-decision.sh
bash scripts/zen-decision.sh
```

Good result:

- The script exits non-zero if the required capability, entitlement, or
  expected output is missing.
- The result matches the expected decision output.
