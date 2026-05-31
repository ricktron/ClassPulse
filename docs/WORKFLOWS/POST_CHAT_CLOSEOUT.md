# Post chat closeout (ClassPulse)

**Purpose:** After a **meaningful** session (behavior, contracts, process, or durable direction moved), capture what belongs in the repo so nothing important stays only in chat.

## When to offer or run closeout (trigger)

Offer or run closeout when the session **mattered** and the task **looks done**: outcomes are in-repo (or honestly N/A), **verification** ran or is waived with reason, **rollback** is clear for significant changes, and durable files are updated when behavior or commitments actually changed.

**Task-complete only** — not after every small step.

## Core principles

- **Repo-first memory:** durable repo files are the source of truth, not chat.  
- **Separation of concerns:** put each kind of knowledge in the right file (see table below).  
- **Proof before done:** use the language of [`VERIFICATION_EVIDENCE_STANDARD.md`](VERIFICATION_EVIDENCE_STANDARD.md) (proved vs partial vs unverified).  
- **No transcript dumping:** summarize and structure; do not paste raw chat logs into canon docs.  
- **Smallest safe updates:** do not rewrite more than needed.

## Where knowledge goes (role separation)

| Kind of truth | Canonical location | Notes |
|---------------|-------------------|--------|
| Locked product / technical commitments | `DECISIONS.md` | Append or amend when a durable choice is made. |
| Operational snapshot (“what exists / next”) | `docs/PROJECT_STATUS.md` | Update when focus, shipped slices, or blockers change. |
| Append-only AI process reflection | `docs/AI_DEV_JOURNAL.md` | Optional; not a substitute for status or decisions. |
| Immutable per-run audit record | `docs/ai/run_receipts/*.md` | One receipt per meaningful run; verification finalized here when possible. |
| PM-upload / continuity bundle (derived) | `docs/ai/AGENT_HANDOFF.md` | Informational aggregate from receipts; see [`AGENT_HANDOFF_STANDARD.md`](AGENT_HANDOFF_STANDARD.md). |

Receipts are **inputs**; `AGENT_HANDOFF.md` is a **derived** narrative for handoff. Status and journal answer different questions than receipts.

## Lightweight checklist (repo-native)

1. **Read** `AGENTS.md`, `DECISIONS.md`, `docs/PROJECT_STATUS.md`, and files the session touched.  
2. **Receipt** — for meaningful runs, add or finalize one file under `docs/ai/run_receipts/` using [`docs/templates/RUN_RECEIPT_TEMPLATE.md`](../templates/RUN_RECEIPT_TEMPLATE.md).  
3. **Handoff** — update [`docs/ai/AGENT_HANDOFF.md`](../ai/AGENT_HANDOFF.md) per [`AGENT_HANDOFF_STANDARD.md`](AGENT_HANDOFF_STANDARD.md) (manual merge is acceptable until automation exists).  
4. **Update `docs/PROJECT_STATUS.md`** — current focus, blockers, recent changes.  
5. **Append `DECISIONS.md`** only when a durable choice was made.  
6. **Optional journal** — append `docs/AI_DEV_JOURNAL.md` when the lesson is reusable.  
7. **Guidance harvest** — run the guidance drift check below and record a Guidance Delta verdict on the receipt.
8. **Verify** — follow [`docs/RUNBOOK_SanityChecks.md`](../RUNBOOK_SanityChecks.md) for this repo.

## If an AI assistant closes out

The assistant should **read the actual repo**, edit the files above, run checks, and report **what changed**, **verification**, and **rollback** in the same thread — without inventing policies that are not in the repo.

## Guidance drift / Guidance harvest

Every **meaningful** slice, PCC, closeout, PR-review follow-up, or handoff includes a quick **guidance drift check**: did this run reveal a *durable* repo instruction, or just one-off task context? Keep it lightweight — this **replaces** standing bureaucracy, it does not add scorecards.

**Watch for durable signals:** a repeated Rick correction, a missing verification command, a recurring Claude/Cursor/Copilot mistake, a missing source-of-truth boundary, unclear product positioning, a student-data / privacy risk, unclear acceptance criteria, repeated overbuild pressure, a missing slice-planning rule, a closeout/handoff gap, a strategy/status mismatch, or a rule that should later become a deterministic check.

**Placement — smallest appropriate home:**

| Lesson kind | Home |
|---|---|
| Short always-loaded project-wide rule | [`AGENTS.md`](../../AGENTS.md) |
| Invoked repeatable workflow | `docs/WORKFLOWS/` |
| Current state / implemented-vs-not posture | [`docs/PROJECT_STATUS.md`](../PROJECT_STATUS.md) |
| Upcoming implementation sequence | [`docs/SLICE_PLAN.md`](../SLICE_PLAN.md) |
| Product framing / strategic identity | [`docs/STRATEGIC_POSITIONING.md`](../STRATEGIC_POSITIONING.md) |
| Governing decision | [`DECISIONS.md`](../../DECISIONS.md) |
| Session-finalization requirement | this file + [`RUN_RECEIPT_TEMPLATE.md`](../templates/RUN_RECEIPT_TEMPLATE.md) |
| Recurring miss vocabulary | [`docs/ai/AI_FAILURE_TAXONOMY.md`](../ai/AI_FAILURE_TAXONOMY.md) |
| Future deterministic check | recommendation only — do not wire automation without an explicit request |

Treat guidance edits as **controlled promotions**, not casual edits. Do **not** promote one-off task context into standing guidance, and do **not** apply broad changes just because they seem useful. Classify before editing:

- **Guidance Change Type (pick one):** `Tiny clarification` · `Durable repo rule` · `Reusable workflow` · `Deterministic enforcement candidate` · `Product positioning guidance` · `Privacy / student-data guidance` · `PCC / closeout workflow change` · `KB / custom-instruction-like change` · `Slice-planning workflow change`.
- **Promotion decision (pick one):** `Do not promote` · `Propose only` · `Apply small patch` · `Create follow-up slice` · `Recommend hook/check`.

Record the harvest in the receipt's **Guidance Harvest** section, ending with a **Guidance Delta** verdict using exactly one of these strings:

- `No guidance change needed`
- `Guidance change proposed, not applied`
- `Guidance change applied`
- `Guidance follow-up slice recommended`

If the same friction merely **recurs** without a durable rule (wrong paths, skipped verification, scope creep), a brief note in [`docs/PROJECT_STATUS.md`](../PROJECT_STATUS.md) (KB friction line) or on the receipt is enough — still no mandatory scorecards.
