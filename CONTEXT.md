# Acrazie Skills Context & Domain Glossary

This document defines the ubiquitous language and domain vocabulary across the skills repository.

## Repository CI/CD Ownership

**Repository CI/CD Owner**:
The specialist `ci-cd-acrazie`, owning substantial pipeline design,
repair, modernization and explicitly authorized delivery operations for one repository,
independently of language or CI provider.
*Avoid*: Jenkins-only orchestrator, platform administrator, universal deployment permission.

**CI/CD Technical Reference**:
Knowledge scoped to a detected tool, application stack or deployment interface,
used by the CI/CD owner rather than exposed as another independently invocable skill.
*Avoid*: Stack specialist skill, plugin, executable adapter engine.

**CI/CD Operation Envelope**:
An independently authorized bounded operation or sequence identifying its target,
submitted data, permitted effects, checks and validity conditions; it is distinct
from pipeline-edit approval and technical execution capability.
*Avoid*: Automatic consent from pipeline creation, unrestricted production access.

## Skill Invocation & Authorization

**Skill Selection**:
The choice of a matching specialist for the current requested task, made by the user or agent. It does not authorize a new objective or the specialist’s actions.
*Avoid*: Execution approval, unrestricted autonomy.

**Skill Loading Confirmation**:
The user's consent to read and activate the instructions of a named skill or announced skill chain, distinct from approval of the work or its restricted actions.
*Avoid*: Automatic consent from a natural-language task, shipping permission.

**Announced Skill Chain**:
A bounded set of named skills and conditional dependencies disclosed for the current task; in explicit project kits, disclosure does not activate any member.
*Avoid*: Unrestricted orchestration, activation consent for dependencies.

**Explicit Project Kit**:
A project-local engineering kit whose installed skills require separate explicit user invocation, distinct from the published library's invocation defaults.
*Avoid*: Filesystem sandbox, globally disabled skills, automatic confirmed chain.

**Scope Approval**:
The user’s acceptance of the task boundary, intended outcome, and applicable criteria, distinct from choosing a skill.
*Avoid*: Skill invocation, publication permission.

**Action Authorization**:
Permission for a specific restricted action under applicable user and repository rules, separate from skill selection and scope approval.
*Avoid*: Automatic permission from skill activation.

**Explicit-Only Campaign**:
A persistent feedback workflow started only through deliberate activation of `skill-refiner-acrazie`, not inferred from a complaint about a skill.
*Avoid*: Ordinary task-matching specialist.

## Subagent Model Selection

**Homogeneous Lot**:
A bounded group of subagents sharing the same role, mission/scope, risk level, and
selected model for the current authorized workflow.
*Avoid*: All future agents, all agents using one provider.

**Model Validation**:
The user's explicit acceptance of a model for a stated homogeneous lot, distinct
from approval of a task, review, or delegation.
*Avoid*: Recommended option, implicit inheritance, plan approval alone.

**Recommended Model Option**:
The single proposed model choice judged most suitable for a lot's work among the
verified available options, not a universal provider ranking.
*Avoid*: Always cheapest, fixed two-tier downgrade.

## Skill Lifecycle & Refinement

**Skill Refiner**:
The interactive feedback workflow (`skill-refiner-acrazie`) that observes real skill usage, records append-only journals under `.skill-refiner/`, and updates living Architectural Decision Records (ADRs).
*Avoid*: Skill Improver (deprecated legacy name).

**Audit Record**:
A formal, read-only technical evaluation artifact created under `docs/audits/` via `audit-repository-acrazie`.

## Complementary Development Skills

**Usage-led Product Critique**:
A recommendation-only assessment of an existing product's features and codebase against user needs, verifiable benefits, simplicity, and total cost. It distinguishes reasons to retain, simplify, retire, or replace existing behavior from focused technical audits and tooling migrations.
*Avoid*: Modernization for its own sake, implementation workflow, general code review.

**Interview Foundation**:
The reusable `interview-acrazie` skill that clarifies user-owned decisions and produces an approved Task Contract without executing the task.
*Avoid*: Development orchestrator, feature implementer.

