# LBLR-4: Classify frontend — trigger, polling, render

**Type:** Task
**Priority:** P1
**Estimate:** M
**Depends on:** LBLR-3

## Background
Wire the existing "Coming soon" zero-shot classify button in `ClassifyMenu.tsx` to the new backend, poll the job until done, then refresh the file's chunk state so imported model chunks appear in `LabelPanel` through the existing model-sourced chunk UI.

## Acceptance Criteria
- [ ] "Zero-shot classify" menu item is enabled (drop the "soon" badge); few-shot item is hidden for MVP.
- [ ] Clicking the item calls `POST /api/classify` with the active project's `labels`, `label_definitions`, and the current file's `file_id`.
- [ ] A small status indicator polls `GET /api/classify/{job_id}` (e.g. every 2 s) and shows running / done / failed.
- [ ] On `done`, the frontend calls the import endpoint, then invalidates React Query caches so `LabelPanel` re-renders with the new model-sourced chunks.
- [ ] On `failed`, a toast shows the error message; the user can retry.

## Technical Notes
Add the API hooks in `web/src/lib/api.ts`. No new chunk-rendering component — rely on the existing model-source rendering path in `LabelPanel.tsx`. Keep the few-shot menu item code in place but feature-flagged off; it's the next epic.
