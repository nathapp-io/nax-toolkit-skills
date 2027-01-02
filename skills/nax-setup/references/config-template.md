# `.nax/config.json` templates

**Resolve every command from the detected language** — see `references/language-matrix.md` (the SSOT for per-language `test`/`build`/`typecheck`/`lint`, `testFilePatterns`, gate flags, and output-format knobs). These templates show how to *assemble* what you find there. Omit `"models"` to inherit tiers from global `~/.nax/config.json`.

Notation: `<pm>` = JS package-manager run prefix (`bun run`/`npm run`/`pnpm run`/`yarn`), used **only when the language is JS/TS**. For Python/Go/Rust the commands are toolchain-direct (no `<pm>`).

---

## A. Single-package repo (no orchestrator, no mono configs)

Commands call the language's toolchain/scripts directly. This is the whole setup — there is no `.nax/mono/`. The skeleton below is language-neutral; **fill `quality.commands` (and leave unset the gates the language has none for), the `lintOutput.format` knob, `review.checks`/`commands`, and `testFilePatterns` from the language matrix.**

> Never write `quality.requireTypecheck` / `requireLint` / `requireTests` — they were removed from nax and are rejected at parse time. A gate is disabled by having no command.

```jsonc
{
  "name": "<repo-name>",
  "version": 1,
  "quality": {
    "commands": {
      // fill ONLY the gates that exist for this language; omit the rest
      "test": "<from matrix>",
      "testScoped": "<from matrix, with {{files}}; omit for cargo>",
      "typecheck": "<from matrix, or omit if language has none>",
      "lint": "<from matrix>"
    },
    "lintOutput": { "format": "auto" }         // matrix: "text" for Go/Rust/Python
  },
  "review": {
    "enabled": true,
    "checks": ["build", "typecheck", "lint", "semantic", "adversarial"],  // include ONLY checks whose command you set below
    "commands": {
      "build": "<from matrix, or omit if none>",
      "typecheck": "<from matrix, or omit if none>",
      "lint": "<from matrix>"
    }
  },
  "context": {
    "fileInjection": "keyword",
    "featureEngine": { "enabled": true, "budgetTokens": 2048 },
    "v2": { "enabled": true, "minScore": 0.1, "rules": { "allowLegacyClaudeMd": false } }
  },
  "plan": { "model": "balanced", "mode": "refine", "specGuard": true },
  "precheck": { "storySizeGate": { "enabled": true, "maxAcCount": 15, "maxBulletPoints": 15 } },
  "execution": { "smartTestRunner": { "testFilePatterns": ["<from matrix>"] } }
}
```

### Worked single-package examples

**TypeScript (npm, jest):**
```jsonc
"quality": {
  "commands": {
    "test": "npm run test", "testScoped": "npx jest {{files}} --passWithNoTests",
    "typecheck": "npm run type-check", "lint": "npm run lint"
  },
  "lintOutput": { "format": "auto" }
},
"review": { "enabled": true, "checks": ["build","typecheck","lint","semantic","adversarial"],
  "commands": { "build": "npm run build", "typecheck": "npm run type-check", "lint": "npm run lint" } },
"execution": { "smartTestRunner": { "testFilePatterns": ["**/*.spec.ts"] } }
```

**Go (single module, golangci-lint):** no `typecheck` gate; build IS the typecheck; vet folds into lint.
```jsonc
"quality": {
  "commands": {
    "test": "go test ./...",
    "testScoped": "sh -c 'go test $(for f; do dirname \"./$f\"; done | sort -u)' sh {{files}}",
    "lint": "golangci-lint run"
  },
  "lintOutput": { "format": "text" }
},
"review": { "enabled": true, "checks": ["build","lint","semantic","adversarial"],
  "commands": { "build": "go build ./...", "lint": "golangci-lint run" } },
"execution": { "smartTestRunner": { "testFilePatterns": ["**/*_test.go"] } }
```

