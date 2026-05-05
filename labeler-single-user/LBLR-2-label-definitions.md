# LBLR-2: Label definitions — schema, setup, display

**Type:** Task
**Priority:** P1
**Estimate:** M
**Depends on:** None

## Background
Users want to add markdown descriptions to each label at project setup so the model can use them and so they're visible as tooltips while labeling. The DeBERTa pipeline already classifies on label *descriptions* via its hypothesis template, so these definitions flow directly into the model.

## Acceptance Criteria
- [ ] `Config` (`src/pdf_chunk_labeler/models.py:21`) gains `label_definitions: dict[str, str]` (default empty).
- [ ] `SetupWizard.tsx` shows a textarea per label for a markdown definition.
- [ ] `LabelPanel` shows a small info icon next to each label; on hover/click, renders the definition (sanitized markdown).
- [ ] Existing projects without `label_definitions` load and save without errors.
- [ ] When a label is deleted, its definition entry is also removed.

## Technical Notes
Use `react-markdown` with `rehype-sanitize` for safe rendering — no raw HTML. Keep definitions under ~500 chars in the UI affordance but don't enforce server-side limits. `PUT /api/config` already accepts the full Config so no new endpoint is needed.
