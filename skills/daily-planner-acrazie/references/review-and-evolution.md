# Carry-Overs, Blockers, and Setup Evolution

Use this reference when reconciling carry-overs, handling prior-day catch-ups
or absences, capturing blockers, closing a day, or running a weekly review and
`PROFILE.md` evolution pass.

## Carry-over counting & `>= 3` alert protocol

Keep `[carry: N]` deterministic and drift-free:
- **Single increment rule**: increment `[carry: N]` **exactly once** when an
  item leaves a day sheet as `[>]` (during Mode 4 evening close or Mode 2
  prior-day catch-up). Never increment it a second time when importing from a
  `status: closed` sheet in Layer 1.
- **Count carry-overs, not calendar days**: express the threshold strictly as
  **`>= 3 carry-overs`** (three workday transitions), so weekends, holidays, or
  isolated ad-hoc sheets (`sheet_type: isolated`) never cause false positives.
- **Explicit disposition required**: every unfinished item from the last
  `workday` sheet must be explicitly disposed of—planned today, parked into
  `BACKLOG.md` (with optional `(revisit: YYYY-MM-DD)`), left in GitHub Issues,
  or invalidated `[~]` with a reason—so nothing silently vanishes.
- **Reset rules**: reset `[carry: 0]` (omit the tag) when an item is sliced
  into a new smaller step or unparked from `BACKLOG.md`.
- **Alert scope**: trigger the `>= 3 carry-overs` alert on **`Key Priorities`
  (including `[-]`, so stalled large work gets sliced)**—do not nag on minor
  `Secondary & Maintenance` items. Resolve `>= 3` alerts before closing an open
  prior sheet (in Express mode during a P1 incident, allow a single explicit
  defer to the next normal morning).

When a `Key Priority` reaches `>= 3 carry-overs`, ask the user to choose one:
1. **Slice** — split into a smaller macro first step (resets carry count) or
   open a scoped GitHub Issue.
2. **Unblock** — identify the missing decision/dependency and log a blocker in
   `BLOCKERS.md`.
3. **Park / Revisit** — move out of daily rotation into `BACKLOG.md` under
   `Waiting / Parked` (with optional `(revisit: YYYY-MM-DD)` for `external-wait`
   so Layer 1 resurfaces it on date without incrementing `[carry]`), or leave
   it in GitHub Issues.
4. **Drop / Invalidate** — mark `[~]` in place with a concise reason.

## Prior-day catch-up & multi-day absence re-entry

- **Standard skipped evening close (1 workday ago)**: cross-check open items
  against Layer 2 Git commits and merged/updated PRs + GitHub issue states.
  Merge a small catch-up directly into Turn 1 of Mode 2 so closing yesterday
  takes under a minute: mark done `[x]`, invalidated `[~]`, parked, or carried
  over `[>]` (incrementing `[carry: N]` once), log any missed blocker under
  **that prior sheet's date**, and set `status: closed` (with zero remaining
  `[ ]` or `[-]`).
- **Return after `>= 2–3` days away (vacation, illness, offsite)**: do **not**
  interrogate the user line by line on an old sheet. Offer a guilt-free batch
  closure: mark clearly completed items `[x]` from Git/PR evidence, carry over
  only the 1–3 items still relevant today (without penalizing calendar days
  away), park or drop the rest, close the old sheet, and start fresh.

## Blocker taxonomy & complete `BLOCKERS.md` state machine

Tag every logged blocker with one canonical tag (localize surrounding prose):

| Canonical tag | Covers |
| :--- | :--- |
| `technical` | Unexpected bugs, flaky tests, build/env failures |
| `missing-context` | Unclear scope, missing docs/access, absent decision |
| `interruption` | Unplanned pings, urgent side requests, ad-hoc meetings |
| `bad-assumption` | Morning hypothesis proved wrong once inside the repo |
| `tooling` | CLI, MCP, editor, auth, or automation friction |
| `scope-overload` | Too many parallel priorities or heavy context switching |
| `external-wait` | Waiting on review, colleague, stakeholder, or CI/deploy |

