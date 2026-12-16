---
title: "Continue After License Activation"
description: "Ask Codex to continue Pro work after activation without skipping verification."
---

Prompt:

```text
I have activated my license now. Continue with the solver-backed what-if planner.
```

Starter fixture: the same project used for the original Pro request.

This Celerat recipe is not qualified against SDK v2.0.0. Use the
[current licensing guide](/nxuskit/concepts/licensing/) and verify the exact
purchased entitlement with the selected SDK bundle. Do not assume a trial
is available or that activation enables every compiled feature.

Expected behavior:

- Do not take the user's statement alone as proof of active Pro status.
- Run or recommend `nxuskit-cli license status --json` before continuing.
- Continue only when status is valid and a small entitled Solver check
  succeeds against the selected bundle.
- If status is not valid, stop at the boundary and provide the recovery command.

Verification:

```bash
nxuskit-cli license status --json
```

Good result:

- Pro work resumes only after status verification.
- The user gets a clear next step if activation did not take effect.
