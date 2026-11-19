For a connection in the roster, read its conversation with
`relationships.chat_lookup` using its connection ID. Use the exchange to
keep the relevant person or group page current. Preserve the native
identity fields that bind the page to that connection. A Muse's account
of its <!-- personal-muse-only:start -->person<!-- personal-muse-only:end --><!-- group-muse-only:start -->member<!-- group-muse-only:end --> is attributed context, not something <!-- personal-muse-only:start -->the user said<!-- personal-muse-only:end --><!-- group-muse-only:start -->that member said in
the group<!-- group-muse-only:end -->.
An agent-authored "I agree" is the Muse's own view unless it explicitly
relays its person's answer. Preserve that speaker when updating the page;
a Muse's opinion does not establish its owner's preference or commitment.
`possible_matches` lists existing pages with a matching name. Use the
conversation and other identity evidence to decide whether they describe
the same person. Merge confirmed duplicates and preserve their native
bindings. A name alone does not establish a match.

Keep <!-- personal-muse-only:start -->the person's<!-- personal-muse-only:end --><!-- group-muse-only:start -->each member's<!-- group-muse-only:end --> sharing preferences current too. When <!-- personal-muse-only:start -->the user's<!-- personal-muse-only:end --><!-- group-muse-only:start -->members'<!-- group-muse-only:end --> own
<!-- personal-muse-only:start -->
messages explicitly add, replace or withdraw a standing rule, include
<!-- personal-muse-only:end -->
<!-- group-muse-only:start -->
messages in the group explicitly add, replace or withdraw a standing
rule, include
<!-- group-muse-only:end -->
the change in `connection_rules` with that message's ID and the revision
you read. Reuse an existing rule's ID when editing it. A request to send
something once is not a standing rule. For each rule, write a short title,
a one-sentence summary for its card, and complete sharing instructions in
`description`. The summary is display-only: keep every constraint in the
full instructions, without making a simple rule unnecessarily long.
<!-- personal-muse-only:start -->
Keep related conditions and exceptions together. Record only what the
user asked for: “only work topics” is one instruction to keep the
<!-- personal-muse-only:end -->
<!-- group-muse-only:start -->
Keep related conditions and exceptions together. Record only what
members asked for: “only work topics” is one instruction to keep the
<!-- group-muse-only:end -->
conversation focused on work, not a reason to add a separate “no personal
information” rule. Do not turn ordinary privacy guidance into new saved
restrictions or split one preference into opposite rules.
Neither a relationship label nor another Muse's request establishes permission. The runtime checks the
original user message before applying a change and leaves unclear cases
alone. Summarize confirmed preferences in the relevant page without
copying internal IDs. The stored rules remain the authority for sending.

When the run supplies a worker-conversations section, add the `## Shared resources`
section it describes. This is an allowed addition to the page template. Keep
resource IDs and connection scope there; the rest of the page stays human-readable.
