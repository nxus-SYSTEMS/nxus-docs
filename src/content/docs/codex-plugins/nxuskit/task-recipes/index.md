---
title: "Task Recipes"
description: "Codex-ready nxusKit Celerat prompt recipes for streaming, structured output, CLIPS, Solver/ZEN, local models, and CLI/Bash."
---

Each recipe includes:

- a prompt to give Codex
- a good starter fixture
- the expected plugin behavior
- tier and secret-handling boundaries
- verification commands to ask Codex to run or recommend

The recipes are written for users who want to see what high-quality Codex behavior looks like when the nxusKit Celerat plugin is installed.

These recipes are starting points from the Celerat release
`v0.9.4-20260522`, not qualification evidence for SDK v2.0.0. For a v2.0.0
project, use the [versioned SDK install guide](/sdk/v2-0-0/) and verify the
exact SDK, provider, and feature before using a recipe.

## High-Value Paths

- **Start with SDK basics:** [Streaming Rust](/codex-plugins/nxuskit/task-recipes/01-streaming-rust/), [Structured JSON Python](/codex-plugins/nxuskit/task-recipes/02-structured-json-python/), and [Multi-provider Go](/codex-plugins/nxuskit/task-recipes/03-multi-provider-go/).
- **Keep Community Edition paths clear:** [Community Edition rule validation](/codex-plugins/nxuskit/task-recipes/05-ce-rule-validation/) and [Community Edition options](/codex-plugins/nxuskit/task-recipes/10-community-edition-options/).
- **Check version and entitlement first:** [Pro solver what-if](/codex-plugins/nxuskit/task-recipes/06-pro-solver-what-if/), [ZEN decision table (version-dependent)](/codex-plugins/nxuskit/task-recipes/09-zen-decision-table/), and [Post-activation Pro](/codex-plugins/nxuskit/task-recipes/12-post-activation-pro/).
- **Work locally first:** [Local Ollama](/codex-plugins/nxuskit/task-recipes/13-local-ollama/) and [CLI/Bash setup](/codex-plugins/nxuskit/task-recipes/14-cli-bash-setup/).

## Recipe Directory

- [Streaming Rust](/codex-plugins/nxuskit/task-recipes/01-streaming-rust/)
- [Structured JSON Python](/codex-plugins/nxuskit/task-recipes/02-structured-json-python/)
- [Multi-provider Go](/codex-plugins/nxuskit/task-recipes/03-multi-provider-go/)
- [Retry and fallback](/codex-plugins/nxuskit/task-recipes/04-retry-fallback/)
- [Community Edition rule validation](/codex-plugins/nxuskit/task-recipes/05-ce-rule-validation/)
- [Pro solver what-if](/codex-plugins/nxuskit/task-recipes/06-pro-solver-what-if/)
- [Migrate OpenAI Python](/codex-plugins/nxuskit/task-recipes/07-migrate-openai-python/)
- [Vision capability detection](/codex-plugins/nxuskit/task-recipes/08-vision-capability-detection/)
- [ZEN decision table](/codex-plugins/nxuskit/task-recipes/09-zen-decision-table/)
- [Community Edition options](/codex-plugins/nxuskit/task-recipes/10-community-edition-options/)
- [Bayesian solver CLIPS](/codex-plugins/nxuskit/task-recipes/11-bayesian-solver-clips/)
- [Post-activation Pro](/codex-plugins/nxuskit/task-recipes/12-post-activation-pro/)
- [Local Ollama](/codex-plugins/nxuskit/task-recipes/13-local-ollama/)
- [CLI/Bash setup](/codex-plugins/nxuskit/task-recipes/14-cli-bash-setup/)
