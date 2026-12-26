# Implementation progress (resume point for any model)

Plan: [IMPLEMENTATION_PLAN.md](IMPLEMENTATION_PLAN.md). Update this file after every milestone. Record facts
and evidence only; never secrets or patient data.

## Status board

| # | Milestone | Status | Evidence |
|---|---|---|---|
| M0 | Baseline | **Done (local)** | See "M0 baseline" below |
| M1 | Backup / DR | Not started | |
| M2 | Supabase Auth completion | Not started | |
| M3 | Messaging contract + migrations | Not started | |
| M4 | Durable webhook intake | Not started | |
| M5 | Delivery-state monotonicity (fix 2 xfails) | Not started | |
| M6 | Outbound queue + worker | Not started | |
| M7 | Human handover | Not started | |
| M8 | Dashboard messaging UI | Not started | |
| M9 | Monitoring | Not started | |
| M10 | Full regression | Not started | |
| M11 | WhatsApp test-number E2E | Blocked (needs Meta test number + approval) | |
| M12 | Docs + release | Not started | |

## M0 baseline (2026-12-23)

| Repo | Branch @ commit | Working tree | Command | Result |
|---|---|---|---|---|
| Dashboard | `supabase-full-migration` @ `0427aed` | clean | `scripts/test_local.sh` (disposable PG17 on 127.0.0.1:55439, marked `rudo.synthetic_test_cluster`) | **186 passed, 2 xfailed**, coverage 88% (`rudo` + `app`), exit 0 |
| Chatbot | `samuels-changes` @ `3776c0e` | clean | `.venv/bin/python -m pytest -q` (Python 3.12, `requirements-dev.txt`; conftest blocks all network) | **707 passed**, exit 0 |

The 2 xfails (M5 targets): `test_legacy_delivered_then_late_failed_keeps_delivery_evidence`,
`test_legacy_stale_completion_cannot_overwrite_reconciled_unknown` in `tests/test_deferred_transport.py`.

Environment notes:
- macOS has no `timeout`; do not wrap commands with it.
- The chatbot needs its own venv (`rudo_medgemma-review/.venv`, gitignored, created with
  `uv venv --python 3.12 .venv && uv pip install --python .venv/bin/python -r requirements-dev.txt`).
  Running it with the dashboard venv fails collection (`google.generativeai` missing): an environment issue,
  not a code defect.

## Unverified production facts (do not assume)

Deployed revisions of both repos; active dashboard host (Cloud Run script exists, cPanel claimed); live
webhook URL and the single production sender; which of the 4 migrations are applied; backup/PITR status
today; whether the exposed Firebase key was rotated.

## Decisions log

| Date | Decision | Why |
|---|---|---|
| 2026-12-23 | Develop on the advanced branches above, not `main` | They contain Supabase Auth, staff replies, tests |
| 2026-12-23 | Keep dashboard on existing HTML/JS | No React present; rewrite unjustified |
| 2026-12-23 | Backup/DR moved before new production migrations | Release 1 was applied without a backup |

## Next action

Start M1: extend `scripts/backup_production.sh` / `verify_backup_restore.*` with a manifest (per-table row
counts, schema hash, tool versions), document what is NOT covered (Supabase `auth` users, storage objects),
add tests in `tests/test_backup_verify.py`. In parallel, M5 can start (pure local, no external dependency).
