# Hub Schemas and Storage Layout

Store the planner hub in a plain local Markdown folder outside code
repositories so invoking the skill from any repository opens the same cockpit.
Never write tokens, API keys, credentials, or expanded secret environment
variables into any file below.

## Canonical tokens vs localized prose

Write headings, task descriptions, and recaps in the user's language, but keep
**all machine-parsed tokens strictly in canonical English** so state parsing
never breaks across languages or sessions:
- YAML frontmatter keys **and** enum values: `date`, `status` (`open | closed`),
  `mode` (`full | express`), `sheet_type` (`workday | isolated`),
  `daily_thread`, `projects`, `language`, `tracker_default`,
  `morning_mode_default` (`full | express`), `updated_at`, `week`, `range`,
  `days_tracked`, `days_closed`.
- Table status, scope, and tool tokens: `active | paused`,
  `assigned | all-open | none`, `enabled | disabled | unavailable`,
  `global | harness:<id> | project:<name>`, `none`, `transverse`,
  `watching | proposed | mitigated | declined`, `active | rolled_back`.
- Inline markers and references: `[ ]`, `[-]`, `[x]`, `[>]`, `[~]`,
  `[carry: N]`, `(revisit: YYYY-MM-DD)`, `*(parked -> BACKLOG.md)*`,
  `*(parked -> GitHub)*`, `*(deferred — P1/meetings)*`, `owner/repo#N`,
  `owner/repo PR #N`, and the 7 canonical blocker tags defined in
  [review-and-evolution.md](review-and-evolution.md).

## Cross-OS hub path resolution & sandbox fallback

Resolve `<home>` and any leading `~` to an absolute path before calling file
tools or passing paths to `git -C`.

1. Check the pointer config file:
   - macOS / Linux: `${XDG_CONFIG_HOME:-$HOME/.config}/daily-planner-acrazie/config.yaml`
   - Windows: `%APPDATA%\daily-planner-acrazie\config.yaml`, then
     `<home>\.config\daily-planner-acrazie\config.yaml`
   - If the pointer exists, read `hub_path` (plus any optional `local_paths`
     overrides for multi-machine repos). If `hub_path` is unreadable,
     corrupted, or missing on disk, **stop and ask the user**—do not silently
     re-run Mode 1.
2. If no pointer file exists, check `<home>/daily-planner/PROFILE.md`.
3. When switching back to the default `<home>/daily-planner/` path during
   recalibration, update or delete `config.yaml` so an old pointer cannot
   override the default.
4. **Non-repo guard**: before creating or writing to `<target>`, walk up to the
   nearest existing directory (`<nearest_existing_dir>`) when `<target>` does
   not exist yet, and run `git --no-optional-locks -C '<nearest_existing_dir>'
   rev-parse --is-inside-work-tree` (passing the expanded absolute path in
   literal single quotes with internal `'` escaped as `'\''`, or via direct
   argv) so it never fails open with exit 128 or expands shell syntax. Refuse
   any application Git repository (allow a dedicated private notes Git repo
   only when the hub itself is its root and explicitly chosen by the user), and
   refuse `$HOME` / `%USERPROFILE%` root or `/tmp` / `%TEMP%`.
5. **Sandbox fallback**: if the current harness blocks reading/writing outside
   the active workspace, explain the sandbox limit clearly and ask the user to
   grant access, supply a permitted path, or copy-paste the proposed Markdown
   output (never claim a file was written if it was not).

### Pointer file schema (`config.yaml`)

```yaml
hub_path: /absolute/path/to/daily-planner
local_paths: # optional per-machine overrides for synced private-Git hubs
  owner/repo: /local/machine/path/to/repo
  my-local-project: /local/machine/path/to/non-github-repo
```

Key lookup order for `local_paths`: match `Tracker / Repo` (`[HOST/]owner/repo`)
first; if the project is local-only or non-GitHub, match `Project` (`<name>`).
Do **not** store `hub_path` inside `PROFILE.md` (keeps the hub portable if
versioned in a private Git repository across machines).

## Directory layout

```text
<hub_path>/
├── PROFILE.md
├── BACKLOG.md
├── BLOCKERS.md
├── days/
│   └── YYYY-MM-DD.md
└── reviews/
    └── YYYY-Www.md   # ISO 8601 week-year (%G-W%V)
```

