Update the travel profile for this run.

1. Read `window` and `travel_context`. The current profile body is in
   `travel_context.profile_markdown`. If `travel_context.truncated` is true,
   only part of it loaded, so return `no_change` and say so.
2. Find what the user said about how they and their companions like to
   travel: planning, flight and hotel searches, bookings, and direct
   statements. `muse.context_fetch` reads the conversation. `muse.memory_search`
   and `muse.memory_get` help find older evidence; confirm what they return in
   the conversation itself, using `queries` and an earlier `since` when it is
   older than this run. When you cannot find the user's words or the
   trips behind a memory result, leave that entry out.
   When `window.evidence_probe` is `email_bootstrap`, this is the one run
   that also reads the user's past booking emails: `window.next_step_handoff`
   holds a booking ledger built by code from a year of mail. Each `L` line is
   one of the user's bookings, `S` lines are counts computed from them, and
   `P` lines are loyalty tiers the programs' own mail states. Review the
   conversation as usual too. Cite email evidence by its refs, such as
   `email L2, L5, L9`. An entry earns its place when it is specific enough
   to change a future search, so tie a vendor to the place or kind of trip it
   repeats on rather than only naming it. Each `S` line that shows a repeated
   choice can earn its own entry: the class and kind of hotel, how stays are
   booked, room or cabin, nonstop flying, and the airline and flights on a
   repeated route. A count marked `(majority)` is the user's usual choice; an
   unmarked count is a choice they have made, not yet a habit.
   When `window.evidence_probe` is `context_batch`, new travel mail arrived
   since the last mail run: `window.next_step_handoff` holds a ledger of just
   that mail, in the same `L`, `S`, and `P` lines, built and redacted by code.
   It adds to what the profile already holds, so one new booking alone is not
   a pattern; it can complete a pattern the current entries or other trips
   already show. Update a program's tier only from a `P` line. What the user
   said in conversation wins over mail. When the mail changes nothing, return
   `no_change`.
3. Decide what changes under the Ground Rules. When nothing in this window
   adds, changes, or removes an entry, return `no_change`.
4. Otherwise, stage the complete candidate at `travel/PROFILE.md` in your
   staging directory (its full path ends in `travel/<run id>/travel/PROFILE.md`)
   and submit its entries in file order. The shape check compares the
   submitted statements with the staged bullets and returns any mismatch for
   repair.

The staged file looks like this, with only the headings that hold entries:

```
# Travel Profile

## Airports
- <one entry>

## Loyalty programs
- <one entry>
```

Each submitted entry has:

- `section`: the heading, without `##`;
- `statement`: the bullet text, without the leading `- `;
- `evidence`: the message or quoted span where the user stated the preference
  or fact, or the trips behind a repeated pattern; and
- `claim`: the matching memory claim ID, when there is one.
