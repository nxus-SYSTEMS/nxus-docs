---
title: "OpenAI Plus Ollama In Go"
description: "Ask Codex to add cloud and local provider routing to a Go service."
---

Prompt:

```text
Use nxusKit to make this Go service support OpenAI and Ollama.
```

Starter fixture: `examples/fixtures/starters/go-service/`

For an SDK v2.0.0 project, get the matching platform bundle from the
[versioned SDK install guide](/sdk/v2-0-0/). This Celerat recipe is not
qualified against v2.0.0; verify each provider with that SDK before relying on
the recipe.

Expected behavior:

- Inspect `go.mod` and `main.go`.
- For v2.0.0, read the extracted bundle's `go/go.mod` and `go/README.md`.
  Use the bundled Go module with a local replacement and configure the
  native library from the same bundle. Do not fetch a guessed standalone Go
  module or mix wrapper and native library versions.
- Consult the `multi-provider` example.
- Preserve existing command-line behavior.
- Add provider selection for OpenAI and Ollama.
- Read `OPENAI_API_KEY` only from the environment.
- Use local-provider settings such as `OLLAMA_BASE_URL` and `OLLAMA_MODEL`.

Verification:

```bash
go test ./...
go run . -provider ollama -prompt "Reply in one short sentence."
```

Good result:

- The Go package tests pass.
- Ollama works without cloud credentials when it is running locally.
