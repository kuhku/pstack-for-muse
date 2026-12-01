# pstack-for-muse

**pstack's engineering discipline, run by [Muse](https://muse.ai) as tech lead over Claude Code and Codex.**

![License: MIT](https://img.shields.io/badge/license-MIT-blue)
![Version: v0.1.0](https://img.shields.io/badge/version-v0.1.0-informational)
![Status: trialed](https://img.shields.io/badge/status-trialed%2C%20private-lightgrey)
![Upstream: pstack 0.15.50](https://img.shields.io/badge/upstream-pstack%200.15.50-555)

An unofficial port of [pstack](https://github.com/cursor/plugins/tree/main/pstack)
by Lauren Tan ([poteto](https://x.com/poteto)). Instead of copying pstack into
yet another editor, it maps pstack's primitives onto an orchestrator:
Muse plans and judges, Claude Code implements, Codex reviews blind,
and the human keeps the decisions that matter.

---

## Status

**v0.1.0 — released 2026-12-01** (tag `v0.1.0`). The skill is implemented and
installed as a Muse custom skill named `pstack_mode`.

The Phase 2 trial ran end to end on a real issue — a polish-prompt bug in a
dictation app:

- regression suite **24/30 → 28/30**
- blind Codex review **passed**
- the PR was **merged**

The repository is private for now; a public release is the next decision.

## Why a Muse version?

Other ports copy pstack's skills into a coding editor or a single coding agent.
Muse is neither. It is the orchestrator that breaks work down, briefs
Claude Code (primary implementer) and Codex (cross-review / second opinion),
monitors them, and brings only real decisions to the human.

So this port **maps** pstack's primitives onto Muse's rather than copying files:

| pstack (Cursor) | pstack-for-muse |
| --- | --- |
| `/poteto-mode` in the editor | `pstack_mode`, a skill Muse runs as tech lead — opt-in per issue |
| resident custom mode | a per-run record (`run.md`) that scopes and resumes the work |
| subagents in one session | Muse subagents + Claude Code / Codex sessions via relay |
| `arena` / `swarm` | parallel independent runs, best parts reconciled by Muse |
| `interrogate` | cross-model review — the author never reviews their own work |
| `babysit` / `autopilot` | tracked follow-up of PRs — landing stays a human decision |
| `setup-pstack` model roles | implement = Claude Code, review = Codex, judgment = Muse |

## How it works

```
  you / issue / brief says "pstack_mode"
                 │
                 ▼
        Muse (tech lead) ── picks a playbook, opens run.md
                 │
                 ▼
        Claude Code implements ── evidence for every step
                 │
                 ▼
        Codex reviews blind ── author's conclusions withheld
                 │
                 ▼
        human gate ── merge · scope changes · external sends · production writes
```

- **Strictly opt-in.** Nothing starts on its own. Without an explicit
  `pstack_mode` from you, an issue, or a relay brief, work goes through plain relay.
- **No self-review.** If the reviewer is unavailable, the run waits.
- **Human gates stay human.** Merges, scope changes, external sends, and
  production writes always need your explicit approval. pstack's
  "don't stop, don't ask" autonomy rules never loosen these.

## Playbooks (v0.1)

| Playbook | Use it for |
| --- | --- |
| `investigation` | read-only questions about code, history, or options — answered with citations |
| `bug-fix` | failing repro → root cause → minimal fix → verified under the same conditions |
| `opening-a-pr` | end of a bug fix: open the PR, then stop and wait for Codex review |
| `session-pickup` *(thin)* | resume an interrupted run from `run.md` and the relay log |
| `pause-safely` *(thin)* | stop at a safe boundary with a cold-start checkpoint |

Feature development is **not covered yet** — it is planned for v0.2.

## Quick start

There is no installer. Copy the skill folder from the tagged release into
Muse's custom skills directory:

```sh
git checkout v0.1.0
cp -R skills/pstack_mode ~/workspace/custom-skills/pstack_mode
```

Then opt in on a specific issue — for example, *"fix #123 with pstack_mode"*,
or put `pstack_mode` in the issue or the relay brief.

The folder ships a manifest (`.pstack-install.json`) with SHA-256 hashes of
every file, so you can verify a copy against the release. See
[`docs/release.md`](docs/release.md).

## What's inside

The canonical form is **pinned upstream originals + a thin Muse layer** — no
hand translation of pstack itself:

- `skills/pstack_mode/upstream/` — byte-for-byte originals from pstack 0.15.50
  (cursor/plugins @ `43fc4fd5`)
- `skills/pstack_mode/muse-adapter.md` — hand-written mapping of upstream terms to Muse
- `skills/pstack_mode/playbooks/` — overlays adding completion conditions and evidence
- [`docs/design.md`](docs/design.md) — the design and its decisions (D1–D4)

## Roadmap

- [x] **Phase 0 — design** (2026-12-01). Independent proposals from Claude Code
  and Codex plus an audit of the upstream files, reconciled by Muse.
- [x] **Phase 1 — implementation** (2026-12-01). Built by Claude Code,
  integrated by Muse, cross-reviewed by Codex. Released as v0.1.0.
- [x] **Phase 2 — trial** (2026-12-01). One real bug-fix issue end to end;
  PR merged.
- [ ] **Phase 3 — release.** Public release decision by the maintainer.
- [ ] **v0.2** — feature playbook with an `arena` alternative.

## License and attribution

MIT. pstack is © Lauren Tan and contributors. This is an unofficial port and
is not affiliated with Cursor or with the original author. See
[`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
