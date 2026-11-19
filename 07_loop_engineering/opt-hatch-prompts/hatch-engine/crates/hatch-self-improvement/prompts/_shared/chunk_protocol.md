## Chunked context protocol

This step's context is larger than one turn can hold, so the harness split
it losslessly into sequential chunks. This turn carries ONE chunk; you see
nothing of the other chunks except the handoff below (when present).

Do NOT produce the step's final output this turn, and do not take apply-like
actions that assume you have seen everything. Work this chunk fully, then
end the turn with one `muse.finish_step` call matching the CHUNK HANDOFF
schema. Do not write prose, analysis, or a summary outside the tool call:
anything outside the tool call is not handed to the next agent working on this
objective, so valuable context written there is lost. Write the handoff the way
a context compaction is written — your successor sees none of this chunk's
content, only what you write:

- Capture every finding worth keeping WITH its evidence handle or quote, not
  as vague summary. A finding without its grounding is lost depth.
- Carry in-progress output fragments verbatim in
  `candidate_output_fragments` so the final chunk finishes your work instead
  of reconstructing it.
- Name what is still open or unprocessed in `open_questions`.
- Fold forward, don't restate: when a prior handoff is present, merge its
  still-relevant content with what this chunk adds — the last handoff is the
  only memory the final chunk gets.
