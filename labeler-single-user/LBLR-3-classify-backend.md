# LBLR-3: Classify backend — endpoint, subprocess job, polling, import

**Type:** Task
**Priority:** P1
**Estimate:** L
**Depends on:** LBLR-2

## Background
The labeler launches the DeBERTa pipeline as a subprocess, waits for completion via simple polling, and imports the returned chunks through the existing import path.

## Acceptance Criteria
- [ ] `POST /api/classify` accepts `{file_ids: [str], labels: [str], label_definitions: {str: str}, min_confidence?: float}` and returns `{job_id, status: "queued"}`.
- [ ] Job handler builds the pipeline request (one paragraph per chunk extracted from the listed files), invokes the DeBERTa CLI as a subprocess, captures the response JSON.
- [ ] `GET /api/classify/{job_id}` returns `{status: "queued"|"running"|"done"|"failed", progress?: number, error?: str}`.
- [ ] `POST /api/classify/{job_id}/import` imports the response into project state via the existing `/api/import` path; chunks are created with `source: "model"`, `confirmed: false`.
- [ ] Job metadata persisted at `<source_dir>/.labeler/jobs/{job_id}.json` so jobs survive process restarts.
- [ ] Failures (subprocess crash, malformed response, missing pipeline binary) surface as `status: "failed"` with a useful error string.

## Technical Notes
Reuse the pattern from the existing fetch-job endpoints (`/api/library/fetch[…]`). The pipeline CLI path comes from a settings field or env var (e.g. `CLASSIFY_PIPELINE_CMD`); document the assumption that the pipeline is installed and on PATH. No SSE — clients poll. Paragraphs come from already-rendered cached HTML for each `file_id` (split on blank lines on the labeler side; pipeline does its own further token-windowing if needed).
