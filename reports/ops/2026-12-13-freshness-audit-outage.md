# BrownSync daily freshness audit — 2026-12-13

## Finding: full ingestion + API outage, ~100 days stale

**Overall verdict: RED.**

### What's broken

1. **`GET /api/health` returns HTTP 500** (`{"error":{"code":"internal","message":"Unexpected server error."}}`),
   as does every other DB-backed route tried (`/api/events`, `/api/articles`).
   Routes that don't exist correctly 404, so this isn't a routing issue —
   every query that touches Postgres via Hyperdrive is failing. Because the
   health route itself is down, the per-source `{source, status, lastOkAt,
   ...}` table could not be retrieved at all this run.
2. **No GitHub Actions workflow run has executed since 2026-09-04 14:34 UTC**
   (last Poll run, which itself failed). The two Poll runs after that
   (2026-09-11, 2026-09-14) are `workflow_dispatch` runs stuck in `queued`
   with **zero jobs** ever attached — not "slow," genuinely never scheduled
   onto a runner. No run of any kind (scheduled or manual) exists after
   2026-09-14. "Refresh data artifacts" likewise stopped after a run of
   2026-09-04 (failure: "Offline suite must pass against the NEW fixtures").
   `Deploy` hasn't run since the 2026-08-08 launch (expected — manual/owner-
   gated).
3. **Last commit to `main` is `3cb7ca1`, 2026-08-07** (launch sign-off). No
   push since then. That is >60 days of repository inactivity, which is
   GitHub's documented trigger for disabling scheduled (`cron`) workflows —
   consistent with schedule events silently stopping around early October,
   and with manual `workflow_dispatch` runs also never being picked up
   (Actions appears wedged for this repo, not just the cron trigger).
4. The web app shell (`https://brownsync.pages.dev`) still returns **200**
   (static Pages deploy, unaffected), but any client call into the API for
   live data would hit the same 500s above.

### Root cause assessment

This is an infrastructure/ops problem, not a code bug:
- The Worker's DB queries fail uniformly across every route, with no code
  change in that path since launch — the far more likely cause is that the
  **Supabase project has auto-paused** (free-tier Supabase pauses projects
  after ~7 days with no API activity; this project has had none in ~100
  days once ingestion stopped) rather than a regression in `apps/api`.
- Ingestion itself stopped because **GitHub stopped running scheduled
  workflows** for this repo after 60 days of no pushes to `main`, and
  something beyond that is also blocking manual `workflow_dispatch` runs
  (they queue but never get a runner/job).

Neither of these is fixable with a code change, and both are explicitly
owner-gated per the standing rules (no `supabase db push`/dashboard actions,
no `wrangler deploy`, nothing that touches prod infra from this session).

### What the owner needs to do

1. **Supabase dashboard** → open the `brownsync` project → if it shows
   "Paused," click Restore/resume. Confirm `SELECT * FROM api_health();`
   succeeds afterward.
2. **GitHub → Settings → Actions → General** on `noahfinkelstein/BrownSync` →
   check for a "workflows disabled due to inactivity" banner / re-enable
   control, and check the org/account Actions usage page for any suspension
   or spending-limit block (manual `workflow_dispatch` runs queuing with
   zero jobs, ever, points at something beyond the simple 60-day cron
   disable). Confirm by running a trivial `workflow_dispatch` (e.g. `CI`)
   and watching whether a job actually starts.
3. Push **any** commit to `main` (even a no-op) to reset GitHub's inactivity
   clock, once Actions is confirmed working again.
4. After both are back, re-run this audit (or `GET /api/health`) to confirm
   sources move from down → tracked, and check the oldest `lastOkAt` values
   to size the backlog Poll needs to catch up on.

No code fix was attempted — there is nothing in `apps/api`, `services/poller`,
or `.github/workflows` to change; the workflow YAML and dispatcher code are
unchanged since launch and are not the cause.
