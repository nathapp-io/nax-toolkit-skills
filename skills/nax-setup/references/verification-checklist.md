# Verification checklist

Run ALL applicable steps before reporting the setup complete. Evidence before assertions. Steps marked **[mono]** apply only to monorepos; skip them for single-package repos.

## 1. JSON validity (always)

```bash
jq empty .nax/config.json && echo "config OK"
# [mono] only if mono configs were written:
for f in .nax/mono/**/config.json; do jq empty "$f" || echo "BAD: $f"; done
jq empty turbo.json   # if you edited it
```

## 2. [mono] Orchestrator / workspace resolves every task

Each nax command must map to a task the workspace recognizes. **JS/TS orchestrators only:**

```bash
# Turborepo
npx turbo type-check --dry-run=text | grep -i 'Running type-check'
npx turbo lint       --dry-run=text | grep -i 'in scope'
# Nx
nx run-many -t type-check --dry-run
```

Non-JS workspaces (Go/Cargo): confirm the workspace command spans the members — `go build ./...` / `cargo test --workspace` enumerate every package (`go list ./...` / `cargo metadata` to list members).

## 3. Every command runs, and is timed (always)

Run each configured command once, with `time`, and note exit code and duration: `lint`, `typecheck`, `build`, `testScoped`, then `test`. Root commands run from the repo root; **[mono]** a package's commands run from its directory. In a large monorepo, do every `testScoped`, and the rest for one package of each language.

```bash
# testScoped: put one real test file in place of {{files}}, its path relative to where the command runs
time npx jest 'src/foo.spec.ts' --passWithNoTests
time uv run pytest 'tests/test_foo.py'
time sh -c 'go test $(for f; do dirname "./$f"; done | sort -u)' sh 'pkg/foo_test.go'
```

- **Scoped must really be scoped.** The output names that file (Go: its package) and not the whole suite, and at least one test ran. `--passWithNoTests` exits 0 for a path that matches nothing.
- **A command that is missing** means the wiring is wrong: fix it before continuing. A command that runs and finds real failures is wired correctly: report them to the user and leave the code alone.
- **A test that needs a service** you cannot start: say that it was not run. Do not guess a time.

**No scoped-command warning:**

```bash
nax config -d <repo> 2>&1 | grep 'testScoped .*\(equals\|declares no\)'   # expect no match
# [mono] nax config reads only the root, so check the packages too; each line printed is a fault:
find .nax/mono -name config.json | while read -r f; do
  jq -r --arg f "$f" '.quality.commands // {} | select(.testScoped != null)
    | select(.testScoped == .test or (.testScoped | tostring | contains("{{files}}") | not))
    | "\($f): testScoped cannot scope"' "$f"
done
```

**Timeout fit.** The gates stop a full suite after 600 s by default (`execution.regressionGate.timeoutSeconds`, `execution.rectification.fullSuiteTimeoutSeconds`). If the suite took over half of that, warn the user and propose a higher value: a busy machine can double the time, and the regression gate lets a timeout pass unless `acceptOnTimeout` is `false`.

## 4. Command-existence audit (always)

For every command in `.nax/config.json` (`quality.commands.*`, `review.commands.*`) and each `.nax/mono/*/config.json` [mono], confirm it **resolves to something runnable** — the form depends on the language:

- **JS/TS** — a `package.json` script (`jq -r '.scripts | keys[]' package.json`) or orchestrator task.
- **Python** — a tool on PATH or in the env (`uv run which pytest` / `poetry run which mypy`), or a `[tool.*]`/`Makefile` target.
- **Go** — a toolchain subcommand (`go help test`) or an installed binary (`which golangci-lint`).
- **Rust** — `cargo <sub> --help` (clippy/fmt may need `rustup component add clippy rustfmt`).
- **Make** — `make -n <target>` resolves.

No command may reference a script/binary/target that does not exist. **Also confirm `review.checks` lists only checks whose command you set** (e.g. no `typecheck` check in a Go config).

## 5. Language/PM consistency (always)

- Commands match the detected language: no `<pm> run …` in a Go/Rust repo; no `go test` in a JS repo.
- JS/TS: no `bunx`/`bun run` in an npm/pnpm/yarn repo (and vice versa).
- Python: tools that need the managed env carry the `uv run`/`poetry run` prefix.
- Non-JS: `lintOutput.format` is `"text"` (or `"none"`), not `"auto"`.
- No removed keys: `nax config -d <repo>` prints no `has been removed` warning (`acceptance`, `quality.typecheckOutput`, `lintFix`/`formatFix` and the other pipeline-only keys). `nax config` reads only the root config, so for a monorepo also run `grep -rnE '"(acceptance|typecheckOutput|lintFix|formatFix)"' .nax/mono` and expect no match.
- [mono] With turbo/nx, the root `test` names `turbo` or `nx`, and the root has no `testScoped`.
- `context.md` has the command for a single test file, and it is one you ran in step 3.

## 6. Shape sanity (always)

- Single repo: confirm NO `.nax/mono/` directory was created and NO orchestrator command (`turbo`/`nx`) appears in the config.
- Monorepo: confirm one `.nax/mono/<pkg>/config.json` per real member package.

## 7. Ignore files present (always)

```bash
grep -q '# nax — generated files' .gitignore && echo "gitignore nax section OK"
grep -qxF '.nax/' .naxignore && echo ".naxignore OK"
# guard against the blanket mistake — `.nax/` alone must NOT be a git-ignored line
grep -nxF '.nax/' .gitignore && echo "WARN: blanket .nax/ in .gitignore untracks config+specs"
```

Confirm the `.gitignore` nax section is present (not the whole `.nax/` tree) and `.naxignore` starts with `.nax/`. See `ignore-files.md`.

## 8. Clean commit (always)

```bash
git status --short            # inspect index — there may be unrelated pre-staged work
git reset -q                  # unstage everything, then stage ONLY nax files
git add .nax/config.json .nax/mono/ constitution.md context.md .gitignore .naxignore   # the nax files you wrote
# JS/TS only, if you added parity scripts/tasks: also git add package.json turbo.json packages/*/package.json
git diff --cached --stat      # confirm scope before committing
```

Leave unrelated changes for the user; never bundle them into the nax-setup commit.