**Harness Executor**:
The capable execution context realizing an independently authorized Task Contract when no separate specialist protocol is needed, with criterion-linked final-snapshot evidence and recorded independent-review choice.
*Avoid*: Interview implementation, automatic specialist activation, authority inferred from outcome approval.

**Test Retrofitter**:
The `test-retrofitter-acrazie` skill for adding automated evidence to existing untested or insufficiently tested behavior, distinct from implementing or correcting functionality.
*Avoid*: Feature builder, bug fixer, CI migrator.

**Task Contract**:
The shared, approved outcome record used by the Interview Foundation and its callers, defining scope, observable success criteria, decisions, and expected evidence, with actual delivery evidence recorded separately.
*Avoid*: ADR, interview transcript, implementation plan.

**Independent Skill**:
A specialist that owns one complete, bounded workflow rather than another specialist's subtask; independence does not prohibit explicit dependencies.
*Avoid*: Dependency-free skill, universal executor.

**Mandatory Skill Dependency**:
A named complementary skill whose successful result is a prerequisite for a defined workflow step, either always or under an explicit condition.
*Avoid*: Recommended reference, optional helper.

**Optional Skill Complement**:
A named capability that may enrich a workflow without automatically blocking it when unavailable.
*Avoid*: Mandatory dependency, silent substitution.

## Repository Engineering Activation

**Engineering Activation**:
The approved adoption of a selected engineering skill kit and its repository-specific agent policy in an existing or newly initialized project.
*Avoid*: Mandatory scaffolding, global contributor linking.

**Engineering Skill Kit**:
An adaptable selection of available engineering skills and disclosed dependencies chosen for one project's needs.
*Avoid*: Universal mandatory bundle, unimplemented capability.

**Repository Action Policy**:
The user's approved repository-specific classification of delivery actions as forbidden, confirmation-required or conditionally preauthorized.
*Avoid*: Tool capability, permission granted by a skill.

**Conditional Preauthorization**:
An explicit repository-scoped grant covering identified actions, destinations and required checks before individual operations are proposed.
*Avoid*: Unrestricted autonomy, bypass of protections, consent from an unapproved policy edit.

## Modernization Commit Discipline

**Approved Modernization Commit Strategy**:
The binding agreement for a scoped modernization, combining the target repository's Git policy with the agreed coherent migration units and their acceptance conditions.
*Avoid*: Optional commit recommendation, universal Git convention.

**Validated Migration Checkpoint**:
A committed modernization state identified by its revision and evidence that the agreed checks passed for that exact content.
*Avoid*: Latest commit, assumed-green HEAD, unverified rollback target.

## Verification & Migration Discipline

**Adversarial Review**:
A split-context evaluation role, separate from the implementer, that seeks demonstrated introduced bugs, regressions, violations of authoritative requirements, resource hazards, concurrency flaws, semantic drift, and incomplete workarounds in affected behavior.
*Avoid*: General code review, PR summarizer, peer review.

**Semantic Drift**:
Subtle runtime divergence between syntactically similar constructs across languages, runtimes, or APIs (e.g. macro erasure in release builds, eager argument evaluation in fallbacks, truncation vs flooring).
*Avoid*: Type error, compile error, syntax mismatch.

**Proof of Flaw**:
A concrete execution scenario, edge-case input, or state trace provided by an Adversarial Reviewer that conclusively demonstrates why a proposed change fails, without prescribing the implementation patch.
*Avoid*: Fix suggestion, code recommendation.

**Mechanical Port**:
A source-to-target language code porting discipline prioritizing 1:1 structural and syntactic mirroring over premature idiomatic refactoring, validated against an existing agnostic test oracle.
*Avoid*: Rewrite from scratch, architectural redesign, incremental hybrid migration.

**Test Oracle Invariant**:
A mandatory pre-condition for mechanical porting requiring a language-independent or black-box test suite to exist and pass against the source implementation before code migration begins, preventing unverified functional drift.
*Avoid*: Synthetic ad-hoc testing, post-hoc test generation.

**Paradigm Mapping**:
A systematic pre-translation matrix documenting the foundational semantic translations between source and target languages across four dimensions: memory/lifecycle, error handling, concurrency, and type systems/nullability.
*Avoid*: Informal migration notes, syntax cheat sheet.

