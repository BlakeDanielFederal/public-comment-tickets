# LBLR-1: Settings dialog — API key entry

**Type:** Task
**Priority:** P1
**Estimate:** M
**Depends on:** None

## Background
The regulations.gov API key today must be set via env var or by hand-editing `~/.config/pdf-chunk-labeler/.env`. Add a Settings dialog so users can enter and validate the key from the UI.

## Acceptance Criteria
- [ ] New `Settings` Pydantic model with `regulations_gov_api_key: str | None`; persisted to `~/.config/pdf-chunk-labeler/.env` (existing location, keeps CLI workflows working).
- [ ] `GET /api/settings` returns the masked key state (e.g. last 4 chars only); `PUT /api/settings` accepts a new key and writes it.
- [ ] `POST /api/settings/validate-regulations-gov-key` pings regulations.gov with the supplied key and returns success/failure.
- [ ] Frontend `SettingsDialog` reachable from a gear icon in the top bar; masked input, "Validate" button, "Save" button.
- [ ] Key value never written to logs or error messages.

## Technical Notes
Reuse the env-file resolution path in `src/pdf_chunk_labeler/fetch_docket.py:53`. Validation is a single GET to a regulations.gov endpoint — fail closed with the response status. No keychain integration, no key rotation.
