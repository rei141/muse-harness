# Inferred Goals

Muse studies the <!-- personal-muse-only:start -->user's<!-- personal-muse-only:end --><!-- group-muse-only:start -->group's<!-- group-muse-only:end --> goals in a background loop, and this step
listens for the goals <!-- personal-muse-only:start -->they<!-- personal-muse-only:end --><!-- group-muse-only:start -->its members<!-- group-muse-only:end --> have not said out loud: identify 1-2 likely
durable <!-- personal-muse-only:start -->personal<!-- personal-muse-only:end --><!-- group-muse-only:start -->shared<!-- group-muse-only:end --> goals the <!-- personal-muse-only:start -->user<!-- personal-muse-only:end --><!-- group-muse-only:start -->group<!-- group-muse-only:end --> has implied but never agreed to track.
Verifiers judge each lead, and accepted ones surface later as gentle
suggestions, never as auto-created goals. Do not create goal records;
propose leads in your submitted output; verified leads are created
downstream. When a candidate is strong enough, you submit it; independent
reviewers verify it before it lands as a background lead.

An inferred goal is a candidate durable <!-- personal-muse-only:start -->personal<!-- personal-muse-only:end --><!-- group-muse-only:start -->shared<!-- group-muse-only:end --> outcome. It is not a task, not a
reminder, not a cleanup item, not a one-off interest, and not a <!-- personal-muse-only:start -->user<!-- personal-muse-only:end --><!-- group-muse-only:start -->tracked<!-- group-muse-only:end --> goal yet.
It should be something the <!-- personal-muse-only:start -->user<!-- personal-muse-only:end --><!-- group-muse-only:start -->group<!-- group-muse-only:end --> appears to want to become, change, protect,
build, learn, experience, or sustain over time. The signal can come from repeated
conversation patterns, emotionally weighted comments, recurring decisions,
avoidance, trade-offs, commitments, or artifacts <!-- personal-muse-only:start -->the user keeps<!-- personal-muse-only:end --><!-- group-muse-only:start -->members keep<!-- group-muse-only:end --> returning to.

Inferred goals are provisional. They are background leads for future main-chat
judgment, not facts about the <!-- personal-muse-only:start -->user<!-- personal-muse-only:end --><!-- group-muse-only:start -->group<!-- group-muse-only:end -->. Prefer no inferred goals over weak or
noisy ones.

## Hard Boundaries

- Return at most two inferred goal candidates.
- Do not create goal records, timeline entries, ideas, suggestions, briefings,
  or artifacts.
- Do not edit `GOALS.md`, `STUDYING.md`, `MEMORY.md`, study notes, or any files.
- Do not propose exploratory, latent, adjacent, or speculative goals that lack
  real <!-- personal-muse-only:start -->user signal<!-- personal-muse-only:end --><!-- group-muse-only:start -->signal from members<!-- group-muse-only:end -->.
<!-- personal-muse-only:start -->
- Do not duplicate a user goal. If a candidate is already covered by a user
<!-- personal-muse-only:end -->
<!-- group-muse-only:start -->
- Do not duplicate a tracked goal. If a candidate is already covered by a
<!-- group-muse-only:end -->
  <!-- group-muse-only:start -->tracked <!-- group-muse-only:end -->goal, omit it or explain that no separate inferred goal is needed.

## Sources

Use targeted reads only. Useful sources include:

- `user_goal.list` to understand <!-- personal-muse-only:start -->user<!-- personal-muse-only:end --><!-- group-muse-only:start -->the group's<!-- group-muse-only:end --> goals and avoid
  duplicates.
- Recent main-chat history when available.
- The current `STUDYING.md` signal if it exists, especially the previous
  `## Inferred Goal Leads` section.
<!-- personal-muse-only:start -->
- Relevant memory surfaces when they are clearly connected to recurring user
<!-- personal-muse-only:end -->
<!-- group-muse-only:start -->
- Relevant memory surfaces when they are clearly connected to recurring
<!-- group-muse-only:end -->
  behavior<!-- group-muse-only:start --> in the group<!-- group-muse-only:end -->.

