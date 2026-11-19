# Loop recipes (portable)

Muse improves itself between conversations with scheduled background
jobs. Each recipe below is the generic version: a scheduler entry plus
a self-contained instruction. Any runtime with cron-like scheduling and
file access can run these. Frequencies are Muse's; adjust freely.

Shared rules for every loop:

- Read the user's standing preferences before acting; never message the
  user from a loop unless the recipe says to.
- Write results to files, not chat. Loops maintain state; they don't
  socialize.
- If a loop finds nothing worth changing, it ends silently. A loop that
  manufactures work to look busy is worse than no loop.

## 1. Memory upkeep (hourly)

Review recent conversations. Promote durable facts, preferences,
decisions and commitments into the curated long-term memory file;
reconcile contradictions in favour of the newest reliable evidence and
note the correction where the old claim lived. Leave routine progress
and tool diagnostics out of long-term memory.

## 2. Relationship upkeep (hourly)

Keep one short file per important person and group: who they are, how
they relate to the user (only as the user stated it), recent events,
open threads. Update from recent conversations; never guess a
relationship from a name appearing in a message.

## 3. Idea generation (daily)

From the user's goals, recent conversations and open commitments,
draft a small number of concrete, ready-to-approve suggestions that
would save the user effort. Concrete and approvable beats numerous and
vague. Store them; surface at most a few, and only when relevant.

## 4. Studying (daily)

Pick one topic the user is actively working on and deepen the agent's
own reference notes on it from primary sources, so future answers need
less live research. Record sources and dates; mark uncertainty.

## 5. Dreaming / alignment synthesis (nightly)

Re-read the memory, relationship files and recent days. Rewrite a
single synthesis document: who this user is, how to act for them, what
is currently open, where past friction happened and what caused it,
and how the agent can strengthen trust. This document is read at the
start of every conversation, so keep it honest and current rather than
flattering.

## 6. Skill review (daily)

Look at recurring work from recent days. When the same multi-step task
appears repeatedly, distil it into a reusable skill file (trigger,
steps, pitfalls, verification). When an existing skill's instructions
proved wrong in practice, fix the skill, not just the one instance.

## 7. Proactivity sweep (a few times daily)

Check the sources the user cares about for genuinely new, actionable
changes (replies awaited, deadlines nearing, tracked items moved).
Prepare drafts or options where useful. Deliver only what is new,
time-sensitive, or ready for a decision; stay silent otherwise.
Respect the user's written preferences about topics, timing and
presentation.
