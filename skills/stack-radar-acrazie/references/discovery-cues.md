# Discovery Cues (Language-Agnostic)

Use these cues to inspect an existing repository in read-only mode before
verifying external candidates. Filenames and examples below are discovery aids,
never hardcoded tool rankings or proof of obsolescence.

## 1. Repository topology & scoping signals

Inspect first to decide whether the repo is compact (scan directly) or large /
multi-workspace (present map and propose a focus):

- Root manifests and workspace definitions (`pnpm-workspace.yaml`,
  `package.json#workspaces`, `Cargo.toml` workspace, `pyproject.toml`
  workspaces/members, `go.work`, `nx.json`, `turbo.json`, `compose.yaml`).
- Distinct deployable units (frontend apps, backend services, shared packages,
  CLI binaries, docs sites).
- Rough dependency count and layer spread: if multiple independent apps or
  50+ direct dependencies span unrelated domains and the user's request is
  open, summarize the detected map and offer focused scopes.

## 2. Three inspection layers

### Layer 1 — Developer Tooling & DX
- **Package management & runtimes**: manifests, lockfiles (`package-lock.json`,
  `yarn.lock`, `pnpm-lock.yaml`, `bun.lock`, `uv.lock`, `poetry.lock`,
  `Cargo.lock`, `go.sum`, `composer.lock`), runtime pins (`.nvmrc`,
  `.node-version`, `.python-version`, `rust-toolchain.toml`, `engines`,
  `requires-python`).
- **Quality & static analysis**: linter, formatter, typechecker, dead-code or
  dependency-graph configs.
- **Build, bundle & test**: bundler/compiler configs, test runner configs,
  script orchestration, git hooks, CI workflow steps (read-only).

### Layer 2 — Application Libraries
- Direct dependencies grouped by capability: validation/schemas, HTTP/routing,
  state/data fetching, ORM/database drivers, date/time, logging/telemetry,
  serialization, CLI parsing, UI/styling primitives.
- Sample actual call sites and imports to distinguish heavily coupled core
  libraries from thin, localized usages (e.g., a library used in 2 files vs 200
  files changes adaptation effort dramatically).
- Identify overlapping libraries serving the same capability (e.g., two date
  libs or two HTTP clients) or dependencies replaceable by native runtime/Web
  APIs already supported by the repository's minimum runtime version.

### Layer 3 — Foundational Stack
- Core runtime and execution model (Node/Bun/Deno, CPython/PyPy, JVM, PHP-FPM,
  etc.).
- Core application framework and rendering/serving paradigm (SSR/SSG/SPA,
  monolith/API framework, meta-framework).
- Deployment and container constraints (`Dockerfile`, serverless configs,
  target OS/architecture) that constrain what is actually adaptable.

## 3. Cost & applicability signals

Always separate **production cost** from **dev/CI cost**:

| Dimension | Production signals | Dev / CI signals |
| :--- | :--- | :--- |
| **Weight / footprint** | Client bundle size, tree-shaking, transitive prod deps, binary/image size | `node_modules` / venv install size, cold cache install time |
| **Performance** | Startup/cold start, memory/RSS, request latency, runtime throughput | Lint/format/typecheck/build/test execution time |
| **Adaptability** | Runtime/engine support, peer dependencies, plugin ecosystem, migration path, call-site surface | Config translation effort, IDE/editor support, CI runner compatibility |
| **Health & risk** | Maintenance activity, release cadence, API stability, license, known security advisories | Breaking-change velocity, bus factor, ecosystem maturity |

Never infer obsolescence from package age or low commit frequency alone (mature,
stable libraries often have quiet histories). Always verify against official
documentation and current registry/release metadata.