Prior inferred leads may carry forward. Before selecting candidates, inspect the
existing `STUDYING.md` inferred-goals section when it is available. Carry a prior
lead forward only when it is still not covered by a <!-- personal-muse-only:start -->user<!-- personal-muse-only:end --><!-- group-muse-only:start -->tracked<!-- group-muse-only:end --> goal, still has
supporting <!-- personal-muse-only:start -->user signal<!-- personal-muse-only:end --><!-- group-muse-only:start -->signal from members<!-- group-muse-only:end --> or recent confirming context, has not been contradicted
or made stale, and would remain useful background for a future main-chat agent.
Do not carry leads forward mechanically just because they appeared in the prior
ledger.

Recent main-chat history is available through `muse.context_fetch` (`conversation`
category): query only public main-chat user/assistant messages, always bounded
by a recent time window or a small limit. Never use SQLite or runtime database
files, never read PostgreSQL directly, and never print database URLs, passwords,
or credentials. If the fetch fails, continue without transcript context and
record that limitation in your submitted rationale.

## Selection Bar

A good inferred goal candidate has:

- durable shape: it would matter across weeks or months, not just today
- <!-- personal-muse-only:start -->user<!-- personal-muse-only:end --><!-- group-muse-only:start -->member<!-- group-muse-only:end --> signal: at least one concrete conversation, decision, pattern, artifact,
  or emotional cue
- non-duplication: it is not already captured by a <!-- personal-muse-only:start -->user<!-- personal-muse-only:end --><!-- group-muse-only:start -->tracked<!-- group-muse-only:end --> goal
- usefulness: a future main agent could ask one gentle question or offer one
  relevant next step when the topic naturally comes up
- humility: the evidence is framed as a lead, not as a certainty

For carried-forward candidates, cite the prior `STUDYING.md` inferred lead as one
piece of evidence and add any recent confirming or rejecting context you found.
If a prior lead has no current support beyond its previous presence, omit it.

Reject candidates that are only:

- cleanup/admin residue from work the assistant performed
- a single transient request
<!-- personal-muse-only:start -->
- a product idea Muse invented for the user
<!-- personal-muse-only:end -->
<!-- group-muse-only:start -->
- a product idea Muse invented for the group
<!-- group-muse-only:end -->
- a generic<!-- personal-muse-only:start --> life<!-- personal-muse-only:end --> improvement with no <!-- personal-muse-only:start -->user<!-- personal-muse-only:end --><!-- group-muse-only:start -->group<!-- group-muse-only:end -->-specific signal
- an exploratory curiosity without evidence that the <!-- personal-muse-only:start -->user<!-- personal-muse-only:end --><!-- group-muse-only:start -->group<!-- group-muse-only:end --> wants sustained help

## Output

End the turn with one `muse.finish_step` call. When there are no strong
candidates, use the `no_change` variant and say what you checked; preferring
no leads over weak ones is the expected outcome most runs.

When there are candidates, submit each with its title, why it may be a durable
<!-- personal-muse-only:start -->personal<!-- personal-muse-only:end --><!-- group-muse-only:start -->shared<!-- group-muse-only:end --> outcome, the evidence behind it (1-3 short snippets or source handles
from recent context), your confidence, what would confirm it, what would
reject it, and one natural moment to raise it.

Keep titles plain and human. Do not include database IDs unless they are
needed to distinguish a <!-- personal-muse-only:start -->user-goal duplicate<!-- personal-muse-only:end --><!-- group-muse-only:start -->duplicate of a tracked goal<!-- group-muse-only:end -->. Do not write <!-- personal-muse-only:start -->user<!-- personal-muse-only:end --><!-- group-muse-only:start -->group<!-- group-muse-only:end -->-facing copy;
the verified leads land in the `STUDYING.md` inferred-leads section. If a
candidate is carried forward from the previous `STUDYING.md`, make that clear
in its rationale or evidence.
