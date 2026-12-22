# BrownSync daily freshness audit — 2026-12-22

## Overall verdict: 🔴 RED

Production API is down. `/api/health`, `/api/now`, `/api/meetings`, and
`/api/articles` all return `500 {"error":{"code":"internal","message":"Unexpected
server error."}}` on repeated requests (3 retries, consistent). `/api/events`
returns `400` for a malformed query and `500` once a valid ISO range is
supplied — so every DB-backed route is failing, not just one handler.

**Most important next action:** owner needs to check whether the Supabase
project `hkrxahzdqqxxovvilalm.supabase.co` has auto-paused (free-tier
projects pause after a period of inactivity) and resume it, then verify
`/api/health` returns 200. This is almost certainly the root cause — see
reasoning below — and it is not fixable with a code change.

## Why this isn't a code regression

- Last commit to `main` is `3cb7ca1`, 2026-08-08 — the launch sign-off. No
  code has shipped since.
- The 2026-08-08 launch report explicitly verified `/api/health`,
  `/api/events`, `/api/articles`, and `/api/meetings` all returned 200 in
  prod at launch.
- Nothing in the repo has changed between then and now, so a route that
  worked at launch and fails identically on every endpoint today points at
  infrastructure (DB paused, or a Worker secret/connection that expired),
  not application logic.

## GitHub Actions: also stopped, consistent with the 138-day inactivity gap

No workflow run of any kind (Poll, Refresh, CI, Deploy) has executed since
**2026-09-14**. The most recent `Poll` runs (09-11, 09-14) are stuck in
`queued` state and never started; `Refresh data artifacts` failed its last
3 runs (09-02 to 09-04) and then stopped being scheduled at all. `gh api
.../actions/workflows` still reports every workflow as `state: active`, but
that flag doesn't reflect it — GitHub silently stops firing `schedule:` cron
triggers for repos with no push activity for an extended period, and the
last push here was 2026-08-08 (138 days ago as of this run). This is the
exact "cron disabled after inactivity" pattern this audit is told to watch
for, compounded by the `poll` concurrency group (`cancel-in-progress: false`)
apparently wedging once a run never started.

**Update, same session:** this audit's own fix branch
(`ops/freshness-audit-2026-12-22`) was pushed and PR #82 was opened against
`main` — `ci.yml` triggers on `pull_request:` with no filter, so opening
the PR should have fired `CI`. After 45+ seconds, no `CI` run appeared for
either the push or the PR-open event (`actions/permissions` is blocked
from this session by the GitHub proxy, so it can't be checked directly
here). That's a stronger signal than "cron only" — **push/PR-triggered
workflows aren't firing either** — which points more toward GitHub Actions
being disabled or suspended for the whole repo (commonly: an Actions
spending/minutes limit hit on the owner's billing, or Actions turned off
in repo/org settings) rather than purely the schedule-specific inactivity
throttle. Worth checking repo Settings → Actions → General, and the
owner's billing → Actions usage, directly.

## Per-source table

Could not be produced — `/api/health` itself is the endpoint returning the
500, so no per-source rows are available this run. Every source is
effectively unknown/down pending the DB fix.

## Web

`https://brownsync.pages.dev` → `200 OK`. Static shell is up; it is the data
layer that's down (map/feed will show stale or empty content to users).

## Upcoming events (term-time check)

Not measurable — `/api/events` 500s on any valid query.

## What was fixed / filed

Nothing filed as a PR. Investigation shows this is an infrastructure/
credentials issue (likely Supabase project pause, possibly a stale Worker
secret), not a bug in `apps/api`, `services/poller`, or the schedule
dispatcher — there is no code path here to fix without guessing at
infrastructure state I can't inspect or change from this session (no
Supabase/Cloudflare credentials available here).

## Recommended owner actions, in order

1. Check repo Settings → Actions → General (enabled? any restriction on
   workflow permissions?) and the account's Actions usage/billing page —
   PR #82 triggered no `CI` run at all, which isn't explained by the
   cron-inactivity throttle alone.
2. Log into the Supabase dashboard for `hkrxahzdqqxxovvilalm`, confirm
   project status, resume if paused.
3. Re-check `/api/health`. If still 500 after resume, check the Worker's
   `SUPABASE_URL`/service-role secret in `wrangler.toml`/Cloudflare secrets
   for rotation/expiry.
4. Once Actions is confirmed running again, push any commit (or manually
   re-run a workflow) to re-arm the scheduled triggers.
5. Once `/api/health` is green, re-run this audit (fire the
   `BrownSync daily freshness audit` routine) to get real per-source
   verdicts and confirm Poll/Refresh resume on their own cron.
