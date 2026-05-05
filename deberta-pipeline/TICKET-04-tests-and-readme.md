# TSCAENG-432-4: Smoke test + README update

**Type:** Task
**Priority:** P1
**Estimate:** S
**Depends on:** TSCAENG-432-3

## Background
Lock the labeler-integration contract — including the 0.55 threshold and run-merging behavior — with a smoke test, and document the new entrypoint so the labeler team can invoke it.

## Acceptance Criteria
- [ ] Smoke test: feed a fixture request JSON with 5+ paragraphs across ≥2 distinct `file_path`s through the labeler entrypoint; assert the response is a valid `ChunkExportEntry` list.
- [ ] Test covers the threshold-drop case (a splice whose top score is below 0.55 produces no chunk).
- [ ] Test covers run-merging (consecutive same-label splices collapse into a single chunk; a different-label or unlabeled splice breaks the run).
- [ ] Test covers the dynamic-definitions override (different `label_definitions` produce different top labels for the same paragraphs).
- [ ] README adds a short "Labeler integration" section showing the subprocess invocation, a sample request/response, and a note on the splice + threshold + merge semantics.

## Technical Notes
Place the smoke test under `tests/` matching the repo's existing test layout. The README change goes in the pipeline's existing README — keep it under ~25 lines, just enough for the labeler team to copy-paste.
