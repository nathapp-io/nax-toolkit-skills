# Per-package `.nax/mono/<pkg>/config.json` — MONOREPO ONLY

**Do not create these for a single-package repo.** They exist only to override the root config per workspace member. A single-package repo's root `.nax/config.json` already runs the project's scripts directly.

Path mirrors the package's workdir relative to repo root. For a package at `packages/foo`, the file is `.nax/mono/packages/foo/config.json`. nax loads it as an override layered on the root config when a story targets that package.

Commands here run **from the package directory**, so they invoke the package's own toolchain/scripts (no `--filter`).

**Detect each package's language independently** (`go.mod`/`Cargo.toml`/`pyproject.toml`/`tsconfig.json`/`package.json`) and resolve its command set from `references/language-matrix.md` — a polyglot monorepo has a different command set, `testFilePatterns`, and output-format knobs per package. Do not assume every package is the same language as the root.

## Template (JS/TS — Jest example)

```jsonc
{
  "quality": {
    "commands": {
      "build": "<pm> run build",
      "test": "<pm> run test",
      "testScoped": "<pm-dlx> jest --config ./test/jest-test.json {{files}} --passWithNoTests",
      "typecheck": "<pm> run type-check",
      "lint": "<pm> run lint"
    },
    "lintOutput": { "format": "auto" }
  },
  "execution": { "smartTestRunner": { "testFilePatterns": ["**/*.spec.ts"] } }
}
```

`<pm-dlx>`: `npx` (npm), `bunx` (bun), `pnpm dlx` (pnpm), `yarn dlx` (yarn).

## Template (non-JS package — Go example)

A Go package in the same monorepo. No `<pm>`, no `typecheck` gate, `text` lint output format:

```jsonc
{
  "quality": {
    "commands": {
      "build": "go build ./...",
      "test": "go test ./...",
      "testScoped": "sh -c 'go test $(for f; do dirname \"./$f\"; done | sort -u)' sh {{files}}",
      "lint": "golangci-lint run"
    },
    "lintOutput": { "format": "text" }
  },
  "execution": { "smartTestRunner": { "testFilePatterns": ["**/*_test.go"] } }
}
```

Python (`uv run pytest`/`uv run mypy src`/`uv run ruff check`) and Rust (`cargo test`/`cargo clippy`) packages follow the same pattern — pull their command sets and flags from the language matrix.

## Tokens
- `{{files}}` — nax puts the paths of the test files here, quoted and separated by spaces. An agent can pass its own.

## Test-framework variants

| Framework | testFilePatterns | testScoped |
|:--|:--|:--|
| Jest | `["**/*.spec.ts"]` (check `testRegex`) | `<pm-dlx> jest --config <cfg> {{files}} --passWithNoTests` |
| Vitest | `["**/*.test.ts"]` (check `include`) | `<pm-dlx> vitest run {{files}}` |
| bun:test | `["**/*.test.ts"]` | `bun test {{files}}` |
| pytest | `["**/test_*.py", "**/*_test.py"]` | `pytest {{files}}` (or `uv run pytest {{files}}`) |
| go test | `["**/*_test.go"]` | the package-directory form in the language matrix |
| cargo test | `["**/tests/**/*.rs", "**/src/**/*.rs"]` | *leave out* (cargo takes no files) |

Always confirm the real convention from the framework config — do not guess. For Python under `uv`/`poetry`, prefix tool commands with `uv run`/`poetry run`.

## When a single root config is enough (still monorepo)

If every member package is genuinely identical AND you expect no divergence, the root config may cover all of them. Per-package configs remain the safer default — they isolate the inevitable per-package divergence later.
