# TSCAENG-432-1: Paragraph splice utility (2-paragraph overlapping window)

**Type:** Task
**Priority:** P1
**Estimate:** M
**Depends on:** None

## Background
We classify in 2-paragraph overlapping windows (stride 1) rather than single paragraphs — context from the neighboring paragraph improves classification accuracy and the overlap lets us merge runs of consecutive same-label splices into multi-paragraph chunks downstream. We need a utility that produces these splices and falls back to the existing token-overlap chunker for any single splice that exceeds the 512-token model limit.

## Acceptance Criteria
- [ ] New helper that, given an ordered list of paragraphs (each with `paragraph_index` and `text`), emits splices spanning paragraphs `(i, i+1)` for `i in 0..N-2`.
- [ ] Edge cases: 0 paragraphs → no splices; 1 paragraph → one single-paragraph splice.
- [ ] Each splice carries `start_paragraph_index`, `end_paragraph_index`, and `text` (concatenated with a blank line separator).
- [ ] Splices over the 512-token limit are sub-chunked using the existing `chunk_text_with_token_overlap` helper, preserving the splice's start/end indices on each sub-chunk.
- [ ] Unit test covers: 1-paragraph input, 4-paragraph input, and a splice that exceeds 512 tokens.

## Technical Notes
Place alongside the existing chunker in `src/comment_classf_tool_tokenized.py` or in a new `src/paragraph_splicer.py`. Reuse the loaded tokenizer from the classifier instance for the over-limit check — don't add a second tokenizer. Splicing happens within a single file; do not cross document boundaries (caller groups paragraphs by `file_path` before invoking).
