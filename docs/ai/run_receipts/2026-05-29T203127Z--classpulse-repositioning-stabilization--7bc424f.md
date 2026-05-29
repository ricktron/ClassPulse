# Run receipt — ClassPulse repositioning & stabilization

**Date:** 2026-05-29T20:31:27Z  
**Short SHA at start:** 7bc424f  
**Branch:** claude/ecstatic-cannon-6qBhH  
**Agent:** claude-sonnet-4-6 (Claude Code)

---

## Goal

Stabilize the current ClassPulse main branch and document the strategic positioning decision: ClassPulse is preserved and repositioned as a live classroom-management companion that can export reviewed summaries to GCS. It should not become GCS, should not become Lesson Ledger, and should not be deleted.

---

## Files changed

### Code
| File | Change |
|---|---|
| `src/features/shell/AppShell.tsx` | Import `listClosedSessions`; compute `closedSessions`; add "Active now" status chip; add read-only "Recent closed sessions" `<ul>` list excluding active session |
| `src/features/shell/LocalBackupPanel.tsx` | Add "assessment" to destructive import warning copy |

### Docs
| File | Change |
|---|---|
| `docs/STRATEGIC_POSITIONING.md` | **New** — executive decision, product boundary table, Obsidian compatibility requirement, export posture, resume/freeze posture |
| `DECISIONS.md` | **D15 added** — ClassPulse remains the live classroom companion |
| `docs/PROJECT_STATUS.md` | Updated last-updated date, added Slice 9 to phase summary, added "Current posture (2026-05-29)" block |
| `docs/SLICE_PLAN.md` | Added Slice 9 shipped row; added near-term strategic stabilization table |
| `docs/ai/run_receipts/2026-05-29T203127Z--classpulse-repositioning-stabilization--7bc424f.md` | **This file** |

---

## Verification commands and exact outcomes

```
npm run typecheck
→ exit 0, no errors

npm run lint
→ exit 0, no errors

npm run test
→ Test Files  12 passed (12)
   Tests  70 passed (70)
   Duration  ~14.5s

npm run build
→ ✓ built in 1.18s
→ PWA v1.2.0 precache 8 entries (327.08 KiB)
→ exit 0
```

---

## Decision summary

**D15** (added to `DECISIONS.md`): ClassPulse is preserved and repositioned as the live classroom-management / session-pulse companion. It is not GCS, not Lesson Ledger, and not OpenClaw. Broad feature expansion is paused until the current head is green and GCS / Lesson Ledger export boundaries are explicit.

**Product boundary** (captured in `docs/STRATEGIC_POSITIONING.md`):
- ClassPulse owns: live session state, quick capture, classroom pulse, local observation notebook, local recovery/export
- GCS owns: curriculum artifacts, pacing evidence, assessment materials
- Lesson Ledger owns: daily lesson records, transcripts, pacing logs
- OpenClaw owns: orchestration/routing/automation only
- Notion/Obsidian: dashboard/command-center layers, not repo truth

---

## Slice 9 fix rationale

Tests expected `getByText(/active now/i)` and `getByRole('list', { name: /recent closed sessions/i })` but neither existed in `AppShell`. The domain helper `listClosedSessions` was already correct and tested. The fix was purely UI-side: import the helper, compute closed sessions, render the status chip and history list. No test expectations were changed.

---

## Privacy notes

- Raw student-linked telemetry (behavior details, bathroom details, assessment results, student names) must not flow to GCS by default — documented in `docs/STRATEGIC_POSITIONING.md` under "Export posture".
- Local JSON backup continues to include all rows (sessions, settings, participation, behavior, bathroom, assessmentEvents) — this is device-local and under teacher control.
- No sample student data was committed.

---

## Rollback

```bash
git revert <commit-sha>
```

Or, if using the branch PR, close the PR without merging.

No schema changes were made in this commit, so there is no migration to reverse.

---

## Follow-ups

1. Define the GCS-safe session summary export contract (docs first, no integration yet).
2. Confirm `docs/PROJECT_STATUS.md` remains accurate after PR merge.
3. Do not start new feature expansion until (1) is done and verification stays green.
4. iPad/PWA usability fixes are allowed in the near-term lane.
