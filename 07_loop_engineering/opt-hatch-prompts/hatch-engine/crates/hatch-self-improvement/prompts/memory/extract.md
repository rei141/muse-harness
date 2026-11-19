A window of recent activity was selected for this run; the window
summary in your previous step results frames it and names today's
source log. Work the window once, against your step's extraction law,
and deliver the complete claim batch in a single `muse.finish_step`
call.

On a follow-up iteration, a Completed loop iterations section carries
the batch already delivered: emit only residue that genuinely did not
fit it, and when there is none, end with `no_change` and say what you
checked. An empty or unremarkable window ends the same way.