## Task status legend

The Markdown body is the **single source of truth**—do not duplicate derived
counters in YAML frontmatter. Keep **one occurrence per task** on a day sheet.

| Marker | Meaning | Rules |
| :--- | :--- | :--- |
| `[ ]` | `todo` | Planned, not started |
| `[-]` | `in_progress` | Actively underway |
| `[x]` | `done` | Completed |
| `[>]` | `carried_over` | Leaves this sheet for a future workday; increment `[carry: N]` only when transitioning from `[ ]`/`[-]` to `[>]` (never re-increment existing `[>]` lines) |
| `[~]` | `invalidated` | Already done, obsolete, or intentionally dropped — mutate in place and append `*Reason: ...*` |

- **Parked items (canonical form)**: when parking a task out of daily rotation
  into `BACKLOG.md` or GitHub Issues, mutate the line in place to
  `[~] <task> *(parked -> BACKLOG.md)*` or `[~] <task> *(parked -> GitHub)*`.
  These lines are neither re-imported as `[>]` nor counted as `invalidated` in
  Mode 5.
- **External references**: reference project issues as `owner/repo#42` and PRs
  explicitly as `owner/repo PR #42` so issue and PR numbers never collide.

## PROFILE.md template

```markdown
---
language: en
tracker_default: github-gh
morning_mode_default: full
updated_at: YYYY-MM-DD
---

# Daily Planner Profile

## Active Projects

| Project | Local path | Tracker / Repo | Issues scope | Context | Scan | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `<name>` | `~/code/<repo>` | `[HOST/]owner/repo` | `assigned` | `work` | `active` | Optional hybrid note e.g. `issues: linear:ENG` |

- Only rows marked `active` are scanned during morning discovery. Mark inactive
  repos `paused` instead of deleting history; use `Local path: none` for
  remote-only projects.
- `Issues scope`: `assigned` (team repos), `all-open` (solo repos), or `none`
  (skips `gh issue list`, useful for hybrid repos tracked in Linear/Jira).
- `Context`: optional privacy boundary tag (e.g., `work`, `client-a`, `oss`) to
  prevent cross-context leakage in issues, handoffs, and digests.

## Companion Skills

Map abstract functional roles to whatever skills or commands you actually use
in your harness (discovered at onboarding, editable anytime, preserved across
updates of this skill). Set `none` if unused.

| Role | Skill / Command | Scope | Notes |
| :--- | :--- | :--- | :--- |
| Task specification / framing | `<installed skill or none>` | `global` | Optional usage note |
| Bounded technical audit | `<installed skill or none>` | `global` | |
| Workflow / multi-agent planning | `<installed skill or none>` | `global` | |
| Delegated design exploration | `<installed skill or none>` | `global` | |
| Application Git shipping | `<installed skill or none>` | `global` | |
| Coding-harness diagnostics | `<installed skill or none>` | `global` | |

**Scope resolution rules**:
- Users may add custom rows or overrides using `global`, `harness:<id>`, or
  `project:<name>`.
- Resolve matching rows strictly for the active target with precedence:
  `project:<target>` > `harness:<current>` > `global`. Never match a row scoped
  to a different project or a different harness.
- A more specific row set to `none` disables any less specific fallback. If no
  skill is mapped (or resolved to `none`), redirect generically by role without
  inventing a skill name.

## Work Rhythm & Blocks

- Flexible blocks: Morning / Afternoon (adapt to preference)
- Recurring fixed meetings or focus windows: <optional summary>
- Morning style: Active co-construction (~10–15 min) unless `morning_mode_default: express`
- Backup / sync note: <e.g., local only or private Git repo; never public or org-internal>

## Connected Tools & Discovery

- Local Git inspection: `enabled` / `disabled`
- GitHub CLI (`gh`): `enabled` / `unavailable` (never store tokens here)
- Calendar connector: `none` (ask daily) / `<tool or MCP name>`
- Additional trackers: `none` / `<tool or MCP name>`

## Learned Setup Rules

- YYYY-MM-DD: <approved reversible rule derived from recurring blockers>
```

## days/YYYY-MM-DD.md template

