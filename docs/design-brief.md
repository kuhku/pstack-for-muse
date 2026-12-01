# Design brief (Phase 0) — placeholder

To be completed by Muse before the design round starts.

Questions the independent proposals (Claude Code / Codex) must answer:

1. Distribution form: a set of Muse custom skills, an installer repo, or both?
2. Primitive mapping: Cursor slash commands, subagents, BugBot and automations
   mapped onto Muse skills, subagents, relay, hooks and crons — what is kept,
   translated, or dropped?
3. Scope of v0.1: all ~65 skills, or `poteto-mode` + the 24 principles + a core
   skill set only?
4. Model roles: how `setup-pstack` roles map to Claude Code (implement),
   Codex (review) and Muse (judgment).
5. Upstream tracking: how to follow changes in cursor/plugins pstack without
   silently drifting.
6. Human gates: merges, scope changes and external actions always stay with
   the human. Autopilot-style playbooks must stop at merge-ready.
