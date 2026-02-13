# fnox (Node/Bun integration)

## WHAT

This project is a small TypeScript library for Node.js and Bun CLIs that integrates with [`fnox`](https://github.com/jdx/fnox) as an external binary.

It does **not** re-implement secret management and does **not** embed Rust code directly.
Instead, it provides a clean JS/TS API around:

- `fnox get <KEY>` for one secret
- `fnox export --format json` for many secrets
- `fnox exec -- <command>` to run child processes with secrets injected

## WHY

`fnox` is a powerful secrets tool, but from a Node/Bun CLI perspective it is currently best consumed as a binary.

This wrapper project exists to:

- make `fnox` usage ergonomic in JS/TS code
- centralize error handling (missing binary, non-zero exits, invalid JSON)
- provide typed helpers for common workflows
- avoid each CLI project hand-rolling subprocess glue
- keep security posture strong by leaning on `fnox`’s existing provider ecosystem

In short: use the battle-tested `fnox` engine, but with a developer-friendly Node/Bun integration layer.
