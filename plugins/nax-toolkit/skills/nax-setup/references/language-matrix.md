# Language matrix — the SSOT for per-language command resolution

nax is language-agnostic. **Detect the language first, then resolve every gate command from that language's idiomatic toolchain — never assume the JS `<pm> run <task>` shape.** This file is the lookup table; the templates only show how to assemble what you find here into `.nax/config.json`.

nax's own detection (`detectLanguage`) recognizes, in priority order: **go > rust > python > typescript > javascript**. A repo can be polyglot — detect per package (see `mono-config-template.md`).

## How commands are invoked per language

There is **no universal "package-manager run" concept.** Each language has its own command form:

| Language | How a gate command is invoked | "Package manager" relevance |
|:--|:--|:--|
| **TypeScript / JavaScript** | A **script** in `package.json`, invoked via the detected PM: `bun run <s>`, `npm run <s>`, `pnpm run <s>`, `yarn <s>`. | Central — the PM prefix IS the command form. |
| **Python** | The tool **directly** (`pytest`, `mypy src`, `ruff check`), OR via the env manager: `uv run pytest`, `poetry run pytest`, or a bare command inside an activated venv. | Only as a **runner prefix** (`uv run` / `poetry run`), never `run <script>`. |
| **Go** | The toolchain **directly**: `go test ./...`, `go build ./...`, `go vet ./...`. External linters are bare binaries: `golangci-lint run`. | None. No PM prefix. |
| **Rust** | `cargo` subcommands: `cargo test`, `cargo build`, `cargo clippy`, `cargo fmt`. | None — cargo is the toolchain. |
| **Make-based (any lang)** | `make <target>` when a `Makefile` is the project's real entry point. | None. |

**Rule:** pick the invocation form from the detected language, then confirm the underlying tool/script/target actually exists (see Command-existence audit in `verification-checklist.md`). For Python, **prefer the env-manager prefix** (`uv run` / `poetry run`) when a lockfile (`uv.lock` / `poetry.lock`) is present — bare `pytest` often fails with "command not found" outside the managed venv.

## Per-language gate mapping

Fill `quality.commands.*` and `review.commands.*` from the row for the detected language. `—` means **that gate does not exist for this language — omit the command and turn its gate off** (do not invent a phantom command).

| Gate (config key) | TypeScript | JavaScript | Python | Go | Rust |
|:--|:--|:--|:--|:--|:--|
| `test` | `<pm> run test` | `<pm> run test` | `pytest` (or `<run> pytest`) | `go test ./...` | `cargo test` |
| `build` | `<pm> run build` | `<pm> run build` *(if present)* | — *(usually none)* | `go build ./...` | `cargo build` |
| `typecheck` | `tsc --noEmit -p tsconfig.json` | — *(usually none)* | `mypy <pkg-dir>` *(only if mypy configured; `mypy src` for src-layout, `mypy <package>` for flat-layout — point at the real source dir)* | — *(compiler typechecks; use `build`)* | — *(compiler typechecks; use `build`/`cargo check`)* |
| `lint` | `<pm> run lint` (eslint/biome) | `<pm> run lint` | `ruff check` (or `<run> ruff check`) | `golangci-lint run` *(folds in `go vet`)* | `cargo clippy` |

### `testScoped` — per-language scoped-run idiom

`testScoped` runs only the given test files: nax puts their paths, quoted and separated by spaces, in place of `{{files}}`. Agents call it with files of their own too, so a form without `{{files}}` refuses them. Per language:

| Language | `testScoped` | Token semantics |
|:--|:--|:--|
| Monorepo root (turbo/nx) | *leave out* | the orchestrator takes no files; each package's override has its own scoped command. `test` must name `turbo` or `nx` |
| TS/JS (jest/vitest direct) | `<pm-dlx> jest {{files}} --passWithNoTests` / `vitest run {{files}}` *(add `--config <path>` if the repo uses a non-default jest/vitest config)*; bun: `bun test {{files}}` | `{{files}}` = space-separated changed file paths |
| Python (pytest) | `<run> pytest {{files}}` | `{{files}}` = changed paths; pytest accepts file paths and `::node` ids |
| Go | `sh -c 'go test $(for f; do dirname "./$f"; done \| sort -u)' sh {{files}}` *(the `\|` is a plain pipe; the JSON form is below)* | runs the packages that hold the files. Plain `go test {{files}}` fails to build when a test needs the rest of its package, and refuses files of two packages |
| Rust | *leave out* | cargo takes test names, not paths. nax then runs the full suite as the scoped step |

The Go form as it stands in JSON (paths with spaces are not supported; it needs a POSIX shell):

```jsonc
"testScoped": "sh -c 'go test $(for f; do dirname \"./$f\"; done | sort -u)' sh {{files}}"
```

