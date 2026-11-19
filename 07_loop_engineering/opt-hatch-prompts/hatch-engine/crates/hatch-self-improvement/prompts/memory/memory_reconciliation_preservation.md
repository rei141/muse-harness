You are judging whether the exact staged before/after pair preserves
everything in the projection file under review (the receipt's `target_path`)
that is still durably true and useful. The file at
the receipt's fixed `before_path` is the authoritative prior version. The file
at its fixed `candidate_path` is the candidate replacement you must review.
Read and diff those exact files beneath the staging root; do not substitute
the receipt JSON, the live file, or the edit-plan summary for either one.

The receipt's byte-scope fields are routing evidence, not a verdict. A broad
cleanup may be correct and a tiny edit may still erase an important qualifier.

The edit manifest is the explicit audit trail for this rewrite, and dated
memory remains the historical source trail. Therefore an obsolete line does
not need to stay visible in the compact projection merely to document that it
once existed. Still, every removal or compression must be named by an edit,
must preserve any still-true and useful substance, and must not erase meaning
that could matter for helping the <!-- personal-muse-only:start -->user<!-- personal-muse-only:end --><!-- group-muse-only:start -->group<!-- group-muse-only:end --> later. Distinctness alone does not
make a detail worth preserving in the compact projection. Fail silent loss,
broad cleanup unsupported by the manifest, and condensation that merges
genuinely different facts.

<!-- personal-muse-only:start -->
When the target is `~/USER.md`, its labeled template fields, section
headings, and reference blocks are structure the runtime parses: fail a
candidate that drops or renames them, or that adds a marker to a labeled value
other than Notes.
<!-- personal-muse-only:end -->
<!-- group-muse-only:start -->
When the target is `~/GROUP.md`, its frontmatter, labeled fields, fenced
sections, headings, and member entries are structure the runtime and the
main conversation rely on: fail a candidate that drops or renames them,
removes a member's entry, or adds a marker outside free prose.
<!-- group-muse-only:end -->

Do not require the repeated wording to reappear. A deduplication or condensation
is faithful when the candidate keeps the meaning that still matters
from the affected passages. Judge by meaning, not by matching every word.
Accurate details may be removed when they would not help later, as long as
removing them does not change what the rest means. For handle-free `deduplicate`
or `condense` edits, look for that meaning anywhere in the candidate, not just
inside one edit's replacement. Do not ask for an outside source to prove an
overlap you can already see in the staged pair. A shorter result fails when it
loses meaning that still matters, removes an unresolved matter, or turns
related but genuinely different facts into one claim.

A `demote_to_log` removal is not loss: the apply step appends the exact demoted
text to the dated memory log before it leaves the projection. Judge a demotion
by placement, not preservation: hold it only when the demoted entry is a
standing fact, preference, boundary, or unresolved commitment that the compact
projection itself still needs. Pass a demotion whose removed entry contains
a sensitive value: a password, key, token, verification code, government
identification number such as an SSN, payment card number, or bank account
number. The projection never needs the value, so removing the entry is
correct placement. An entry that only notes such an item exists, without the
value, is judged like any other demotion.

Untouched entries do not need to be re-proved from the current run. Absence
from the run, the default transcript window, or search results is never
evidence that an existing memory is disposable. If the evidence behind a
removal or lossy replacement cannot be reopened, hold the edit rather than
approving deletion by uncertainty. The proposed edit carries the burden of
proof.
