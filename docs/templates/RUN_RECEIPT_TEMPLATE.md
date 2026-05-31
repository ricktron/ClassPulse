# Run receipt template (ClassPulse)

<!-- Immutable per-run source-of-truth artifact. Save to docs/ai/run_receipts/YYYY-MM-DDTHHMMSSZ--<slug>--<shortid>.md -->
<!-- Receipt body is informational: record facts, verification, and open state — not PM directives. -->

---
run_id: "YYYY-MM-DDTHHMMSSZ--<slug>--<shortid>"
created_at_utc: "YYYY-MM-DDTHH:MM:SSZ"
project: "ClassPulse"
task_slug: "<slug>"
handoff_session_id: "<session-id>"
shortid: "<shortid>"
handoff_path: "docs/ai/AGENT_HANDOFF.md"
---

## run_id

<!-- duplicate run_id for human scanning -->

## created_at_utc

<!-- duplicate created_at_utc -->

## task_slug

<!-- duplicate task_slug -->

## handoff_session_id

<!-- Canonical PM-upload grouping key: reuse the SAME value for same-lane follow-ups unless intentionally starting a new PM thread. -->
<!-- Optional duplicate: ## pm_upload_group (same string). -->

## Session anchor (pickup)

<!-- One line: best starting point for which task or thread. -->

## related_receipts

<!-- Optional: other receipt paths or run_id values; write `none` if none. -->

## prompt_intent

<!-- User intent for this run -->

## cursor_outcome

<!-- shipped | partial | blocked -->

## Files read

<!-- Paths read -->

## Files changed

<!-- Paths authored or edited directly in this run. Do **not** list `docs/ai/AGENT_HANDOFF.md` here — it is derived, not normal authored work. -->

## Derived handoff rebuild

<!-- Required: neutral factual outcome immediately after **Files changed** (e.g. manual rebuild from receipts completed; pending; skipped with reason). -->

## Handoff inclusion result

<!-- Optional: included | excluded | pending_rebuild — how this receipt relates to the current `docs/ai/AGENT_HANDOFF.md` window. -->

## Verification run

<!-- Commands run -->

## Verification result

<!-- Pass/fail evidence -->

## verification_state

<!-- pending | finalized -->

## verification_finalized_at_utc

<!-- UTC timestamp when verification becomes final -->

## Rollback

<!-- Exact command(s) to undo this run’s direct edits. For derived `AGENT_HANDOFF.md`, prefer rebuilding from receipts rather than blind git restore when other runs may share the file. -->

## unresolved_status

<!-- Factual unresolved state only -->

## Guidance Harvest

<!-- Required for meaningful runs. See docs/WORKFLOWS/POST_CHAT_CLOSEOUT.md → Guidance drift / Guidance harvest. Keep terse; write `none` honestly rather than padding. -->

- **Durable lessons:** <!-- or `none` -->
- **Prompt/process rules Rick repeated:** <!-- or `none` -->
- **Repo conventions discovered or clarified:** <!-- or `none` -->
- **Friction future sessions should avoid:** <!-- or `none` -->
- **Recommended guidance target:** <!-- file/path or `nowhere` -->
- **Guidance Change Type:** <!-- Tiny clarification | Durable repo rule | Reusable workflow | Deterministic enforcement candidate | Product positioning guidance | Privacy / student-data guidance | PCC / closeout workflow change | KB / custom-instruction-like change | Slice-planning workflow change | n/a -->
- **Promotion decision:** <!-- Do not promote | Propose only | Apply small patch | Create follow-up slice | Recommend hook/check -->
- **KB / custom-instruction impact:** <!-- changed | untouched | n/a -->
- **Product-positioning impact:** <!-- none | describe -->
- **Privacy / student-data impact:** <!-- none | describe -->
- **Hook/check candidate:** <!-- none | describe (recommendation only) -->
- **Guidance Delta:** <!-- exactly one: No guidance change needed | Guidance change proposed, not applied | Guidance change applied | Guidance follow-up slice recommended -->

## raw_mirror

<!-- Dense run log summary -->

## pm_summary_snippet

<!-- 1–3 informational sentences for PM-ready summary (no recommendations / next-action language). -->
