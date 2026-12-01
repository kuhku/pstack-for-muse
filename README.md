# pstack-for-muse

Unofficial port of [pstack](https://github.com/cursor/plugins/tree/main/pstack) by
Lauren Tan ([poteto](https://x.com/poteto)) for [Muse](https://muse.ai) —
the personal agent that acts as a tech lead over Claude Code and Codex.

> **Status: v0.1 implemented (2026-12-01), trial next.** The design was
> settled by a three-way round — independent proposals from Claude Code and
> Codex, an audit of the actual upstream files, reconciled by Muse — and is
> recorded in `docs/design.md`. Release steps live in `docs/release.md`.

## Why a Muse version?

Other ports copy pstack's skills into a coding editor or a single coding agent.
Muse is neither: it is the orchestrator that breaks work down, briefs
Claude Code (primary implementer) and Codex (cross-review / second opinion),
monitors them, and brings only real decisions to the human.

So this port maps pstack's primitives onto Muse's, instead of copying files:

| pstack (Cursor) | pstack-for-muse |
| --- | --- |
| `/poteto-mode` in the editor | a `pstack_mode` skill Muse runs as tech lead |
| subagents in one session | Muse subagents + Claude Code / Codex sessions via relay |
| `arena` / `swarm` | parallel independent runs, best parts reconciled by Muse |
| `interrogate` | cross-model review (the author never reviews their own work) |
| `babysit` / `autopilot` | tracked follow-up of PRs — landing stays a human decision |
| `setup-pstack` model roles | implement = Claude Code, review = Codex, judgment = Muse |

## Roadmap

1. **Phase 0 — design. (done, 2026-12-01)** Independent proposals from Claude
   Code and Codex on a shared brief, plus an audit round over the upstream
   files, reconciled by Muse into `docs/design.md`.
2. **Phase 1 — implementation. (done, 2026-12-01)** Claude Code implements,
   Muse integrates and tests it as custom skills, Codex cross-reviews
   (upstream fidelity, license compliance, safety of any hooks/scripts).
3. **Phase 2 — trial.** One real, small, issue-driven task end to end.
4. **Phase 3 — release.** Public release decision by the maintainer.

## License and attribution

MIT. pstack is © Lauren Tan and contributors; this is an unofficial port and
is not affiliated with Cursor or with the original author. See `LICENSE` and
`NOTICE.md`.