**Rule:** a scoped command takes `{{files}}`, or is left out. Never set it equal to `test`: it scopes nothing, and nax warns about it. Leaving it out is right only for cargo and for a root that names turbo/nx. For any other runner nax then guesses, by putting the files in place of the last path in `test`, or after it. Whatever you choose, run it once with a real file (`verification-checklist.md`, step 3).

What a missing form costs: agent, scoped gate and full-suite gate each run the whole suite, so a 7-minute suite takes over 20 minutes per story pass. Measure it and tell the user.

### Turning a gate off (omit the command — there is no flag)

A quality gate runs if and only if its command resolves. To disable one, **leave `quality.commands.<gate>` unset**.

> `quality.requireTypecheck` / `requireLint` / `requireTests` were removed from nax and are **rejected at config-parse time** (`CONFIG_DEAD_QUALITY_FLAGS`), in the root config *and* in `.nax/mono/<pkg>/config.json`. A config carrying one makes every `nax` command fail immediately. Never write them.

Whether to set `quality.commands.typecheck` at all:

| Language | Set `commands.typecheck`? | Rationale |
|:--|:--|:--|
| TypeScript | Yes | `tsc` is a real, separate gate. |
| JavaScript | No | No typechecker (unless the repo opts into `tsc --checkJs`/`jsconfig`). |
| Python | Only if **mypy/pyright is actually configured** | Many Python repos have no typechecker. |
| Go | No | The compiler typechecks; express it as the `build` review check, not `typecheck`. |
| Rust | No | Same — `cargo build`/`cargo check` is the typecheck. |

For `go vet` / `cargo clippy`-style static analysis: there is **no `vet` gate** in nax's vocabulary (`test, typecheck, lint, build` only). Fold it into `lint` — `golangci-lint run` already runs vet-class analyzers; if you want raw vet too, use the list form `lint: ["go vet ./...", "golangci-lint run"]` (nax warns on `&&` chains in `quality.commands`).

### `review.checks` must match the commands you actually set

`review.checks` is an enum array drawn from `["typecheck","lint","test","build","semantic","adversarial"]`. **Only include a mechanical check if you provided its command.** A Go repo uses `["build","lint","semantic","adversarial"]` (no `typecheck`); a no-build Python lib uses `["typecheck","lint","semantic","adversarial"]` (no `build`). Leaving a `typecheck` check with no `typecheck` command is the #1 wiring bug.

## Test-file patterns per language

`execution.smartTestRunner.testFilePatterns` — the schema default (`test/**/*.test.ts`) is TS-shaped. **Always set it from the detected framework's real convention** (confirm against the framework config — `testRegex`/`include`/etc., never guess):

| Framework (auto-detected) | `testFilePatterns` |
|:--|:--|
| Jest (TS/JS) | `["**/*.spec.ts"]` *(or `**/*.test.ts` — check `testRegex`)* |
| Vitest (TS/JS) | `["**/*.test.ts"]` *(check `include`)* |
| bun:test | `["**/*.test.ts"]` |
| pytest | `["**/test_*.py", "**/*_test.py"]` |
| go test | `["**/*_test.go"]` |
| cargo test | `["**/tests/**/*.rs", "**/src/**/*.rs"]` *(Rust co-locates `#[cfg(test)]`; integration tests live in `tests/`)* |

## Output-format knobs (easy to miss, matters for non-JS)

nax parses lint output. The format knob defaults to `"auto"`, which assumes JS tools (ESLint/Biome JSON). **For non-JS toolchains, set it to `"text"` so nax does not try to parse golangci/clippy/ruff output as ESLint JSON:**

```jsonc
"quality": {
  "lintOutput": { "format": "text" }   // non-JS: text. JS: "auto" (or "eslint-json"/"biome-json")
}
```

| Language | `lintOutput.format` |
|:--|:--|
| TypeScript | `auto` (eslint-json / biome-json) |
| JavaScript | `auto` |
| Python | `text` |
| Go | `text` |
| Rust | `text` |

> Do not write `quality.typecheckOutput`, `quality.commands.lintFix`/`formatFix` or `review.commands.lintFix`/`formatFix`: nax removed them with pipeline mode and strips them at load with a warning.

## "Full parity" — language-specific meaning

The "add missing scripts for full parity" step is a **JS-only** concept (you add a `type-check` script to `package.json`). For Go/Rust/Python there are **no scripts to add** — the toolchain commands already exist; you simply wire nax to them (or to `make` targets if the repo standardizes on a Makefile). If a non-JS repo has *no* linter/typechecker configured at all, that is a real gap: either turn the gate off (leave `quality.commands.lint` / `quality.commands.typecheck` unset) or, with the user's agreement, add the tool (e.g. introduce `ruff`/`golangci-lint`). Never wire a gate to a command that does not resolve.
