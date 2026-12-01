---
name: stack-radar-acrazie
description: >-
  Proactively scan an existing repository in read-only mode to surface modern,
  performant, and lightweight developer tooling, application library, and
  foundational stack opportunities genuinely adaptable to the codebase. Use for
  brownfield stack discovery and applicability triage; not for greenfield
  scaffolding, deep single-decision audits (use audit-repository-acrazie), or
  executing migrations and upgrades (use repo-modernizer-acrazie).
---

# Stack Radar / Acrazie

Scan an existing repository in read-only mode to discover modern, performant, and
lightweight opportunities across developer tooling, application libraries, and
foundational stack components. Separate pragmatic, immediately adaptable wins
from an ambitious horizon, discard false friends with evidence, and hand off
next steps cleanly without mutating the repository.

---

## Project loading boundary

Published-library defaults remain model-invocable within the requested task. An
explicit project kit or stricter current instruction takes precedence: propose
this skill from available metadata and wait for the user's explicit command
before reading its instructions. Apply the same gate to any handoff target
before reading or dispatching its instructions; one invocation never activates a
chain. Selection grants no installation, migration, file-write, PoC-execution,
or Git shipping authority.

---

## Scope, invariants, and three-role boundary

1. **Three-Role Boundary (ADR 0013)**:
   - **`stack-radar-acrazie`** owns proactive, width-first **Applicability Triage**
     in read-only mode across an existing repository.
   - **`audit-repository-acrazie`** owns deep, read-only evaluation of one
     bounded technical decision (target for `À auditer` / Layer 3 handoffs).
   - **`repo-modernizer-acrazie`** owns approval-gated execution of setup and
     tooling migrations (target for `Adoptable maintenant` tooling handoffs).
2. **Brownfield Only**:
   - Operate only on an existing repository with inspectable manifests,
     lockfiles, configuration, and source code. Do not use this skill for
     greenfield stack selection or scaffolding.
3. **Strict Read-Only Authority**:
   - Never install packages, modify lockfiles or configs, run isolated PoCs or
     benchmarks that mutate state, or commit changes.
   - Deliver the report in conversation by default. Write a snapshot file only
     if the user explicitly asks to save it, after confirming the destination
     path, and never commit it automatically.
4. **Three Active Layers, Language-Agnostic**:
   - **Layer 1 — Developer Tooling & DX**: package managers, linters,
     formatters, bundlers, typecheckers, test runners, build/analysis tools.
   - **Layer 2 — Application Libraries**: validation, HTTP/routing, state, data
     fetching, ORM/DB clients, date/time, utilities, UI primitives.
   - **Layer 3 — Foundational Stack**: runtimes, core application frameworks,
     rendering/server paradigms.
5. **Anti-Churn + Ambitious Horizon Balance**:
   - Never rely on hardcoded tool rankings or timeless "best tool" lists.
   - `Garder l'existant` is always a valid verdict; never recommend churn solely
     because an alternative is newer or more popular.
   - Distinguish **production costs** (delivered bundle, memory, startup,
     latency, transitive weight) from **dev/CI costs** (install, lint, build,
     test speed).
   - Keep **Pistes pragmatiques** strictly separated from the **Horizon
     ambitieux / Avant-garde** zone, and explicitly surface discarded **False
     Friends**.
6. **Mandatory Live Verification & Dependent-Step Suspension**:
   - Verify every changing technical claim (latest stable version, runtime and
     peer compatibility, maintenance status, license, deprecations, documented
     performance/weight characteristics) against current official sources
     (Context7, official documentation, package registries, GitHub releases).
   - If an official source is inaccessible or contradictory, apply
     **Dependent-Step Suspension**: mark that candidate `Non vérifié`, record
     the gap, never guess from model memory, and continue evaluating verifiable
     candidates.

---

## User decision format

When a user-owned choice is needed (such as scoping a large monorepo or
confirming an opt-in export path), use exactly four localized fields with
numbered options and one context-specific recommendation, never prefilling
consent:

```text
Current state: <verified repository context and unresolved choice>
Options:
1. <option and consequence>
2. <alternative and consequence>
Recommendation: option <N> — <short context-specific reason>.
Response: <await user choice>
```

---

## Workflow

### Step 1: Passive Repository Discovery & Adaptive Scoping

Read [references/discovery-cues.md](references/discovery-cues.md) before
inspecting.

1. Inspect the repository read-only: root layout, workspaces/monorepo
   structure, manifests, lockfiles, declared vs locked versions, runtime pins,
   linter/bundler/test/CI configs, and representative call sites.
2. Map what is currently in use across the 3 layers without mutating any file.
3. **Adaptive scoping**:
   - If the repository is compact or the user already specified a target scope
     (e.g., a workspace, layer, or subset), proceed directly to Step 2.
   - If the repository is large or multi-workspace and the request is open,
     present the detected map (workspaces and active layers) and ask the user
     which scope to prioritize using the four-field choice format before deep
     candidate verification.

### Step 2: Live Source Verification Across Active Layers

For each detected area where a modern, lighter, or faster alternative is worth
checking:

1. Check local applicability constraints first: runtime/engine versions,
   framework/plugin coupling, lockfile constraints, license compatibility, and
   call-site surface area.
2. Verify candidate facts against current official sources (Context7, official
   docs, registry metadata, release notes). Record exact source locator,
   version applicability, and check date.
3. Never treat upstream marketing benchmarks as observed project measurements;
   label them explicitly as upstream claims and note the measurement context.
4. When a source cannot be verified, mark the candidate `Non vérifié` and
   suspend its recommendation without blocking other verified areas.

### Step 3: Applicability Triage & Two-Zone Report

Read [references/triage-and-report.md](references/triage-and-report.md) and
classify every evaluated brick into one of four fixed verdicts (plus the
transversal `Non vérifié` status when verification is blocked):

- **`Adoptable maintenant`**: verified compatibility, concrete gain proportional
  to adaptation effort, manageable blast radius.
- **`À auditer`**: strong potential upside, but structural impact, Layer 3
  shift, or integration risk warrants a dedicated deep dive before deciding.
- **`Garder l'existant`**: current choice is already well-fitted or switching
  cost outweighs the gain.
- **`Écarté (Faux ami)`**: modern or popular candidate explicitly rejected for
  this repository due to incompatibility, immaturity, ecosystem gaps, or
  disproportionate churn.

Present the report in the user's language with two clearly separated zones:
1. **Pistes pragmatiques** (strict anti-churn criteria, ordered by value/effort).
2. **Horizon ambitieux / Avant-garde** (Layer 3 shifts and emerging modern
   alternatives surfaced even without acute pain, explicitly showing maturity,
   switching cost, and `À auditer` status).
3. **Faux amis écartés** and **Éléments à conserver**.
4. **Decisions, Evidence, and Limits** (verified sources with dates, unverified
   gaps, and explicit non-claims).

### Step 4: Handoffs & Opt-In Export

Propose concrete next steps without invoking mutations automatically:

- **`Adoptable maintenant` (Layer 1 tooling / setup)** → propose handoff to
  `repo-modernizer-acrazie` (respecting its loading boundary and approval gates).
- **`À auditer` (Layer 3 / structural / high-risk choices)** → propose handoff
  to `audit-repository-acrazie` with the exact bounded decision question.
- **`Adoptable maintenant` (simple Layer 2 library)** → propose a separately
  authorized implementation task (or `interview-acrazie` if requirements remain
  open).

Keep the report conversational by default. Only write a Markdown snapshot if the
user explicitly requests persistence; confirm the target path first and never
commit the file.