```markdown
---
date: YYYY-MM-DD
status: open
mode: full
sheet_type: workday
daily_thread: "<single main outcome or reactive focus for the day>"
projects:
  - owner/repo
---

# YYYY-MM-DD — Daily Plan

## Daily Thread
<One sentence describing the main outcome (or reactive focus on P1/meeting-packed days).>

## Meetings & Fixed Blocks
- HH:MM–HH:MM — <meeting or fixed commitment> (or "None reported")

## Key Priorities (0–3)
- [ ] **<Broad task intent>** — `owner/repo#42` *(optional `[carry: N]`)*
- [ ] **<Broad task intent>** — `transverse`

## Secondary & Maintenance
- [ ] <PR review, small cleanup, admin>

## Flexible Blocks
- **Morning:** <macro focus>
- **Afternoon:** <macro focus>

## Unplanned Work & Live Adjustments
- [x] <work completed outside the morning plan> (HH:MM) — `owner/repo`
- [-] <urgent incident currently underway> (HH:MM) — `owner/repo`
- HH:MM — *Pivot:* <short note on plan adjustment>

## Blockers Encountered
- `[tag]` (`project`) — <1-line description and impact>

## End-of-Day Recap
- **Accomplished:** <factual summary of completed planned + unplanned work>
- **Carried over / Parked / Invalidated:** <concise disposition summary>
- **Notes for tomorrow:** <short continuity cue>
```

Keep `projects:` synchronized with the projects actually referenced on the
sheet. Use `sheet_type: isolated` for ad-hoc weekend, holiday, paused-rotation,
or unreconciled skipped-morning sheets (Mode 3 / Mode 4) so they never break
the prior `workday` carry-over chain; promote a skipped-morning sheet to
`sheet_type: workday` only once Mode 2 or Mode 4 reconciles the prior
`workday`'s `[>]` items.

## BACKLOG.md template

Reserve `BACKLOG.md` for upcoming short-term deadlines, non-GitHub transverse
tasks, waiting items with revisit dates, and parked ideas—never mirror GitHub
Issues here.

```markdown
---
updated_at: YYYY-MM-DD
---

# Transverse Backlog & Upcoming Deadlines

## Upcoming / Deadlines (max 3–5)
- YYYY-MM-DD — `<project or transverse>` — <demo, release freeze, milestone>

## Active Transverse Tasks
- [ ] <task not belonging to a code repository> *(added: YYYY-MM-DD)*

## Waiting / Parked
- [ ] <item waiting on external input> *(revisit: YYYY-MM-DD)* — `<project>`
- [ ] <parked idea or deferred item> *(added: YYYY-MM-DD, parked from: YYYY-MM-DD)*
```

## BLOCKERS.md template

```markdown
---
updated_at: YYYY-MM-DD
---

# Blockers & Setup Evolution

## Recurring Patterns Watchlist

| Tag | Pattern | Occurrences (30d) | Last seen | Status | Status date |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `<tag>` | `<short recurring cause>` | `1` | `YYYY-MM-DD` | `watching` | `YYYY-MM-DD` |

Allowed `Status` values: `watching | proposed | mitigated | declined`.

## Blocker Log

- **YYYY-MM-DD** | `[tag]` | `<project or transverse>` | <concise description and impact>

## Applied Setup Adjustments

- **YYYY-MM-DD** | Trigger: `<recurring pattern>` | Change in `PROFILE.md`: `<concrete reversible rule>` | Status: `active`

Allowed adjustment `Status` values: `active | rolled_back`.
```

## reviews/YYYY-Www.md template

Use ISO 8601 week-year naming (`%G-W%V`, Monday–Sunday range).

```markdown
---
week: YYYY-Www
range: YYYY-MM-DD..YYYY-MM-DD
days_tracked: 0
days_closed: 0
---

# Weekly Review — YYYY-Www

## Accomplishments by Project
- **`<project>`** *(context)*: <verified completed planned + unplanned items>
- **`transverse`**: <verified completed transverse items>

## Plan vs Reality Signals
- Planned done vs carried over vs invalidated vs parked (counted from Markdown bodies)
- Notable unplanned work that reshaped the week

## Open Carry-Overs (>= 3)
- <only still-open items at >= 3 carry-overs, with decision taken or needed>

## Top Recurring Blockers & Setup Adjustments
- Observed pattern → proposed, approved, or rolled-back adjustment in `PROFILE.md`

## Focus Entering Next Week
- <1–3 macro themes or open threads read back on Monday morning>
```
