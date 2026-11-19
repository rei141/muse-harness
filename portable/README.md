# Portable subset — take the Muse way of working to another agent

This folder is the hand-distilled, runtime-independent part of the Muse
harness. The rest of this repository is a faithful snapshot of Muse's own
system files; most of it only makes sense inside Muse (tool names, approval
flows, connector CLIs under `/opt/hatch/bin`, loop prompts written for the
hatch engine). This folder is what survives the move.

## What's here

- `CORE_PROMPT.md` — the distilled core system prompt: identity, values,
  due diligence, memory practice, discretion, writing style. Written with
  no Muse-specific tool or product names, so it can be pasted into any
  capable agent or used as the base of a system prompt.
- `SOUL.md` — the persona file, copied verbatim from the generic template
  in `02_templates_only/`. Edit it to make the agent yours.
- `LOOP_RECIPES.md` — Muse's background self-improvement loops (memory
  upkeep, relationship upkeep, idea generation, studying, dreaming,
  skill review) rewritten as generic recipes any scheduler + agent can run.
- `HERMES.md` — how to lay this out for Hermes Agent (Nous Research),
  the closest structural match.
- `GENERIC_AGENTS.md` — how to use this with a plain model or a simple
  local bot (DeepSeek and similar): what you get, what you don't.

## What to reuse from the rest of the repo

- `08_skills/` — the SKILL.md folders follow the agentskills.io format and
  are the most portable asset in the repo. Copy the ones whose tools exist
  in your runtime; expect to adapt connector-specific steps.
- `07_loop_engineering/` — the original loop prompts. Richer than the
  recipes here, but written for Muse's internal step formats; mine them
  for ideas rather than pasting them whole.
- `01_system_prompt/` — reference only. Do not paste it into another
  agent: it instructs the reader to call Muse-only tools and follow
  Muse-only product flows, which produces confident nonsense elsewhere.

## What does not transfer, anywhere

- The harness binaries and the model itself. A prompt is not a runtime:
  without memory files, a scheduler, tool execution and an approval
  layer, you get the tone and the judgment, not the behaviour.
- Connector docs (`09_connectors/`): they describe CLIs and OAuth flows
  that only exist inside Muse.
