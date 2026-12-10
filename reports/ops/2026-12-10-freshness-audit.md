# BrownSync daily freshness audit — 2026-12-10

## Overall verdict: **RED** — total prod API outage, day 97, still unactioned since #33

Nothing new today. This is the same defect first filed 2026-09-10 (#33) and
re-filed on every subsequent audit day since (#34–#77). No PR in that chain
has been merged; `main` has not moved since the launch commit `3cb7ca1`
(2026-08-07 — 125 days). GitHub Actions has run no workflow of any kind
(scheduled or PR-triggered) since 2026-09-02/04. This audit exists to keep
the finding current, not to re-derive it.

## Source health (`GET /api/health`)

Could not be read: the endpoint returns HTTP 500
`{"error":{"code":"internal","message":"Unexpected server error."}}` on
every call (multiple retries, several seconds apart, all 500). Per-source
table is unavailable because the API process cannot reach its database at
all — this is a total outage, not a per-source staleness issue. Reconfirmed
on `/api/now`, `/api/events`, `/api/articles`, and `/api/places` — every
DB-backed route returns the identical 500.

| check | result |
|---|---|
| `GET /api/health` | **500**, generic internal error (not `db_unavailable` — that classification fix is unmerged, see below) |
| `GET /api/events?from=2026-12-10T00:00:00Z&to=2026-12-17T00:00:00Z` | **500**, same generic error |
| `GET /api/now` | **500**, same generic error |
| `GET /api/articles` | **500**, same generic error |
| `GET /api/places` | **500**, same generic error |
| `GET https://brownsync.pages.dev` | 200 (static shell loads; any page that calls the API renders empty/broken) |

## Root cause (unchanged, confirmed across #33–#77)

The Worker's only path to data is Hyperdrive → Supabase Postgres
(project `hkrxahzdqqxxovvilalm`, `apps/api/wrangler.toml`). Prior sessions
captured the pooler failing with Supavisor's `"Tenant or user not found"` —
the signature of a paused or credential-invalidated Supabase project, not
an application bug. Nothing in the app changed between the last known-good
prod verification (2026-08-08, all four API routes 200) and the first
observed 500 (~2026-09-04): the regression is entirely external
infrastructure.

GitHub Actions for this repo went quiet in the same window (Sep 2–14) and
has stayed quiet for 97 days. Even manual `workflow_dispatch` runs of
`Poll` from Sep 11/14 are still stuck `queued` with zero jobs ever
assigned, which rules out a plain 60-day cron-inactivity disable and points
at an account/repo-level Actions block (e.g. a spending limit or billing
issue) stacked on top of the Supabase outage. 1,820 total workflow runs
exist historically; none newer than Sep 14.

**This cannot be fixed from inside the repo.** It needs, from the owner:
1. Supabase dashboard access to un-pause/restore project
   `hkrxahzdqqxxovvilalm` (or recreate it and rotate the Hyperdrive
   connection string per `DEPLOY.md` step 4).
2. Checking GitHub Settings → Billing → Plans and usage → Actions (or
   Settings → Actions → General) for the account/org — the stuck `queued`
   manual dispatch runs suggest Actions itself may be blocked
   account-wide, not just dormant from inactivity.
3. A fresh `wrangler deploy` once the above are fixed, since none of the
   66+ open fix PRs have ever reached prod.

No Supabase or Cloudflare credentials, and no GitHub billing visibility,
are available in this environment, and deploys are an owner-approved step
regardless — none of this is something a PR or this session can do.

## What's already in flight, unmerged

- **#58 / #62** — classify Supabase pooler `"tenant or user not found"` as
  `db_unavailable` instead of a generic 500. Diagnostics improvement only;
  would not restore data. Both still show `mergeable_state: clean`.
- **#21** — fixes the unrelated `refresh.yml` pytest-fixture-drift failure
  (stale LibCal hours-grid fixtures), separately blocking that workflow
  since before the DB outage even started.
- No new code fix was written today: the defect is identical to #58/#62 and
  opening another copy would just add to the backlog. Verified the offline
  `ingest` pytest suite still passes clean against the committed fixtures
  (1412 passed, 98 skipped) — the #21 fix is the only thing blocking
  `refresh.yml`, unrelated to today's outage.

## Workflow health

| workflow | last run | result |
|---|---|---|
| Deploy | 2026-08-08 (push of the launch commit) | success — **nothing since**, 125 days |
| CI | 2026-09-02 | success — **no run since**, despite 60+ PRs opened after this date |
| Poll | 2026-09-14 (manual `workflow_dispatch`) | **stuck `queued`**, never executed, 87 days; last *completed* run 2026-09-04 |
| Refresh data artifacts | 2026-09-04 | failure — unrelated pytest-fixture-drift defect (fix unmerged in #21); hasn't run since Sep 4 either |

GitHub Actions has not executed a single job of any kind for this repo in
~97 days.

## Upcoming events (`/api/events`, next 7 days)

Could not be determined — endpoint returns 500. Treat as **unknown/RED**,
not merely empty, since the failure is at the transport/DB layer, not an
empty result set.

## Open PR backlog

66 open PRs, zero merged since launch. The daily audit entries (#33 onward)
are the majority of that backlog. Continuing to file one per day without
owner engagement is well past diminishing returns, but is kept here for
continuity of the day-count so the tracking isn't silently dropped.

## Next action (single most important)

**Owner needs to open the Supabase dashboard for project
`hkrxahzdqqxxovvilalm` and un-pause/restore it**, then check whether GitHub
Actions itself is blocked account-wide (Settings → Billing → Actions) in
addition to re-enabling it for the repo, and merge the backlog starting
with #58/#62 and the #21 refresh.yml fix, followed by a `wrangler deploy`.
Until that happens, BrownSync is fully down for every user, not merely
stale.
