# HOW

## Goal

Implement a lightweight Node/Bun library that wraps the `fnox` CLI safely and predictably.

## Implementation Plan

### 1) Project scaffold

- Initialize a TypeScript package.
- Output both ESM and CJS (or ESM-only if Bun/modern Node focus is preferred).
- Add strict TS config and lint/format scripts.

### 2) Core process runner

Build one internal command runner used by all public APIs:

- Resolves `fnox` binary from PATH (with optional override).
- Spawns process with controlled env/cwd.
- Captures stdout/stderr.
- Returns structured result or throws typed errors.

Error classes:

- `FnoxNotFoundError`
- `FnoxCommandError`
- `FnoxParseError`

### 3) Public API surface

Expose a small, explicit API:

- `getSecret(key, options?) => Promise<string>`
- `exportSecrets(options?) => Promise<Record<string, string>>` (uses `--format json`)
- `execWithSecrets(command, args?, options?) => Promise<{ code: number }>`

Shared options:

- `profile?: string`
- `config?: string`
- `cwd?: string`
- `env?: Record<string, string>`
- `fnoxPath?: string`
- `timeoutMs?: number`

### 4) CLI command mapping

Map options consistently to fnox global flags:

- `profile -> --profile`
- `config -> --config`

Operations:

- `getSecret`: `fnox [global flags] get KEY`
- `exportSecrets`: `fnox [global flags] export --format json`
- `execWithSecrets`: `fnox [global flags] exec -- <command> <args...>`

### 5) Validation and security defaults

- Reject empty secret keys.
- Never log secret values.
- Include stderr in thrown errors, but redact obvious secret-like output where possible.
- Prefer passing secrets through process boundaries only via `fnox`.

### 6) Test strategy

- Unit tests for argument composition and parsing.
- Mocked process tests for failure modes.
- Optional integration tests gated by presence of local `fnox` binary.

Key scenarios:

- missing binary
- command timeout
- invalid JSON from export
- profile/config forwarding
- non-zero exits

### 7) Developer experience

- README examples for Node and Bun.
- JSDoc + generated `.d.ts`.
- Minimal API, stable behavior, semantic versioning.

## Non-Goals (initial version)

- Reimplementing provider logic from fnox.
- Embedding Rust/WASM bindings.
- Managing secrets directly without fnox.

## Deliverables

1. `src/` wrapper library
2. tests covering happy path + failure modes
3. usage examples
4. published package (after validation in one real CLI)
