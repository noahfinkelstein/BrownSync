# BrownSync daily freshness audit — 2026-11-29

## Overall verdict: **RED** — total prod API outage, day 86, still unactioned since #33

Nothing new today. This is the same defect first filed 2026-09-10 (#33) and
re-filed on nearly every subsequent audit day (#34–#73). No PR in that chain
has been merged; `main` has not moved since the launch commit `3cb7ca1`
(2026-08-08 — 113 days). GitHub Actions has run no workflow of any kind
(scheduled or PR-triggered) since 2026-09-02/04. This audit exists to keep
the finding current, not to re-derive it.

## Source health (`GET /api/health`)

Could not be read: the endpoint itself returns HTTP 500
`{"error":{"code":"internal","message":"Unexpected server error."}}` on
every call (3 retries, 2s apart, all 500). Per-source table is unavailable
because the API process cannot reach its database at all — this is a total
outage, not a per-source staleness issue.

| check | result |
|---|---|
| `GET /api/health` | **500**, generic internal error (not db_unavailable — that classification fix is unmerged, see below) |
| `GET /api/events?start=2026-11-29&end=2026-12-06` | **500**, same generic error |
| `GET https://brownsync.pages.dev` | 200 (static shell loads; any page that calls the API renders empty/broken) |

## Root cause (unchanged, confirmed across #33–#68)

The Worker's only path to data is Hyperdrive → Supabase Postgres
(`SUPABASE_URL = hkrxahzdqqxxovvilalm.supabase.co`, `apps/api/wrangler.toml`).
Prior sessions captured the pooler failing with Supavisor's
`"Tenant or user not found"` — the signature of a paused or
credential-invalidated Supabase project, not an application bug. Nothing in
the app changed between the last known-good prod verification
(2026-08-08, all four API routes 200) and the first observed 500
(~2026-09-04): the regression is entirely external infrastructure.

Likely trigger: Supabase free/low-tier projects auto-pause after a period of
no traffic. `refresh.yml` was red on every run since launch and `poll.yml`'s
cron fell silent in the Sep 4–14 window (GitHub's ~60-day cron-disable-after-
inactivity policy, flagged per standing instructions — though here the
pull_request-triggered `CI` workflow also stopped running after 2026-09-02,
which that policy alone doesn't explain; Actions appears to have gone fully
idle for this repo, not just its cron triggers). Once nothing was hitting
Supabase or re-pushing to `main`, both the DB and the repo's automation went
quiet within the same window.

**This cannot be fixed from inside the repo.** It needs one of:
- Supabase dashboard access to un-pause `hkrxahzdqqxxovvilalm` (or recreate
  the project and rotate the Hyperdrive connection string per `DEPLOY.md`
  step 4), **and**
- A push or manual "re-enable workflows" click from the owner in the GitHub
  Actions UI to bring scheduled/PR-triggered runs back to life, **and**
- A fresh `wrangler deploy` once the above are fixed, since none of the 60+
  open fix PRs (including the two real code fixes below) have ever reached
  prod.

None of these are actions this session can take: no Supabase or Cloudflare
credentials are present in this environment, and deploys are an owner-
approved step regardless.

## What's already in flight, unmerged

- **#58 / #62** — `fix(api): classify Supabase pooler "tenant or user not
  found" as db_unavailable`. Two independent re-derivations of the same
  fix (teach the health/events handlers to recognize the Supavisor error
  and return a clean `503 db_unavailable` instead of a generic 500). Tested,
  not merged. This would make `/api/health` tell the truth about *why* it's
  down, but would not restore data — it is a diagnostics improvement, not a
  fix for the outage itself.
- No new code fix was written today: the defect is identical to #58/#62 and
  opening a third copy would just add to the backlog.

## Workflow health

| workflow | last run | result |
|---|---|---|
| Deploy | 2026-08-08 (run #27, push of the launch commit) | success — **and nothing since**, 113 days |
| CI | 2026-09-02 (run #72, PR #32) | success — **no run since**, despite 40+ PRs opened after this date |
| Poll | 2026-09-14 (run #1682, manual `workflow_dispatch`) | **stuck `queued`**, never executed; last *completed* run was 2026-09-04 |
| Refresh data artifacts | 2026-09-04 (run #32) | failure — 29/29 failed since launch, unrelated pytest-fixture-drift defect (fix sitting unmerged in #21 since 2026-08-19); also hasn't run since Sep 4 |

GitHub Actions has not executed a single job of any kind for this repo in
~86 days. This matches, and extends, the cron-auto-disable pattern this
audit watches for: here it looks like the whole workflow set went dormant,
not just the cron triggers.

## Upcoming events (`/api/events`, next 7 days)

Could not be determined — endpoint returns 500. Treat as **unknown/RED**,
not merely empty, since the failure is at the transport/DB layer, not an
empty result set.

## Open PR backlog

62 open PRs (#11–#73), zero merged since launch. The daily audit entries
(#33 onward) are now the majority of that backlog; continuing to file one
per day without owner engagement is reaching diminishing returns, but is
kept here for continuity of the day-count and to avoid silently dropping
tracking.

## Next action (single most important)

**Owner needs to open the Supabase dashboard for project
`hkrxahzdqqxxovvilalm` and un-pause/restore it**, then re-enable GitHub
Actions for the repo (Settings → Actions, or push any commit) and merge the
backlog starting with #58/#62 and the #21 refresh.yml fix, followed by a
`wrangler deploy`. Until that happens, BrownSync is fully down for every
user, not merely stale.
