# TSCAENG-432-3: Labeler-integration entrypoint (JSON I/O, threshold, run-merge)

**Type:** Task
**Priority:** P1
**Estimate:** M
**Depends on:** TSCAENG-432-2

## Background
The labeler invokes this pipeline as a subprocess. We need a single entrypoint that reads a JSON request file (paragraphs + labels + definitions) and processes it **document by document**: for each file, generate splices, classify them, apply the 0.55 confidence threshold, merge runs of consecutive same-label splices into multi-paragraph chunks, and append those chunks to the output. After all files are processed, write a JSON response file matching the labeler's `ChunkExportEntry` import schema.

## Acceptance Criteria
- [ ] New CLI flag pair (e.g. `--labeler-request <in.json> --labeler-response <out.json>`) that runs in single-shot mode.
- [ ] Request schema accepted: `{labels: [str], label_definitions: {str: str}, min_confidence?: float, paragraphs: [{file_path: str, paragraph_index: int, text: str}]}`.
- [ ] Paragraphs are grouped by `file_path` (preserving `paragraph_index` order). Each file is processed end-to-end (splice → classify → threshold → merge) before moving to the next; splice generation, classification, and run-merging never cross file boundaries.
- [ ] Default threshold is **0.55** (overridable via `min_confidence` in the request). A splice's top label is assigned only if its score > threshold; otherwise the splice carries no label.
- [ ] **Run-merging:** consecutive labeled splices within a file that share the same top label are collapsed into a single output chunk whose `chunk_text` is the union of the underlying paragraphs (deduplicated, joined with blank lines) in original order. A standalone labeled splice (no same-label neighbor) emits a single chunk on its own. Unlabeled splices contribute nothing.
- [ ] Response schema produced: a JSON list of `{file_path: str, chunk_text: str, label: str}` — one entry per merged chunk.
- [ ] On fatal error, exits non-zero with a structured error JSON written to stderr (`{error: str, file_path?: str}`).

## Technical Notes
Wire this in `src/comment_classf_tool_tokenized.py` `main()` (lines 1076–1191). Outer loop iterates files in the request; inner work reuses the per-splice classification path from TSCAENG-432-2. Implement run-merging as a simple linear scan over the splices of the current file: track current run label; when the next splice's labeled top breaks the run, emit a chunk and start a new run. Keep all I/O at this layer — the classifier itself stays pure. No HTTP, threading, or daemon mode.
