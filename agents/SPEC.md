# HOW

## Goal

Implement a lightweight **ESM-only** TypeScript library for Node/Bun that wraps the `fnox` CLI safely and predictably.

## MVP Scope

Ship only the minimum high-value, non-interactive API surface:

1. `getSecret(key, options?)`
2. `exportSecrets(options?)`
3. `execWithSecrets(command, args?, options?)`

Everything else is deferred to later versions.

## Implementation Plan

### 1) Project scaffold

- Initialize a TypeScript package.
- Output **ESM-only**.
- Target the oldest supported Node LTS in `engines`.
- Add strict TS config and lint/format scripts.

### 2) Core process runner

Build one internal command runner used by all public APIs:

- Use `execa` for process execution.
- Resolve `fnox` from PATH by default.
- If `fnoxPath` is provided, trust it and handle failures at execution time.
- Spawn with controlled `cwd` and `env`.
- Merge env as: `{ ...process.env, ...options.env }`.
- Capture stdout/stderr.
- Timeout behavior: send `SIGTERM`, then `SIGKILL` after a short grace period.
- Never throw from public API; return `neverthrow` results.

### 3) Public API surface (MVP)

All public functions return `ResultAsync<T, FnoxError>` from `neverthrow`.

- `getSecret(key, options?) => ResultAsync<string, FnoxError>`
  - Reject empty keys.
  - Trim trailing newline from output.
- `exportSecrets(options?) => ResultAsync<Record<string, JsonValue>, FnoxError>`
  - Always executes `fnox export --format json`.
  - Default return type: `Record<string, JsonValue>`.
- `exportSecrets({ schema, ...options }) => ResultAsync<InferOutput<typeof schema>, FnoxError>`
  - Optional runtime schema validation via `valibot`.
- `execWithSecrets(command, args?, options?) => ResultAsync<{ exitCode: number; stdout: string; stderr: string }, FnoxError>`

Shared options:

- `profile?: string`
- `config?: string`
- `cwd?: string`
- `env?: Record<string, string>`
- `fnoxPath?: string`
- `timeoutMs?: number`
- `ageKeyFile?: string`

### 4) CLI command mapping

Map shared options to fnox flags:

- `profile -> --profile`
- `config -> --config`
- `ageKeyFile -> --age-key-file`

Operations:

- `getSecret`: `fnox [global flags] get <KEY>`
- `exportSecrets`: `fnox [global flags] export --format json`
- `execWithSecrets`: `fnox [global flags] exec <command> <args...>`

### 5) Error model (no throws)

Use discriminated union errors in `Err(...)` results:

- `INVALID_ARGUMENT`
- `NOT_FOUND`
- `TIMEOUT`
- `COMMAND_FAILED`
- `PARSE_ERROR`
- `SCHEMA_ERROR`

Include sanitized stdout/stderr where relevant.

### 6) Validation and security defaults

- Reject invalid input early (e.g. empty key).
- Never log secret values.
- Redact obvious secret-like patterns in stdout/stderr before placing text into error payloads.
- Prefer passing secrets through process boundaries only via `fnox`.

### 7) Test strategy

- Use `bun test`.
- Do not use Bun-exclusive APIs in production library code.
- Unit tests for argument composition and parsing.
- Mocked process tests for failure modes.
- Optional integration tests gated by env var and local `fnox` availability.

Key scenarios:

- missing binary/path execution failure
- command timeout (`SIGTERM` -> `SIGKILL`)
- invalid JSON from export
- schema validation failure
- profile/config/age-key-file forwarding
- non-zero exits

### 8) Developer experience

- README examples for Node and Bun.
- JSDoc + generated `.d.ts`.
- Minimal API and stable behavior.

## Non-Goals (initial version)

- Reimplementing provider logic from fnox.
- Wrapping all fnox commands.
- Parsing human-formatted outputs from non-MVP commands.
- Embedding Rust/WASM bindings.
- Managing secrets directly without fnox.

## Deliverables

1. `src/` wrapper library (MVP API only)
2. tests covering happy path + failure modes
3. usage examples
4. published package (after validation in one real CLI)

## Publish follow-up (npm provenance/trust)

When publishing the fnox library to npm, configure GitHub workflow trust:

`npm trust github <your-package-name> --repository <owner/repo> --file <workflow-file.yml>`
