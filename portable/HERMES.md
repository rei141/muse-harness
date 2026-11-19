# Using this with Hermes Agent (Nous Research)

Hermes is the closest structural match to Muse: it also assembles its
system prompt from SOUL.md / MEMORY.md / USER.md / AGENTS.md style
files, and its pillars (memory, skills, soul, crons, self-improving
loop) map almost one-to-one. Expect an afternoon of adaptation, not a
rewrite.

## Mapping

| Muse piece | Hermes home |
|---|---|
| `portable/SOUL.md` | your Hermes SOUL.md (persona) |
| `portable/CORE_PROMPT.md` | merge into SOUL.md or AGENTS.md; don't paste alongside the full Muse system prompt |
| Long-term memory (`MEMORY.md`) | Hermes MEMORY.md — keep it curated and small; Hermes deliberately caps memory size, so promote only what lasts |
| User profile (`USER.md`) | Hermes USER.md |
| Operating notes (`AGENTS.md`) | Hermes AGENTS.md |
| Skills (`08_skills/`) | Hermes skills directory — the SKILL.md folder format is the shared agentskills.io standard; copy selectively |
| Loop prompts (`07_loop_engineering/`) | Hermes cron jobs, using `LOOP_RECIPES.md` here as the instruction bodies |
| Connectors (`09_connectors/`) | no equivalent; replace with Hermes tools / MCP servers per service |

## Steps

1. Install Hermes and connect a model. Note that the model is the
   ceiling: the prompt engineering here assumes strong tool calling
   and a long context. A weaker model will follow the tone and drop
   the discipline.
2. Lay down SOUL.md, USER.md, AGENTS.md and a fresh, empty MEMORY.md.
   Do not import another user's memory files — memory is the most
   personal layer and the least portable thing in this repo.
3. Copy in the skills you actually need from `08_skills/`, then read
   each one and rewrite any step that names a Muse-only CLI or flow
   (paths under `/opt/hatch/bin`, approval cards, Muse connectors) to
   the Hermes equivalent.
4. Recreate the loops from `LOOP_RECIPES.md` as cron jobs. Start with
   memory upkeep and the nightly synthesis; add the rest once those
   run clean.
5. Run both agents in parallel for a week on low-stakes work and
   compare outputs before trusting the port with anything real.

## What will feel different

- Approvals: Muse's approval-card flow for sends, purchases and
  permission changes has no exact twin; approximate it with Hermes'
  confirmation settings and keep the agent's blast radius small until
  you trust it.
- Connectors: Muse's per-service docs encode a lot of hard-won
  operational detail (rate limits, recovery flows). On Hermes you
  rebuild that knowledge per integration.
- The model: Muse Spark is tuned for this harness. The same files on
  a different model give a recognisably similar but noticeably
  different agent.
