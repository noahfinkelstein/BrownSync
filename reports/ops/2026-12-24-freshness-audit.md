# BrownSync daily freshness audit — 2026-12-24

## Overall verdict: 🔴 RED — day 111 of total outage, still unactioned since PR #33

No change from yesterday (PR #82) or any day back to 2026-09-10 (PR #33).
Production API is still fully down; GitHub Actions is still not firing.
This is the 50th+ consecutive daily report of the same unactioned finding.

## Per-source table

Could not be produced — `/api/health` itself 500s, so no per-source rows
are available. Confirmed again this run, 3 consecutive requests, all
identical:

| route | result |
|---|---|
| `GET /api/health` | `500 {"error":{"code":"internal","message":"Unexpected server error."}}` (3/3 retries) |
| `GET /api/now` | same 500 |
| `GET /api/events?from=...&to=...` (valid ISO range) | same 500 |
| `GET /api/articles` | same 500 |

Every DB-backed route fails identically. Nothing in `apps/api/src` has
changed since the last commit to `main` (`3cb7ca1`, 2026-08-07) — nothing
to fix in application code.

## Web

`https://brownsync.pages.dev` → `200 OK`. Static shell still up; data
layer is what's down.

## Upcoming events (term-time check)

Not measurable — `/api/events` 500s on any valid query.

## GitHub Actions: still dark

- Last push to `main`: 2026-08-07 (139 days ago).
- Last workflow run of any kind: 2026-09-14 (`Poll`, `workflow_dispatch`,
  stuck permanently in `queued`, never started — blocking the `poll`
  concurrency group, which has `cancel-in-progress: false`).
- Last **scheduled** (`event: schedule`) run for `Poll`: 2026-09-04
  14:34 UTC (failure). For `Refresh data artifacts`: 2026-09-04 13:27 UTC
  (failure, 3rd failure in a row before stopping).
- `CI` and `Deploy` haven't run since 2026-09-02 and 2026-08-08
  respectively — consistent with yesterday's finding that **push/PR-triggered**
  workflows are also not firing (PR #82's own push triggered no `CI` run),
  not just cron.
- `gh api repos/.../actions/permissions` and the billing/Actions-usage
  endpoint are both blocked from this session ("Access to this GitHub
  Actions path is not permitted through this proxy" / session is
  repository-scoped) — can't confirm directly from here whether Actions is
  disabled at the repo/org level or a spending limit was hit. This needs
  the owner to check directly in Settings.
- 95 branches now exist in the repo, ~70 of them `ops/freshness-audit-*`
  branches from this routine, one per day since 2026-08-08, almost all
  still open as unmerged PRs. No new code fix exists to commit here: the
  blocker is infrastructure/credentials, not application logic.

## What was fixed / filed

Nothing code-level to fix — unchanged from every report since PR #33.
Filed as a doc-only PR (this one) to keep the dated record current, per
the routine's own history. **No further technical progress is possible
from this session**: no Supabase or Cloudflare dashboard access, and the
GitHub Actions/billing diagnostic endpoints needed to confirm the "Actions
disabled repo-wide" theory are blocked by this session's API proxy.

## Recommended owner actions, in order (unchanged from PR #82)

1. Log into the Supabase dashboard for project `hkrxahzdqqxxovvilalm`,
   confirm status, resume if paused (free-tier projects auto-pause after
   inactivity — far and away the most likely cause given every DB-backed
   route fails identically and nothing in the app code changed since
   launch).
2. Check repo **Settings → Actions → General**, and the account's
   **Actions usage/billing** page — pushes and PR-opens aren't triggering
   `CI` either, which a cron-inactivity throttle alone doesn't explain.
3. Re-check `/api/health`; if still 500 after Supabase resumes, check the
   Worker's `SUPABASE_URL` / service-role secret for rotation or expiry.
4. Once Actions is confirmed running, push any commit (or manually re-run
   a workflow) to re-arm the `Poll` and `Refresh` schedules.
5. Close out the ~50 stale `ops/freshness-audit-*` PRs once the real fix
   lands — they're all reporting the same root cause and are starting to
   bury the signal.