**Diagnostic Work Queue**:
A structured, persisted partition of compiler or linter diagnostic outputs (e.g. JSON/SARIF or POSIX error dumps) grouped by module or crate, dispatched to parallel worker agents without redundant whole-workspace recompilation.
*Avoid*: Interactive compiler debugging, trial-and-error recompilation loop.

**Isolated Worker Guardrails**:
Operational constraints placed on parallel coding sub-agents prohibiting workspace-wide mutations (`git stash`, `git reset`, un-scoped checkouts) and slow root build commands within inner iteration loops.
*Avoid*: Uncoordinated git operations, agent stepping.

## Runtime & Memory Diagnostics

**Memory Leak Diagnostician**:
The specialist skill `memory-leak-diagnostician-acrazie` dedicated to isolating monotonic heap and RSS growth, mapping GC retainer trees, and generating surgical un-retention patches.
*Avoid*: Static linter, feature builder, generic debugger.

**Retainer Tree**:
The directed acyclic graph of strong references extending from a Garbage Collection root (global scope, timer, DOM node, captive lexical scope) to a target live object, preventing its reclamation by the GC.
*Avoid*: Call stack, dependency graph, heap profile.

**Un-Retention Patch**:
A minimal structural code change that severs an anchor reference (e.g. unbinding closures, RAII disposal, once listeners, WeakRef/WeakMap) without altering functional domain logic.
*Avoid*: Functional rewrite, garbage collector tuning, blind cache clearing.

## Script Portability & Shell Hardening

**Script Portability**:
A conditional selected-script assessment under `audit-repository-acrazie`: trace preserved behavior and target OS/shell/runtime/runner proof, then recommend a separately authorized executor handoff. Audit remains read-only.
*Avoid*: Macro-toolchain modernizer, Jenkins pipeline specialist.

**Polyfill Purge**:
An optional removal decision for a selected compatibility helper only when fitting native or installed capabilities demonstrably preserve required behavior and target compatibility. Retention is valid; runtime migration and blanket removal are not implied.
*Avoid*: Dependency update, arbitrary package pruning.

**In-Process Shell**:
Shell execution that parses and evaluates commands directly within the runtime without spawning OS subshells (`sh -c`, `cmd.exe`), eliminating process startup latency and kernel context switches.
*Avoid*: Child process execution, subprocess wrapper.

## Documentation & Deployment Platform

**Skills Documentation Site**:
The Astro-powered documentation portal located in `site/` and built with Bun, compiled into a containerized static site served by an unprivileged Nginx process on port 8080 (`skills.acrazie.dev`).

**Site UI Chrome**:
The localized navigational, filtering, search, and layout elements of the Skills Documentation Site presented in the user's selected language.
*Avoid*: Application skin, site chrome.

**Browser Color Scheme**:
The user-agent and operating system display preference (`prefers-color-scheme: light` or `dark`) governing the client chrome (tab strip, window frame), independent of the site's fixed dark visual aesthetic.
*Avoid*: Site theme, site dark mode.

**Brand Mark**:
The four-bar horizontal geometric glyph representing the Acrazie identity, rendered with `fill="currentColor"` in UI components and adaptive contrast in favicons.
*Avoid*: Skills logo, hamburger icon.

**Adaptive Favicon**:
The dual-file SVG favicon strategy (`site/public/favicon.svg` and `site/public/favicon-dark.svg`) synchronized via a client-side `matchMedia` listener, rendering the Brand Mark in `#151515` on light browser chrome and `#fafafa` on dark browser chrome over 100% transparent backgrounds without container chrome or DOM-level `.ico` references.
*Avoid*: Static favicon, themed icon container, internal SVG media queries.

**Skill Catalog Metadata**:
The localized high-level properties of a skill (display title, category, concise summary) used for discovery and browsing on the portal.
*Avoid*: Prompt copy, skill specification.

**Skill Specification**:
The authoritative, untranslated agent instructions and domain references (`SKILL.md`, `references/*.md`) executed by AI coding agents.
*Avoid*: Documentation markdown, website copy.