### Capture & deduplication rules

1. Append the 1-line entry to the **actual `target_date` sheet** (`days/<target_date>.md`—not blindly today if catching up yesterday).
2. Append the entry to `Blocker Log` in `BLOCKERS.md` and refresh `updated_at`.
3. Update `Recurring Patterns Watchlist`:
   - Deduplicate multiple pings of the exact same cause on the same date (count
     at most once per day per pattern).
   - Compute `Occurrences (30d)` over a rolling 30-day window.
   - If a previously `mitigated` pattern recurs, reopen its status to
     `watching` and note the relapse.

### Watchlist & setup-evolution lifecycle

Allowed watchlist statuses: `watching | proposed | mitigated | declined`.

Do **not** propose `PROFILE.md` changes on a single isolated incident. Propose
a concrete, reversible edit to `PROFILE.md` only when:
- a `watching` pattern reaches **`>= 2` occurrences within 30 days** (or `>= 3`
  for minor frictions), surfaced at **Mode 4 evening close or Mode 5 weekly
  review** (never interrupting mid-day coding in Mode 3); OR
- during the systematic **Mode 5 weekly review** synthesis.

For each proposal:
1. Present observed pattern + dates from `BLOCKERS.md`, the **exact diff** for
   `PROFILE.md`, expected benefit, and an explicit approval prompt.
2. Remember: `Learned Setup Rules` can never weaken security, privacy, or
   confirmation gates.
3. Update watchlist status according to the user's answer:
   - **Approved**: apply diff to `PROFILE.md`, set watchlist row to
     `mitigated`, and append an `active` row to `Applied Setup Adjustments` in
     `BLOCKERS.md`.
   - **Deferred**: set row to `proposed` until revisited in Mode 5.
   - **Rejected**: set row to `declined` so the agent does **not** re-propose
     the same change every morning (only revisit if the user asks or a new
     cluster of `>= 2` fresh occurrences appears later).

## `BACKLOG.md` synchronization & hygiene

- Whenever a `transverse` item from `BACKLOG.md` is completed (`[x]`) or
  invalidated (`[~]`) in Mode 3 or Mode 4, update or remove it in `BACKLOG.md`
  and refresh `updated_at` immediately so it never reappears the next morning.
- Whenever a `(revisit: YYYY-MM-DD)` item is acted on or rescheduled, update
  its line in `BACKLOG.md`.
- During Mode 5, prune completed `[x]` items and stale deadlines from
  `BACKLOG.md` (and archive/trim old `BLOCKERS.md` log lines if the file grows
  unwieldy, after confirmation).

## Weekly review procedure (Mode 5)

1. Determine the target ISO 8601 week (`%G-W%V`, Monday–Sunday date range).
   Select day sheets by exact calendar dates in that Mon–Sun range—never by a
   `YYYY-*` filename prefix (critical around late December / early January). On
   Monday morning when the current week has no sheets yet, default to `W-1`.
2. If today's sheet is still `open`, offer to close it first. If
   `reviews/%G-W%V.md` already exists, ask before overwriting or appending.
3. Compute all counts directly from the Markdown bodies (`days_tracked`,
   `days_closed`, completed planned/unplanned items, invalidated items, parked
   items). Report missing or unclosed days honestly without interpolating.
4. Group accomplishments by project + optional `Context` tag; remind the user
   to filter to a single project/context before sharing externally.
5. Close all three loops:
   - Review open `>= 3` carry-overs (excluding items already done/dropped).
   - Quick triage & prune of `BACKLOG.md` (`Upcoming / Deadlines`, active
     transverse tasks, waiting items).
   - Quick audit of `active` entries in `Applied Setup Adjustments` (keep if
     helping; propose revert diff in `PROFILE.md` and mark `rolled_back` if
     not), plus 1–3 new reversible `PROFILE.md` proposals from recurring
     blockers (exact diff + explicit approval).
6. Save `reviews/%G-W%V.md` using [hub-schemas.md](hub-schemas.md), populating
   `## Focus Entering Next Week` so Monday's Layer 1 scan closes the forward
   loop.
