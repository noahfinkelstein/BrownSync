# BrownSync daily freshness audit — 2026-12-19

## Verdict: RED — total outage, day 106, still unactioned since #33

No new information. This is the same confirmed, root-caused outage first
reported in PR #33 (2026-09-10) and reconfirmed in every daily audit since
(most recently PR #80, 2026-12-17). Nothing has changed on the infra side
between then and now; this report exists to keep the dated record current.

## Checks run

- `GET /api/health` → HTTP 500 `{"error":{"code":"internal","message":"Unexpected server error."}}` (checked twice, consistent)
- `GET /api/events?start=2026-12-19&end=2026-12-26` → same HTTP 500
- `GET /api/events` (no params) → same HTTP 500
- `GET https://brownsync.pages.dev` → HTTP 200 (frontend static shell is up; it just has no data to render)
- A nonexistent route (`/api/nonexistent-route-xyz`) correctly 404s, ruling out a routing-layer problem — only DB-backed routes fail.

## Root cause (unchanged)

1. **Supabase project `hkrxahzdqqxxovvilalm` is unreachable.** Last known-good
   DB activity: 2026-09-04T14:34Z (Poll run that logged
   `(ENOTFOUND) tenant/user postgres.hkrxahzdqqxxovvilalm not found` —
   Supavisor's signature for a paused/deleted/reconfigured project). Every
   DB-backed route (`/api/health`, `/api/events`, `/api/articles`, etc.)
   fails identically, which is consistent with the pooler rejecting the
   connection before any application code runs — not a code regression.
2. **GitHub Actions is not executing for this repo.** All 6 workflows
   (`CI`, `Deploy`, `iOS`, `Poll`, `Refresh data artifacts`, `Seed Load`)
   report `state: active`, but:
   - The two most recent `Poll` runs (`workflow_dispatch`, 2026-09-11 and
     2026-09-14) have now sat `queued` for 98–95 days with zero jobs ever
     attached — not just the documented 60-day schedule-disable, since
     manual dispatch doesn't run either.
   - No push to `main` since 2026-08-07 (launch commit), so the schedule
     has had no inactivity-clock reset in the meantime.
   - This session's own `gh api repos/.../actions/permissions` call was
     blocked by this environment's network proxy
     (`Access to this GitHub Actions path is not permitted through this
     proxy`), so billing/suspension state could not be checked from here
     this time either — same limitation as prior runs.

## Workflow health

| Workflow | Last run | Result |
|---|---|---|
| Poll | 2026-09-14 (workflow_dispatch) | queued, never started (98 days) |
| Refresh data artifacts | 2026-09-04 | failure (last run of any kind) |
| CI | only runs on these audit PRs' branches | last real run 2026-09-02 |
| Deploy | 2026-08-08 | success (nothing deployed since launch) |

## Upcoming events (next 7 days, 2026-12-19 → 2026-12-26)

Could not be checked — `/api/events` 500s for the same reason as `/api/health`.
Treated as RED by inheritance from the outage, not as an independent finding.

## What this session did

- Re-ran the full audit; confirmed no change from PR #80.
- Did not attempt a code fix: the failure is Supabase pooler rejecting the
  connection (`ENOTFOUND tenant/user`) plus GitHub Actions not executing
  jobs for this repo — both are owner-gated infra/account state, not
  application bugs. No file under `apps/api`, `services/poller`,
  `packages/sources`, `ingest/`, or `.github/workflows` is implicated.
- Filed this report only (docs-only PR), continuing the existing dated
  record rather than guessing at or touching prod config.
- Noted for the owner: there are now 21 open, unmerged `ops/freshness-audit-*`
  PRs (#61–#80 plus this one) all reporting the same unactioned outage.
  Merging or closing the backlog once the underlying infra is restored
  would be worth doing in one pass.

## Owner action needed (unchanged, 106 days outstanding)

1. Supabase dashboard → resume/restore project `hkrxahzdqqxxovvilalm` (or
   recreate the Hyperdrive binding if the project reference changed).
2. GitHub → Settings → Billing & plans (check for an Actions spending-limit
   or suspension notice) and Settings → Actions → General (re-enable
   workflows if shown disabled from inactivity).
3. After both are restored, push anything to `main` to reset the
   inactivity clock, then re-run this audit to confirm `/api/health`
   returns a real per-source table and `/api/events` returns data.
