# Using this with a plain model or a simple local bot

DeepSeek, a local LLM, or a thin chat bot is a *model*, not a harness.
Setting these files into one gives you exactly three things:

1. **Tone and values** — `CORE_PROMPT.md` as the system prompt makes
   the model answer like this agent: direct, concrete, allergic to
   filler, careful with certainty.
2. **Judgment heuristics** — the due-diligence and discretion sections
   measurably change how a capable model handles ambiguous requests,
   even with no tools at all.
3. **Reusable know-how** — individual files from `08_skills/` can be
   pasted into context on demand as procedures ("follow this skill for
   this task"), which works surprisingly well for one-shot tasks.

What you do *not* get, because no prompt can provide it:

- **Memory.** Without a runtime that loads and maintains memory files,
  the agent forgets everything between sessions. Workaround: keep a
  small MEMORY.md yourself and paste or inject it each session.
- **Scheduling.** No crons means no loops: no nightly synthesis, no
  patrols, no "I'll check tomorrow". The agent only exists while you
  are talking to it.
- **Tools and approvals.** No browser, no connectors, no file system,
  no approval layer — the agent can draft the email but cannot send
  it, and cannot check anything live.
- **Self-improvement.** Skill review and memory upkeep are processes,
  not prompt text. Reading about them does not make them happen.

## Practical recipe for a local bot

- System prompt: `CORE_PROMPT.md`, trimmed to your model's context
  budget (the values + writing style + due diligence sections are the
  load-bearing parts; drop proactivity if there is no scheduler).
- Inject a hand-maintained `USER.md` + `MEMORY.md` (a page or two) at
  session start.
- Keep 3–5 favourite skills as retrievable documents and paste the
  relevant one per task.
- Accept the result for what it is: a well-mannered, well-briefed
  chat model. The moment you want it to *run your life in the
  background*, you are back to needing a harness — Hermes if you want
  to own it, Muse if you don't.