**Python (uv, pytest, mypy, ruff):** prefer the `uv run` prefix; no build gate for a source-run lib.
```jsonc
"quality": {
  "commands": {
    "test": "uv run pytest", "testScoped": "uv run pytest {{files}}",
    "typecheck": "uv run mypy src", "lint": "uv run ruff check"
  },
  "lintOutput": { "format": "text" }
},
"review": { "enabled": true, "checks": ["typecheck","lint","semantic","adversarial"],
  "commands": { "typecheck": "uv run mypy src", "lint": "uv run ruff check" } },
"execution": { "smartTestRunner": { "testFilePatterns": ["**/test_*.py","**/*_test.py"] } }
```

**Rust (cargo):** build/check IS the typecheck; clippy is lint. No `testScoped`: cargo takes no test files, so every scoped run is the full suite.
```jsonc
"quality": {
  "commands": {
    "test": "cargo test",
    "lint": "cargo clippy"
  },
  "lintOutput": { "format": "text" }
},
"review": { "enabled": true, "checks": ["build","lint","semantic","adversarial"],
  "commands": { "build": "cargo build", "lint": "cargo clippy" } },
"execution": { "smartTestRunner": { "testFilePatterns": ["**/tests/**/*.rs","**/src/**/*.rs"] } }
```

---

## B. Monorepo (orchestrator- or workspace-driven)

Root commands drive the workspace. **JS/TS:** prefer root passthrough scripts for build, typecheck and lint. `test` names the orchestrator itself, as nax must see `turbo` or `nx` in it to keep test files away from it. **Go/Rust:** the toolchain spans the workspace natively (`go test ./...`, `cargo test --workspace`). Per-package overrides live in `.nax/mono/` (see `mono-config-template.md`) — detect each package's language independently.

```jsonc
{
  "name": "<repo-name>",
  "version": 1,
  "quality": {
    "commands": {
      "test": "<pm-dlx> turbo test",                    // or "<pm-dlx> nx run-many -t test" / "go test ./..." / "cargo test --workspace"
      // no testScoped for turbo/nx/cargo: the per-package overrides scope. A Go root takes the form from the matrix.
      "typecheck": "<pm> run type-check",               // omit if no package has a typecheck gate
      "lint": "<pm> run lint"
    },
    "lintOutput": { "format": "auto" }
  },
  "review": {
    "enabled": true,
    "checks": ["build", "typecheck", "lint", "semantic", "adversarial"],
    "commands": {
      "build": "<pm> run build",
      "typecheck": "<pm> run type-check",
      "lint": "<pm> run lint"
    }
  },
  "context": {
    "fileInjection": "keyword",
    "featureEngine": { "enabled": true, "budgetTokens": 2048 },
    "v2": { "enabled": true, "minScore": 0.1, "rules": { "allowLegacyClaudeMd": false } }
  },
  "plan": { "model": "balanced", "mode": "refine", "specGuard": true },
  "precheck": { "storySizeGate": { "enabled": true, "maxAcCount": 15, "maxBulletPoints": 15 } },
  "execution": { "smartTestRunner": { "testFilePatterns": ["<from matrix>"] } }
}
```

---

## Config-only shape (non-invasive, either layout)

When you must NOT add scripts. Wire only commands that already exist; turn off gates whose command is missing. Example (JS where `build` already runs `tsc`, so no separate typecheck):

```jsonc
{
  "name": "<repo-name>",
  "version": 1,
  "quality": {
    "commands": { "test": "<test cmd>", "lint": "<lint cmd>" }
  },
  "review": {
    "enabled": true,
    "checks": ["build", "lint", "semantic", "adversarial"],
    "commands": { "build": "<build cmd>", "lint": "<lint cmd>" }
  },
  "execution": { "smartTestRunner": { "testFilePatterns": ["<from matrix>"] } }
}
```

---

## Scripts to add for full parity — JS/TS ONLY

Go/Rust/Python have **no scripts to add** — their toolchain commands already exist; wire nax straight to them (or to `make` targets). For JS/TS:

Single repo — root `package.json`; Monorepo — every member `package.json`:
```jsonc
"type-check": "tsc --noEmit -p tsconfig.json"
```

Monorepo ONLY — `turbo.json` tasks + root passthrough scripts:
```jsonc
// turbo.json tasks
"type-check": { "dependsOn": ["^build"], "outputs": [] },
"test:cov":   { "dependsOn": ["^build"], "outputs": ["coverage/**"] }
// root package.json
"type-check": "turbo type-check",
"test:cov":   "turbo test:cov"
```
