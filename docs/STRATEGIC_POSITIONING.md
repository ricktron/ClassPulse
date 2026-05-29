# Strategic positioning — ClassPulse

**Last updated:** 2026-05-29

---

## Executive decision

ClassPulse is **preserved and repositioned** as the **live classroom-management companion**.

It is:
- **Not deleted**
- **Not merged into Lesson Ledger**
- **Not archived** at this time
- **Not the same product as GCS** (Google Classroom Sync / curriculum artifact store)

---

## Product boundary

| System | Owns |
|---|---|
| **ClassPulse** | Live session state, quick capture (participation, behavior, bathroom, assessments, notes), classroom pulse, local observation notebook, local recovery/export |
| **GCS** (Google Classroom Sync) | Curriculum artifacts, pacing evidence, assessment materials, lesson materials, revision candidates |
| **Lesson Ledger** | Daily lesson records, transcript capture, pacing logs, instruction history |
| **OpenClaw** | Orchestration, routing, and automation — not source-of-truth data |
| **Notion / Obsidian** | Dashboard and command-center layers — not repo source of truth |

### Why these boundaries matter

GCS should not become a live classroom telemetry app. Lesson Ledger should not become a tap-based classroom-management UI. ClassPulse already has a local-first live-session architecture; it should **export reviewed summaries** rather than raw telemetry by default.

---

## Obsidian Command Center compatibility

Obsidian (and Notion) may summarize, link, and route ClassPulse artifacts, but the **ClassPulse repo remains the source of truth** for:

- **Planning** — `docs/SLICE_PLAN.md`, slice intake templates
- **Status** — `docs/PROJECT_STATUS.md`
- **Decisions** — `DECISIONS.md`
- **Evidence / receipts** — `docs/ai/run_receipts/`
- **Handoff artifacts** — `docs/ai/AGENT_HANDOFF.md`, `docs/WORKFLOWS/AGENT_HANDOFF_STANDARD.md`

Obsidian can mirror or surface these, but changes must be committed to the repo first.

---

## Export posture

- **GCS-safe summaries first**: the export contract for GCS should describe aggregated, reviewed session summaries — not raw per-tap telemetry.
- **Raw student-linked telemetry does not go to GCS by default.**
- The following require **explicit review before export** outside ClassPulse:
  - Student names
  - Behavior event details
  - Bathroom event details
  - Assessment quick-check results
- Default export targets: local JSON backup only. GCS export is a future opt-in with a defined summary contract.

---

## Resume / freeze posture

**Broad feature expansion is paused** until:
1. Current head is green (typecheck, lint, test, build all pass).
2. GCS export boundaries and the GCS-safe summary contract are explicit in the repo.

**Allowed near-term work:**
- Stabilization (test/type/lint/build alignment)
- Privacy and export contract documentation
- GCS-safe session summary contract (docs first, no integration yet)
- iPad / PWA usability fixes

**Not in scope until the above are complete:**
- Google OAuth
- Cloud sync
- Supabase
- Dashboards / analytics
- GCS integration implementation
- Lesson Ledger integration implementation
- Student roster import (unless already required by existing tests)
