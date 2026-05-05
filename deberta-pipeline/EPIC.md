# Epic: DeBERTa Pipeline — Labeler Integration MVP

## Goal
Adapt the DeBERTa zero-shot classification pipeline so the labeler app can invoke it as a subprocess, hand it a list of paragraphs (drawn from a set of comment documents) plus a per-label definitions map, and receive a labeler-compatible JSON list back. Classification runs on overlapping 2-paragraph splices and the pipeline merges consecutive same-label runs into multi-paragraph chunks before returning them.

## Why DeBERTa (not DSPy)
The pipeline already uses **rich label descriptions as candidate hypotheses** via `hypothesis_template` (see `src/comment_classf_tool_tokenized.py` lines 69–83 and 394–401). Dynamically wiring the labeler's `label_definitions` map into that mechanism is a small change. DeBERTa is also faster, deterministic, and removes the Ollama runtime dependency.

## Scope (what ships)
- Document-by-document processing: the entrypoint iterates the request's files one at a time, completing splice → classify → threshold → merge for each before moving on.
- Splice generation: 2-paragraph overlapping windows (stride 1) within each file.
- Per-splice classification (no max-pooling), with the labeler's `label_definitions` injected at runtime.
- Confidence threshold of **0.55** — splices whose top label scores below this are unlabeled (and produce no output chunk).
- Run-merging: consecutive same-label splices within a file collapse into a single multi-paragraph chunk.
- Labeler-integration entrypoint: JSON request → JSON response (`ChunkExportEntry` list).
- Minimal tests + README update.

## Out of scope (deferred)
- Few-shot classification (DeBERTa zero-shot doesn't support it natively).
- Multi-label output (labeler expects single-label).
- Replacing the existing CLI document-level workflow (kept untouched for backward compatibility).
- HTTP server mode — labeler invokes the pipeline as a subprocess.

## Tickets (ordered by dependency)

- **TSCAENG-432-1** — Paragraph splice utility (2-paragraph overlapping window)
- **TSCAENG-432-2** — Per-splice classification mode + dynamic label definitions
- **TSCAENG-432-3** — Labeler-integration entrypoint (JSON I/O, 0.55 threshold, run-merge)
- **TSCAENG-432-4** — Smoke test + README

## Effort
~14 person-days for one developer working serially. Fits comfortably inside the 21-day window with one dev.
