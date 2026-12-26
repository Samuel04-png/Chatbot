# Rudo production completion: implementation plan

Status: **approved for execution (local work)**. Production operations still need explicit approval per milestone.
Progress, evidence and the exact resume point live in [IMPLEMENTATION_PROGRESS.md](IMPLEMENTATION_PROGRESS.md).
Update that file after every milestone.

## 0. Working trees (do not default to GitHub `main`)

| Component | Path | Branch | Baseline commit |
|---|---|---|---|
| Staff dashboard | `/Users/premierpluspawn/Downloads/chatbot` | `supabase-full-migration` | `0427aed` |
| Rudo chatbot | `/Users/premierpluspawn/Downloads/rudo_medgemma-review` | `samuels-changes` | `3776c0e` |

`/Users/premierpluspawn/Downloads/rudo_medgemma-main` is a non-Git copy: do not develop there.

## 1. What already exists (reuse, do not rebuild)

- Supabase Auth: `rudo/auth.py` (`SupabaseVerifier`, `IssuerRouter`), `js/rudo-supabase-auth.js` (PKCE,
  persisted session, auto refresh), staff approval/invite/revoke API in `rudo/observer_api.py`.
- Roles `admin` / `operator` / `analyst` and facility scopes in
  `supabase/migrations/20261121120000_rudo_staff_control.sql`. Analysts see aggregates only: keep it so.
- Staff replies: `rudo/replies.py` + `20261121150000_rudo_staff_replies.sql` (idempotent request id,
  24 h window check, `unknown` never resent). Currently **synchronous** provider call: to be made durable.
- Delivery prototype: `rudo/delivery.py` (`MetaSender`, `deliver_one`, `mark_stale_unknown`), private-mode
  schema in `staging/private/`, two documented xfails in `tests/test_deferred_transport.py`.
- Chatbot: `main.py` webhook (`/webhook`, verify token, ignores `statuses`, logs full payloads, returns 200
  even on processing errors), `send()` / `send_interactive_buttons()`, Redis agent sessions
  (`agent_session:<phone>`, `human_agent_chat` step), clinical guardrails in `medgemma_guardrails.py`.
- Backups: `scripts/backup_production.sh` (encrypted, checksummed; excludes `auth`/`storage` schemas),
  `scripts/verify_backup_restore.{sh,py}`.
- Deploy: `scripts/deploy_cloud_run.sh` (Supabase-only auth). Chatbot: `vercel.json`. cPanel: unverified.

## 2. Documentation conflicts to resolve with evidence

- `docs/release/RELEASE_1.md` says *not applied*; `RELEASE_1_LOG.md` says applied **without a backup**.
- Whether migrations `…150000`, `…063840`, `…085525` are in production is unverified.
- README still describes Firebase as the default sign-in.

## 3. Milestones (in order; security, audit and docs run throughout)

| # | Milestone | Pri | Gate to leave |
|---|---|---|---|
| M0 | Baseline both repos, isolated test runs | P0 | Baseline in progress file |
| M1 | Backup/DR: manifest, off-site copy, retention, isolated restore rehearsal | P0 | Synthetic backup+restore tests; exclusions (auth users, storage objects) documented |
| M2 | Supabase Auth completion (login, logout, refresh, expiry, reset, invite, deactivate); Firebase retirement | P0 | Disabled/expired/invalid-token tests; remove Firebase only after proof |
| M3 | Shared messaging contract + additive migrations (inbox, outbound jobs, receipts, ownership, notes, read marks, audit) | P0 | Old queries pass; migration + rollback tested locally |
| M4 | Durable webhook intake: signature check, persist-then-ack, async processing, no PHI in logs | P0 | Duplicate / out-of-order / crash-resume tests |
| M5 | Monotonic delivery state; turn the 2 xfails into passing tests without weakening them | P0 | `delivered`/`read` never regress |
| M6 | Durable outbound queue + single worker: atomic claim, lease, backoff, max attempts, dead letter, reconcile `unknown` | P0 | One logical send per request; no blind retry of uncertain outcomes |
| M7 | Human handover shared by dashboard and bot: claim, assign, transfer, resolve, return to AI | P0 | Concurrent-claim test; bot silent under human control; escalation rule needs clinical sign-off |
| M8 | Dashboard messaging UI on existing HTML/JS (no React rewrite), incremental polling | P1 | Browser tests: notes never sent, statuses render, no manual refresh |
| M9 | Monitoring: webhook, queue depth/age, worker heartbeat, AI, backup freshness | P1 | `/readyz` separates dashboard vs end-to-end health |
| M10 | Full regression, both repos | P0 | Green, xfails fixed, coverage gate kept |
| M11 | Authorized WhatsApp test-number end-to-end run | P0 | Evidence recorded; never real patients |
| M12 | Docs + release checklist; rollout only with approval and verified backup | P0 | Every feature classified |

## 4. Mandatory outcomes vs engineering freedom

Mandatory: Supabase-only staff auth; backend+DB authorization; one WhatsApp sender; persist-before-ack;
monotonic delivery evidence; exclusive human control; internal notes never patient-facing; verified
recoverability; honest test reporting.

Free to decide with evidence: extend vs replace modules, table design, polling vs Realtime, which service
hosts the worker, API shape (keep existing contracts where practical).

Trade-off order: clinical safety > privacy > data integrity > recovery > preserving working behaviour >
simplicity > maintainability > performance > polish.

## 5. Hard stops (explicit approval from Samuel)

Production migrations or writes; live webhook/subscription changes; sends to any real number; restores
over production; credential rotation; facility or clinical policy; new paid infrastructure. Never print,
commit or request secrets in chat. Synthetic data only in tests.

## 6. Inputs needed from Samuel (keep working locally meanwhile)

Scoped Supabase access + isolated staging project; backup destination and key custody; Meta test app,
test number and a consenting recipient; hosting access and deployed revisions (dashboard, chatbot, webhook
URL); credential-rotation evidence; clinical escalation policy during human control; facility access
policy; production release authorization.
