# Carry-Overs, Blockers, and Setup Evolution

Use this reference when reconciling carry-overs, capturing friction in flow,
closing a day, or running a weekly review and profile evolution pass.

## Carry-over `>= 3` days alert protocol

Track carry-over age across workdays on every uncompleted task that moves from
one day sheet to the next:
- First carry-over: `[carry: 1]`
- Second carry-over: `[carry: 2]`
- Third carry-over or more: `[carry: 3]` (and higher)

Whenever any item reaches **`carry >= 3`**, surface it prominently in the
morning factual brief—including in express mode—and ask the user to settle it
with one explicit decision instead of silently copying it forward again:

1. **Slice** — break it into a smaller, clearer macro first step (or open a
   scoped issue) so it can actually move today.
2. **Unblock** — name what is missing (decision, review, access, dependency)
   and log it as a blocker in `BLOCKERS.md`.
3. **Park** — move it out of daily rotation back into `BACKLOG.md` (if
   transverse) or leave it in GitHub Issues until scheduled deliberately.
4. **Drop / Invalidate** — mark `[~]` with a concise reason if it no longer
   serves current priorities or was superseded.

## Prior-day catch-up (forgiving skipped evening close)

If the latest `days/YYYY-MM-DD.md` before today still has `status: open`:

1. Cross-check its open items against Layer 2 Git commits and merged/updated
   PRs from that day so completed work is surfaced automatically.
2. Ask the user for a quick (< 1 min) confirmation on remaining items:
   - What finished (including unplanned work)?
   - What was invalidated/dropped (and why)?
   - What carries over to today (incrementing `[carry: N]`)?
   - Any blocker worth capturing?
3. Update and close the prior day sheet (`status: closed`) before building
   today's sheet so historical follow-up stays accurate.

## Blocker taxonomy and lightweight capture

Keep capture fast so the user logs real friction during the workday without
breaking focus. Tag each blocker with one primary canonical tag (localize the
surrounding prose into the user's language):

| Canonical tag | Covers |
| :--- | :--- |
| `technical` | Unexpected bugs, flaky tests, build/env failures |
| `missing-context` | Unclear scope, missing docs/access, absent decision |
| `interruption` | Unplanned pings, urgent side requests, ad-hoc meetings |
| `bad-assumption` | Morning hypothesis proved wrong once inside the repo |
| `tooling` | CLI, MCP, editor, auth, or automation friction |
| `scope-overload` | Too many parallel priorities or heavy context switching |
| `external-wait` | Waiting on review, teammate, stakeholder, or CI/deploy |

When a blocker is reported:
1. Append a 1-line entry to today's `days/YYYY-MM-DD.md` under Blockers
   Encountered and increment `blockers_logged`.
2. Append the entry to `BLOCKERS.md` under Blocker Log.
3. Update `Recurring Patterns Watchlist` in `BLOCKERS.md` (increment occurrence
   count if it matches an existing root cause; otherwise add a new watching row
   at `1`).

## Setup evolution loop (from recurring blockers to `PROFILE.md`)

Avoid over-reacting to isolated one-off incidents: a single bad day does not
warrant rewriting the user's setup. Propose concrete `PROFILE.md` or workflow
adjustments in two situations:

1. **Threshold trigger**: a similar blocker pattern reaches **2–3 occurrences**
   in `BLOCKERS.md` (`status: watching`).
2. **Weekly review**: during Mode 5 synthesis across all week entries.

Every setup-evolution proposal must include:
- **Observed pattern**: canonical tag, occurrence count, and dates from
  `BLOCKERS.md` (never invented).
- **Proposed change**: one small, reversible edit to `PROFILE.md` (for example:
  adding a forgotten repo to active scan, pausing an inactive repo, reserving a
  recurring interruption buffer, adding a morning check for PR reviews or
  calendar conflicts, or narrowing daily priorities from 3 to 2).
- **Expected effect**: what friction this should reduce.
- **Explicit approval prompt**: apply edits to `PROFILE.md` only after the user
  approves.

When approved:
1. Update `PROFILE.md` (including its `Learned Setup Rules` section and
   `updated_at`).
2. Mark the watchlist entry `mitigated` and append a row to `Applied Setup
   Adjustments` in `BLOCKERS.md` so the user can audit or roll back changes.

## Weekly review procedure (Mode 5)

1. Read all `days/YYYY-MM-DD.md` sheets in the target ISO week (`YYYY-Www`),
   plus `BLOCKERS.md` and `BACKLOG.md`.
2. Count only observed data (`days_tracked`, `days_closed`, completed planned
   items, unplanned completed items, invalidated items, lingering carry-overs).
   If days are missing or unclosed, report the gap honestly rather than
   interpolating.
3. Group accomplishments by project (`owner/repo` and `transverse`) so the
   output doubles as a clear progress trail for self-tracking or team updates.
4. Highlight lingering carry-overs (`>= 3` days) and top recurring blockers,
   then present 1–3 concrete setup-evolution proposals for user approval.
5. Write `reviews/YYYY-Www.md` using the schema in [hub-schemas.md](hub-schemas.md)
   and apply only approved `PROFILE.md` updates.
