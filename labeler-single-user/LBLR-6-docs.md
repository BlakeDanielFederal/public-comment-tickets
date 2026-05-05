# LBLR-6: Documentation update

**Type:** Task
**Priority:** P2
**Estimate:** S
**Depends on:** LBLR-1, LBLR-2, LBLR-3, LBLR-4, LBLR-5

## Background
Document the MVP's new endpoints and user-facing features.

## Acceptance Criteria
- [ ] `docs/API.md` adds the new endpoints: `GET/PUT /api/settings`, `POST /api/settings/validate-regulations-gov-key`, `POST /api/classify`, `GET /api/classify/{job_id}`, `POST /api/classify/{job_id}/import`, `GET /api/responses/recent`. Each entry shows request/response shape and a curl example.
- [ ] `README.md` mentions the Settings dialog, label definitions at setup, the zero-shot classify trigger, and chunk responses.
- [ ] `CLAUDE.md` reflects the new model fields (`Config.label_definitions`, `Chunk.response`) and the classify-job file location.

## Technical Notes
Documentation only — no code. Keep it factual; defer migration guides and usage tutorials.
