# muse-harness (generic snapshot)

Auto-extracted snapshot of the user-independent parts of the Muse harness
running for the owner of this repository. Updated by a scheduled job when
the upstream system files change; see the extraction script kept outside
this repository (`muse-harness-sync/extract.sh` in the owner's workspace).

Contents:
- `01_system_prompt/` main-chat system prompt as saved by the runtime
- `02_templates_only/` unfilled/ generic runtime templates (SOUL, IDENTITY, TOOLS, HEARTBEAT)
- `03_docs/` official product/mechanism documentation
- `04_config_generic_only/` generic config only (LLM reasoning effort)
- `06_hooks/` hook runtime (no hook definitions exist)
- `07_loop_engineering/` background loop prompts (self-improvement, alignment, proactivity, goals)
- `08_skills/` system skills
- `09_connectors/` connector docs
- `portable/` hand-distilled portable subset (core prompt, loop recipes, Hermes/generic migration guides)

Deliberately excluded (user-dependent): long-term memory, user profile,
alignment synthesis, proactive preferences, agent operating notes, all cron
definitions (they embed chat/device IDs and personal tasks), connector
connection state, onboarding state, custom/learned skills, and
self-improvement run state.

Binary (non-UTF-8) files cannot be pushed through the GitHub snapshot
connector and are listed in `EXCLUDED_BINARY_FILES.txt` instead.
