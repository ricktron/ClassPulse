# Run receipt — Guidance drift / harvest workflow

<!-- Immutable per-run source-of-truth artifact. -->
<!-- Receipt body is informational: record facts, verification, and open state — not PM directives. -->

---
run_id: "2026-05-31T025842Z--guidance-drift-harvest-workflow--83ed8d94"
created_at_utc: "2026-05-31T02:58:42Z"
project: "ClassPulse"
task_slug: "guidance-drift-harvest-workflow"
handoff_session_id: "guidance-drift-harvest-workflow"
shortid: "83ed8d94"
handoff_path: "docs/ai/AGENT_HANDOFF.md"
---

## run_id

2026-05-31T025842Z--guidance-drift-harvest-workflow--83ed8d94

## created_at_utc

2026-05-31T02:58:42Z

## task_slug

guidance-drift-harvest-workflow

## handoff_session_id

guidance-drift-harvest-workflow

## Session anchor (pickup)

Adds a repo-adaptive Guidance Drift / Guidance Harvest check to ClassPulse's existing closeout workflow and receipt template.

## related_receipts

none

## prompt_intent

Add a durable, repo-adaptive Guidance Drift / Guidance Harvest workflow so future sessions inspect, classify, and (when appropriate) promote durable repo lessons into the smallest appropriate guidance surface, ending with a Guidance Delta verdict. Docs/process slice only — no app runtime, schema, dependency, auth, deployment, hook, or automation changes.

## cursor_outcome

shipped

## Files read

- `README.md`, `AGENTS.md`, `package.json`
- `DECISIONS.md`
- `docs/PROJECT_STATUS.md`, `docs/SLICE_PLAN.md`, `docs/STRATEGIC_POSITIONING.md`
- `docs/WORKFLOWS/POST_CHAT_CLOSEOUT.md`, `AGENT_HANDOFF_STANDARD.md`, `VERIFICATION_EVIDENCE_STANDARD.md`, `ENGINEERING_SESSION_HABITS.md`
- `docs/ai/AGENT_STARTUP_CHECKLIST.md`, `AI_FAILURE_TAXONOMY.md`, `run_receipts/README.md`, recent receipts
- `docs/templates/RUN_RECEIPT_TEMPLATE.md`, `AGENT_HANDOFF_TEMPLATE.md`, `SLICE_INTAKE_TEMPLATE.md`
- `docs/RUNBOOK_SanityChecks.md`, `scripts/check_guidance_budget.py`

## Files changed

- `docs/WORKFLOWS/POST_CHAT_CLOSEOUT.md` — replaced the lightweight "Anti-drift" section with a merged **Guidance drift / Guidance harvest** section (drift signals, placement table, controlled-promotion classifiers, four exact Guidance Delta strings); added a guidance-harvest step to the closeout checklist.
- `docs/templates/RUN_RECEIPT_TEMPLATE.md` — added a `## Guidance Harvest` section so meaningful runs record durable lessons, change type, promotion decision, KB/positioning/privacy impact, hook candidate, and a Guidance Delta verdict.
- `AGENTS.md` — appended one binding clause to **Definition of done (slice-level)** requiring a guidance drift check + Guidance Delta verdict at closeout.

## Derived handoff rebuild

Pending — `docs/ai/AGENT_HANDOFF.md` rebuild is left to the operator's manual derivation per `AGENT_HANDOFF_STANDARD.md` (no lock automation in repo). This receipt is the merge-safe source of truth.

## Handoff inclusion result

pending_rebuild

## Verification run

```bash
git diff --check
git status -sb
npm run typecheck
npm run lint
npm run build
python3 scripts/check_guidance_budget.py
```

## Verification result

- `git diff --check` → clean
- `git status -sb` → 3 modified docs + 1 new receipt on `claude/blissful-goodall-FS3jt`
- `npm run typecheck` → exit 0, no errors
- `npm run lint` → exit 0, no errors
- `npm run build` → exit 0, `✓ built`, PWA precache 8 entries
- `python3 scripts/check_guidance_budget.py` → PASS, 0 warnings (`AGENTS.md` within budget)

`npm run test` not re-run: this slice changed only Markdown docs and the run-receipt template; no source, test, or config files were touched (L0/L1 evidence per `VERIFICATION_EVIDENCE_STANDARD.md`, plus L3 build as a safety net).

## verification_state

finalized

## verification_finalized_at_utc

2026-05-31T02:58:42Z

## Rollback

Revert the docs-only commit that added this receipt and amended `docs/WORKFLOWS/POST_CHAT_CLOSEOUT.md`, `docs/templates/RUN_RECEIPT_TEMPLATE.md`, and `AGENTS.md`:

```bash
git revert <commit-sha>
```

## unresolved_status

`AGENT_HANDOFF.md` rebuild deferred to operator. No product/runtime/schema work attempted (out of scope by design).

## Guidance Harvest

- **Durable lessons:** Meaningful ClassPulse sessions should end with an explicit guidance drift check, not just a status update; the closeout workflow + receipt template are the right home rather than a new standalone doc.
- **Prompt/process rules Rick repeated:** Repo source-of-truth over chat; smallest safe change; no overbuild; keep auto-loaded guidance lean (guidance budget).
- **Repo conventions discovered or clarified:** Closeout already had a lightweight anti-drift hook — the harvest merges with it instead of competing; `AGENTS.md` stays well under its 300-line budget so a single binding clause is acceptable.
- **Friction future sessions should avoid:** Creating redundant workflow docs; promoting one-off task context into standing guidance; adding mandatory scorecards that contradict the repo's lightweight tone.
- **Recommended guidance target:** `docs/WORKFLOWS/POST_CHAT_CLOSEOUT.md` (primary) + `docs/templates/RUN_RECEIPT_TEMPLATE.md` + a one-line `AGENTS.md` hook.
- **Guidance Change Type:** PCC / closeout workflow change
- **Promotion decision:** Apply small patch
- **KB / custom-instruction impact:** untouched — repo has no separate KB/custom-instruction file; durable knowledge lives in `docs/` and `DECISIONS.md`.
- **Product-positioning impact:** none — preserved `STRATEGIC_POSITIONING.md` framing (live classroom companion; not GCS/Lesson Ledger/OpenClaw).
- **Privacy / student-data impact:** none changed — harvest signals explicitly call out student-data / privacy risk as a thing to watch, consistent with existing export posture.
- **Hook/check candidate:** A future `check_guidance_budget.py`-style scan could flag receipts missing a Guidance Delta verdict — recommendation only, not wired.
- **Guidance Delta:** Guidance change applied

## raw_mirror

Confirmed repo identity (ClassPulse) via remote, README, AGENTS, PROJECT_STATUS, package.json. Surveyed the repo-native agent OS (startup checklist, closeout, handoff standard, receipts, runbook, failure taxonomy, templates). Chose the closeout workflow + receipt template + a single binding `AGENTS.md` clause as the smallest non-redundant home. Merged the new guidance-drift section with the existing lightweight anti-drift language to avoid bloat and tone conflict. Created this receipt dogfooding the new Guidance Harvest section.

## pm_summary_snippet

ClassPulse's closeout workflow and run-receipt template now require a Guidance Drift / Guidance Harvest check with a four-string Guidance Delta verdict, and `AGENTS.md` Definition of done references it. Docs/process only; no product, schema, or automation changes.
