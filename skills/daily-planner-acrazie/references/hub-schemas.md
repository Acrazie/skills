# Hub Schemas and Storage Layout

Store the planner hub outside code repositories so invoking the skill from any
project directory opens the same cockpit. Localize Markdown headings and prose
into the user's language while keeping YAML frontmatter keys canonical. Never
write tokens, API keys, credentials, or expanded secret environment variables
into any file below.

## Hub path resolution

1. Check `${XDG_CONFIG_HOME:-$HOME/.config}/daily-planner-acrazie/config.yaml`.
   If present, read `hub_path` (expanding leading `~`).
2. Otherwise check `~/daily-planner/PROFILE.md`.
3. If neither exists, run onboarding (Mode 1). When the user selects a custom
   location (for example inside an existing Obsidian vault), save the pointer:

```yaml
hub_path: ~/Documents/Obsidian/Work/daily-planner
```

## Directory layout

```text
<hub_path>/
├── PROFILE.md
├── BACKLOG.md
├── BLOCKERS.md
├── days/
│   └── YYYY-MM-DD.md
└── reviews/
    └── YYYY-Www.md
```

## Task status legend

Use consistent Markdown checkboxes so both human readers and agents parse state
cleanly:

| Marker | Meaning | Rules |
| :--- | :--- | :--- |
| `[ ]` | `todo` | Planned, not started yet |
| `[-]` | `in_progress` | Actively underway |
| `[x]` | `done` | Completed |
| `[>]` | `carried_over` | Moved to a later day; append `[carry: N]` (alert at `N >= 3`) |
| `[~]` | `invalidated` | Already done, obsolete, or intentionally dropped — always append a short reason |

Reference tracked project tasks by external identifier (`owner/repo#42`) instead
of duplicating issue descriptions in local Markdown.

## PROFILE.md template

```markdown
---
language: en
hub_path: ~/daily-planner
tracker_default: github-gh
morning_mode_default: full
updated_at: YYYY-MM-DD
---

# Daily Planner Profile

## Active Projects

| Project | Local path | Tracker / Repo | Scan | Notes |
| :--- | :--- | :--- | :--- | :--- |
| `<name>` | `~/code/<repo>` | `owner/repo` | `active` | Macro focus or role |

Only rows marked `active` are scanned during morning discovery. Mark paused
repositories `paused` instead of deleting history.

## Work Rhythm & Blocks

- Flexible blocks: Morning / Afternoon (adjust to user preference)
- Recurring fixed meetings or focus windows: <optional summary>
- Morning style: Active co-construction (~10–15 min); express mode on request

## Connected Tools & Discovery

- Local Git inspection: enabled / disabled
- GitHub CLI (`gh`): enabled / unavailable (never store tokens here)
- Calendar connector: none (ask daily) / `<tool or MCP name>`
- Additional trackers: none / `<tool or MCP name>`

## Learned Setup Rules

- YYYY-MM-DD: <approved adjustment derived from recurring blockers>
```

## days/YYYY-MM-DD.md template

```markdown
---
date: YYYY-MM-DD
status: open
mode: full
daily_thread: "<single main outcome for the day>"
projects:
  - owner/repo
carry_over_count: 0
unplanned_count: 0
blockers_logged: 0
---

# YYYY-MM-DD — Daily Plan

## Daily Thread
<One sentence describing the main outcome that makes today a good day.>

## Meetings & Fixed Blocks
- HH:MM–HH:MM — <meeting or fixed commitment> (or "None reported")

## Key Priorities (max 2–3)
- [ ] **<Broad task intent>** — `owner/repo#42` *(optional `[carry: N]`)*
- [ ] **<Broad task intent>** — `transverse`

## Secondary & Maintenance
- [ ] <PR review, small cleanup, admin>

## Flexible Blocks
- **Morning:** <macro focus>
- **Afternoon:** <macro focus>

## Unplanned Work & Live Adjustments
- <HH:MM> — `[x]` <work done outside the morning plan or plan pivot>

## Invalidated / Dropped
- [~] <task> — *Reason: already fixed in repo / no longer needed / out of scope*

## Blockers Encountered
- `[tag]` (`project`) — <1-line description and impact>

## End-of-Day Recap
- **Accomplished:** <factual summary of completed planned + unplanned work>
- **Carried over:** <items moved forward with carry count>
- **Notes for tomorrow:** <short continuity cue>
```

Update `carry_over_count`, `unplanned_count`, and `blockers_logged` in YAML
frontmatter whenever those sections change, and set `status: closed` on evening
close or next-morning catch-up.

## BACKLOG.md template

Reserve `BACKLOG.md` for non-GitHub transverse tasks, personal-work admin, and
parked ideas so it never becomes a duplicate mirror of GitHub Issues.

```markdown
---
updated_at: YYYY-MM-DD
---

# Transverse Backlog & Parked Ideas

## Active Transverse Tasks
- [ ] <task not belonging to a code repository> *(added: YYYY-MM-DD)*

## Parked / Someday
- [ ] <idea or deferred item> *(added: YYYY-MM-DD, parked from: YYYY-MM-DD)*
```

## BLOCKERS.md template

```markdown
---
updated_at: YYYY-MM-DD
---

# Blockers & Setup Evolution

## Recurring Patterns Watchlist

| Tag | Pattern | Occurrences | Last seen | Status |
| :--- | :--- | :--- | :--- | :--- |
| `<tag>` | `<short recurring cause>` | `1` | `YYYY-MM-DD` | `watching / proposed / mitigated` |

## Blocker Log

- **YYYY-MM-DD** | `[tag]` | `<project or transverse>` | <concise description and impact>

## Applied Setup Adjustments

- **YYYY-MM-DD** | Trigger: `<recurring pattern>` | Change in `PROFILE.md`: `<concrete reversible rule>` | Status: `active`
```

## reviews/YYYY-Www.md template

```markdown
---
week: YYYY-Www
range: YYYY-MM-DD..YYYY-MM-DD
days_tracked: 0
days_closed: 0
---

# Weekly Review — YYYY-Www

## Accomplishments by Project
- **`<project>`**: <verified completed items and merged PRs/issues>
- **`transverse`**: <verified completed transverse items>

## Plan vs Reality Signals
- Planned completed vs carried over vs invalidated (from actual day sheets only)
- Notable unplanned work that reshaped the week

## Lingering Carry-Overs (>= 3 days)
- <item, carry count, decision taken or needed>

## Top Recurring Blockers & Setup Adjustments
- Observed pattern → proposed or approved adjustment to `PROFILE.md`

## Focus Entering Next Week
- <1–3 macro themes or open threads>
```
