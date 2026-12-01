# ADR 0013: Separate Stack Radar from Audit Repository and Repo Modernizer

## Status

Accepted by the user on 2026-12-01 (design interview rounds 1–3). Skill implementation awaits final shared-understanding confirmation.

## Context

Users often want a proactive, read-only scan of an existing repository to discover modern, performant, and lightweight tooling, application libraries, and foundational stack alternatives that are genuinely adaptable to their codebase—without already knowing which single dependency to question and without starting a migration.

Two existing skills sit adjacent to this workflow:
- `audit-repository-acrazie` evaluates one precise, bounded technical decision in depth (explicitly forbidding general repository audits).
- `repo-modernizer-acrazie` inspects an existing repository across six setup pillars and executes step-by-step migrations, codemods, validation gates, and atomic commits.

## Decision

Create a standalone, strictly partitioned skill named `stack-radar-acrazie` dedicated to brownfield, read-only **Applicability Triage** across three layers (developer tooling, application libraries, and foundational stack).

Maintain a strict three-role boundary:
- **`stack-radar-acrazie`**: proactive, width-first discovery and applicability triage in read-only mode, separating pragmatic picks from an **Ambitious Horizon** and explicitly discarding **False Friends**. No mutations, installations, or PoC execution.
- **`audit-repository-acrazie`**: deep, read-only evaluation of one bounded technical choice (receives handoffs from `stack-radar-acrazie` for structural, Layer 3, or high-risk `À auditer` candidates).
- **`repo-modernizer-acrazie`**: approval-gated execution of repository setup and tooling migrations (receives handoffs from `stack-radar-acrazie` for `Adoptable maintenant` tooling upgrades).

## Considered Options

1. **Extend `repo-modernizer-acrazie`** with a read-only discovery mode covering application libraries and foundational stack shifts. Rejected because it blurs a migration executor with proactive cross-layer discovery and dilutes its 6-pillar setup focus.
2. **Relax `audit-repository-acrazie`'s narrow-scope invariant** to allow broad repository scans. Rejected because it compromises the depth and bounded-decision contract that keep `Audit Record` outputs focused and decision-grade.

## Consequences

- Each skill keeps a single, unambiguous job-to-be-done with documented mutual exclusions and clean handoffs.
- `stack-radar-acrazie` must enforce live verification against current official sources (`Dependent-Step Suspension` when unavailable) and zero hardcoded tool rankings so recommendations never rely on stale model memory.
- Cross-skill documentation, catalog metadata, and invocation policies must reflect the three-way boundary when `stack-radar-acrazie` is implemented.
