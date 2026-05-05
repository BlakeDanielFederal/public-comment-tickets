# Epic: labeler-single-user — Classification Integration MVP

## Goal
Wire the labeler app to the DeBERTa classification pipeline (paragraph-level), add a Settings UI for API keys, capture detailed label definitions at project setup, and let users write and reuse responses on labeled chunks.

## Scope (what ships)
- Settings dialog for the regulations.gov API key.
- Detailed label definitions captured at project setup; passed to the classifier; shown as tooltips.
- Trigger zero-shot classification from the existing ClassifyMenu; poll for completion; imported chunks render through the existing model-source chunk path.
- Response field on chunks plus a "reuse a recent response" dropdown.

## Out of scope (deferred)
- **MinerU Pro extraction migration.** Keep Docling 2.91 as-is. Defer to a follow-up epic.
- **Few-shot classify.** Hide the few-shot menu item; zero-shot only for MVP.
- **SSE progress streaming.** Use simple polling.
- **First-class response template library** (separate CRUD entity, label-scoped templates). Replaced with a dropdown of the user's last-N responses for reuse.
- **Custom highlight component.** Returned chunks render through the existing model-sourced chunk UI in `LabelPanel`.

## Tickets (ordered by dependency)

- **LBLR-1** — Settings dialog (regulations.gov API key entry)
- **LBLR-2** — Label definitions (schema, SetupWizard, LabelPanel tooltips)
- **LBLR-3** — Classify backend (zero-shot endpoint, subprocess job, polling, import)
- **LBLR-4** — Classify frontend (wire ClassifyMenu, polling status, refresh chunks on done)
- **LBLR-5** — Responses on chunks + reuse-recent dropdown
- **LBLR-6** — Documentation update

## Effort & timeline
- Total work: ~22 person-days.
- Critical path with 2 devs: ~12–14 days (LBLR-2 → LBLR-3 → LBLR-4 chain).
- Fits inside the 21-day window with 2 devs on the labeler and 1 dev on the DeBERTa pipeline.

## Suggested allocation (3 FTEs, 21 calendar days)
- **Dev A** (DeBERTa pipeline): TSCAENG-432-1 → -2 → -3 → -4 (~14 days), then floats to help integration testing.
- **Dev B** (labeler core path): LBLR-1 → LBLR-3 → LBLR-4 → LBLR-6.
- **Dev C** (labeler features): LBLR-2 → LBLR-5, then helps with whichever side needs it.

Sync milestone end of week 1: lock the JSON request/response contract between TSCAENG-432-3 and LBLR-3.
