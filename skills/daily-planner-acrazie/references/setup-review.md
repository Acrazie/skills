# Mode 1 Setup Review Protocol

Run this verification workflow at the end of **initial setup** and after any
**major recalibration of `PROFILE.md`** so broken paths, auth gaps, leaky
configs, or invalid companion-skill mappings are caught before daily use.

## Reviewer lot & model selection

- **Lot boundary**: 1 independent read-only reviewer running in a **fresh
  context** (no inherited onboarding conversation) reviewing the frozen setup
  snapshot (`config.yaml` if present, `PROFILE.md`, `BACKLOG.md`,
  `BLOCKERS.md`, and directory layout).
- Apply the `## Subagent model selection` gate in [../SKILL.md](../SKILL.md)
  before spawning: verify available models, present 2–3 verified options with
  1 task-fit economical recommendation, state the lot boundary (1 read-only
  setup reviewer), and wait for explicit user validation.
- **Non-spawn fallback**: if the current harness does not support subagents, if
  model selection cannot be verified/honored and the user chooses non-spawn, or
  if the user declines spawning, run the exact same verification checklist
  directly in read-only mode and clearly label the outcome as a direct
  self-check rather than an independent fresh-context review.

## What the reviewer verifies (read-only)

The reviewer must inspect the real files on disk and run safe read-only probes
where permitted. Any probe blocked by a sandbox or unavailable tool must be
marked **`Unverified`** with the exact reason—never guessed or claimed green.

### 1. Hub layout, pointer, and safety
- Pointer config (`config.yaml`) resolves cleanly on this OS to the intended
  hub directory (or is absent when intentionally using the default path, with
  no stale pointer left behind).
- Hub directory is **outside** any application Git worktree (`git -C "<hub>" rev-parse --is-inside-work-tree`, unless explicitly documented as a private
  notes repo) and is neither `$HOME` root nor `/tmp`.
- Required files (`PROFILE.md`, `BACKLOG.md`, `BLOCKERS.md`, `days/`,
  `reviews/`) exist, preserve valid canonical YAML frontmatter/enum tokens, and
  do not duplicate `hub_path` inside `PROFILE.md`.
- Recalibration safety: existing history (`days/`, `reviews/`, `Learned Setup
  Rules`, `BACKLOG.md`, `BLOCKERS.md`) was preserved without unintended loss.

### 2. Real read-only probes on active projects & tools
- **Local Git repos** (for each `active` row with local Git enabled): resolved
  local path (applying `config.yaml` `local_paths` override if present) exists
  on disk and is a valid Git repository (`git --no-optional-locks -C "<path>" rev-parse --git-dir`).
- **GitHub CLI (`gh`)** (when `gh` is `enabled`): verify active auth per
  referenced host (`gh auth status --active --hostname <host>`, never printing
  tokens) and verify each active `[HOST/]owner/repo` slug is reachable read-only
  (`gh repo view <slug> --json nameWithOwner,isPrivate,hasIssuesEnabled`),
  flagging mismatches such as `hasIssuesEnabled: false` while `Issues scope` is
  not `none`.
- **Calendar / additional trackers**: verify any configured connector is
  actually present/exposed in the current session (read-only check only).

### 3. Privacy, security, and companion skills
- Scan hub files for accidental tokens, API keys, credentials, or expanded
  secret env values (must be zero).
- Confirm `Context` privacy tags are set when mixing distinct confidentiality
  scopes (e.g., private employer/client repos alongside public OSS repos) and
  check whether the backup/sync note is safe (never a public repository).
- Check every non-`none` skill listed in `Companion Skills` in `PROFILE.md`
  against the skills/commands actually visible in the current harness, flagging
  typos or unverified/missing entries.

## Report format and fix loop

Present the reviewer's findings verbatim/faithfully to the user, grouped as:
- **Blockers**: broken paths, invalid `config.yaml`, hub inside an app repo,
  auth/slug failure on an active repo, leaked secret, or corrupted schema.
- **Warnings**: missing `Context` tag across mixed public/private repos,
  `hasIssuesEnabled: false` with non-`none` scope, unverified/missing companion
  skill, or sandbox-blocked probes.
- **Verified OK**: checks confirmed passing with brief observed evidence.
- **Unverified**: checks not run due to sandbox or absent tools.

### Closing the loop
1. Ask the user which reported items to fix (never auto-edit silently).
2. Apply only user-approved fixes (showing diffs for `PROFILE.md` edits).
3. If **one or more Blockers** were fixed, run **at most 1 fresh-context
   re-verification pass** against the updated frozen snapshot (reusing the
   validated reviewer lot approval when role, scope, risk, and model are
   unchanged; never re-reviewing in an infinite loop on warnings).
4. Once no unaddressed blockers remain (or the user explicitly accepts residual
   warnings), mark the setup complete and report the final status (including
   requested vs reported reviewer model identity per the model-selection gate).