**Dokploy Application Service**:
The containerized service hosted on the Netcup VPS, connected to Traefik via `dokploy-network` and routed through the Cloudflare Tunnel wildcard.

**Dokploy Deployment Webhook**:
The protected endpoint (`deploy.acrazie.dev`) authenticated via Cloudflare Zero Trust Service Token headers (`CF-Access-Client-Id` and `CF-Access-Client-Secret`), triggered by the GitHub Actions `deploy-production` job only after CI validation succeeds.
*Avoid*: Enabling Auto Deploy in Dokploy UI (which would bypass CI tests).

## GitHub Administration

**GitHub Administration**:
The bounded management of GitHub.com repository settings and personal Developer Settings, distinct from repository initialization and engineering activation.
*Avoid*: Organization administration, unrestricted account management.

**Settings Coverage Catalog**:
The inventory of GitHub settings families and their documented capabilities, distinct from proof that every setting was inspected or can be automated.
*Avoid*: Universal settings API, exhaustive verified configuration.

**Approved Action Batch**:
A finite set of individually identified changes whose targets, proposed values and consequences the user has explicitly accepted.
*Avoid*: Permanent authorization, inferred approval from a blueprint title.

**App Registration**:
The owned GitHub App or OAuth App definition, distinct from its installation or a user's authorization grant.
*Avoid*: Installed integration, token.

**App Installation**:
The grant of a GitHub App's permissions to a selected account and repository set, distinct from ownership of its registration.
*Avoid*: App creation, OAuth user authorization.

**Credential Lifecycle**:
The creation, replacement, verification and revocation of an App credential or personal access token, distinct from configuration of an App registration.
*Avoid*: Permission escalation, secret disclosure.

## Portable Skill Practice

**Version-Applicable Evidence**:
A traceable technical fact checked against documentation for the project's version
or proposed target, with its applicability and verification limits recorded.
*Avoid*: Latest documentation by default, remembered fact, universal compatibility proof.

**Dependent-Step Suspension**:
Pausing only a decision or action whose required fact remains unverified while
continuing authorized work independent of that fact.
*Avoid*: Global task cancellation, permission to proceed on model memory.

**Skill Reproducibility**:
Repeatable required steps, traceable decisions, observable criteria and stable
output structure across skill executions.
*Avoid*: Guaranteed identical wording or results across models and harnesses.

## Static Vector Design

**Static Vector Asset**:
An editable vector composition whose geometry and typography communicate a stable
visual result, including a mark, icon, banner or social preview. Its target governs
small-size recognition, color behavior, readability, crop and requested output formats.
*Avoid*: Animated scene, whole application interface, raster illustration.

**Contextual Design Reference**:
Optional visual vocabulary or a target-specific verification guide used only when
its conditions match the brief. It provides principles or questions to investigate,
not a mandatory layout, style, concept quota or proof of current platform support.
*Avoid*: Fixed recipe, copied example, universal compatibility certification.

## Stack Radar

**Stack Radar**:
The read-only brownfield scanning skill (`stack-radar-acrazie`) that proactively surfaces modern, performant, and lightweight tooling, application libraries, and foundational stack opportunities adapted to an existing repository, without mutating files or replacing focused audits or migrations.
*Avoid*: General repository audit, static tool ranking, automated migrator.

**Applicability Triage**:
A width-first classification of detected stack opportunities by local compatibility, verified impact, and adaptation effort, routing structural or high-risk choices to `audit-repository-acrazie` and tooling migrations to `repo-modernizer-acrazie`.
*Avoid*: Exhaustive per-dependency comparison matrix, hype-driven replacement.

**Ambitious Horizon**:
A separate report zone in Stack Radar surfacing foundational stack shifts or emerging modern tools even without acute repository pain, explicitly marked with maturity, switching cost, and an audit-required status.
*Avoid*: Quick win, default migration recommendation, unverified hype.

**False Friend**:
A modern or popular package, tool, or stack alternative explicitly discarded during Applicability Triage because local compatibility, maturity, or switching cost makes it unsuitable for the target repository.
*Avoid*: Silent omission, obsolete dependency.
