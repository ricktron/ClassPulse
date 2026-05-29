# Slice plan — how bounded work lands

**Kickoff:** bounded implementation chats may start from [`docs/templates/SLICE_INTAKE_TEMPLATE.md`](templates/SLICE_INTAKE_TEMPLATE.md). **Orchestration:** [`docs/WORKFLOWS/CONTROL_TOWER.md`](WORKFLOWS/CONTROL_TOWER.md).

## Intent

ClassPulse evolves through **small, verifiable slices** rather than open-ended refactors. Each slice should leave the repo **healthier**: docs, tests, and scripts stay truthful.

## Slice contract template

Each slice should ship with:

1. **Goal** — one sentence outcome.  
2. **Non-goals** — what this slice will *not* touch.  
3. **User-visible behavior** — observable acceptance criteria.  
4. **Data effects** — Dexie schema version bumps, migrations, import/export impacts.  
5. **Verification** — exact commands run (`typecheck`, `lint`, `test`, `build`).  
6. **Follow-ups** — deferred items explicitly listed.

## Suggested near-term slices

Slices **1–4** are already represented in the current shell: persisted `activeMode`, explicit session lifecycle, participation quick capture, and behavior quick capture.

| Slice | Focus | Notes |
|-------|-------|-------|
| **Slice 5** | JSON export + confirmed import replace | **Shipped:** JSON export + confirmation-gated replace import, no merge (`DECISIONS.md` D14). Optional Google backup/export follows later (D10). |
| **Slice 6** | Bathroom quick-capture MVP | **Shipped:** `BathroomPanel` with Out/Back captures, Dexie `bathroomEvents`, JSON backup/import parity (schema v4). |
| **Slice 7** | Notes capture MVP | **Shipped:** optional `sessionNotes` on `SessionRecord`, `NotesPanel` textarea with debounced local save, JSON backup/import parity (Dexie schema still v4). |
| **Slice 8** | Assessments shell MVP | **Shipped:** `AssessmentsPanel` with `+ Got it` / `+ Needs reteach` captures, Dexie `assessmentEvents` (schema v5), JSON backup/import parity. No completion timestamps (per `DECISIONS.md` D7). |
| **Slice 9** | View-only closed-session history | **Shipped:** `AppShell` shows "Active now" status chip when session is live; "Recent closed sessions" read-only list (`<ul aria-label="Recent closed sessions">`) when closed sessions exist; active session excluded from history; no reopen/revive buttons. |

## Near-term strategic stabilization (2026-05-29)

Broad feature expansion is **paused** per `DECISIONS.md` D15 and `docs/STRATEGIC_POSITIONING.md`.

| Lane | Status | Notes |
|---|---|---|
| Verification green | **Done** | typecheck + lint + test (70/70) + build all pass |
| GCS-safe session summary export contract | **Next** | Docs only first; no integration until contract is explicit |
| iPad / PWA usability fixes | Allowed | Cosmetic / UX only; no new data model |

Teacher-editable event packs should follow after more of the fixed v1 modes have concrete capture surfaces in the product.

## Conflict handling

If a slice proposal conflicts with `docs/V1_SCOPE.md` or `DECISIONS.md`, **stop** and resolve documentation first. Prefer updating `DECISIONS.md` with a dated entry over informal chat agreements.
