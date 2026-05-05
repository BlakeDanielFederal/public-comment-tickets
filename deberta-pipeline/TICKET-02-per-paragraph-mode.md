# TSCAENG-432-2: Per-splice classification mode + dynamic label definitions

**Type:** Task
**Priority:** P1
**Estimate:** M
**Depends on:** TSCAENG-432-1

## Background
`classify_single_comment` (lines 352–466) currently chunks long documents and max-pools across them. We need a per-splice mode that classifies each 2-paragraph splice independently and returns one result per splice. The expected calling pattern is one invocation per file (caller passes that file's splice list), so this method does not need to track or aggregate across files. We also need to accept a `label_definitions` map at runtime so the labeler can pass project-specific descriptions instead of relying on the hardcoded `TSCA_LABEL_DESCRIPTIONS` (lines 69–83).

## Acceptance Criteria
- [ ] New method (or branch) that classifies a list of splices and returns per-splice results — no max-pooling.
- [ ] Each result includes the splice's `start_paragraph_index`, `end_paragraph_index`, all per-label scores, and the top label + confidence.
- [ ] Accept `label_definitions: dict[str, str]` as a runtime argument; when provided, it replaces `TSCA_LABEL_DESCRIPTIONS` for that classification call.
- [ ] When `label_definitions` is omitted, behavior is unchanged (uses the hardcoded dict).
- [ ] `_map_description_results_to_labels` (lines 324–350) works with the dynamic dict.
- [ ] Existing document-level CLI path remains untouched and produces identical output for a baseline fixture.

## Technical Notes
Easiest approach: parameterize the classifier instance — add `self.label_descriptions` set in `__init__`/`load_model` and overridable per-call. The existing `candidate_descriptions = list(self.TSCA_LABEL_DESCRIPTIONS.values())` line at 395 becomes `list((label_definitions or self.TSCA_LABEL_DESCRIPTIONS).values())`. Keep the hypothesis template configurable as it is today.
