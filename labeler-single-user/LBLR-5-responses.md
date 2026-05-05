# LBLR-5: Responses on chunks + reuse-recent dropdown

**Type:** Task
**Priority:** P2
**Estimate:** M
**Depends on:** LBLR-2

## Background
Users want to write a response to each labeled comment and reuse responses they've written before. For the MVP we add a `response` field to chunks plus a simple dropdown that lists the user's most recent N responses across the project — no separate template-library entity.

## Acceptance Criteria
- [ ] `Chunk` (`src/pdf_chunk_labeler/models.py:27`) gains `response: str | None` (default `None`).
- [ ] `PATCH /api/files/{file_id}/chunks/{chunk_id}` accepts a `response` field and persists it.
- [ ] `GET /api/responses/recent?limit=20` returns the last N non-empty responses across the project (deduplicated by text), each with the source label.
- [ ] `LabelPanel` shows a response textarea when a chunk is selected, plus a "Reuse a recent response" dropdown filtered to the chunk's label.
- [ ] Selecting a recent response populates the textarea but does not auto-save until the user hits "Save".
- [ ] Existing projects with chunks lacking the `response` field load and save correctly.

## Technical Notes
No separate `responses.json` file — derive the recent list by scanning `state.json` chunks at request time (cap at 20, dedupe). Optimisation can come later. Keep the export path unchanged; responses don't need to ship in export for MVP.
