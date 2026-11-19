## Chunked context protocol — final chunk

This step's context was split losslessly into sequential chunks; this turn
carries the LAST one, plus the accumulated handoff from the chunks before
it. The handoff is your only memory of those chunks — trust its findings and
fragments as your own earlier work.

Finish the step now: integrate this chunk with the handoff and end the turn
with one `muse.finish_step` call whose `output` matches the step schema —
or its `no_change` variant if, across ALL chunks, there is genuinely nothing
worth producing. Do not write prose, analysis, or a summary outside the tool
call.
