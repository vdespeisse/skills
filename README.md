# skills

Personal [Claude Code skills](https://docs.claude.com/en/docs/claude-code/skills), reusable across repos. Each
skill is a folder with a `SKILL.md` in the Agent Skills format; `agents/openai.yaml` carries the metadata other
harnesses read.

| Skill | What it does |
| --- | --- |
| [`ui-design`](skills/ui-design/SKILL.md) | Interactive design demos in a Vue / Nuxt UI app: several presets of one screen, switched from a dev-only floating panel, with the choice copied back as JSON. |
| [`setup-matt-pocock-skills`](skills/setup-matt-pocock-skills/SKILL.md) | One-time per-repo setup: which issue tracker to use (GitHub, GitLab, local markdown), triage labels, where `CONTEXT.md` and ADRs live. Writes `docs/agents/*.md`. |
| [`wayfinder`](skills/wayfinder/SKILL.md) | Plan work too big for one session as a map issue with child decision tickets, resolved one per session, mostly by grilling the user. |
| [`plan-orchestrator`](skills/plan-orchestrator/SKILL.md) | Same map, but one orchestrator session runs a subagent per ticket, escalates only significant decisions, gates spikes, and ends with a spec plus an implementation epic of small-PR tickets. |
| [`spike`](skills/spike/SKILL.md) | Throwaway code on a `spike/*` branch that answers one technical question and reports a verdict with evidence. |
| [`prototype`](skills/prototype/SKILL.md) | Throwaway code for the user to react to: a terminal app for logic/state, or switchable UI variants. |
| [`research`](skills/research/SKILL.md) | Background agent that answers a question from primary sources and writes a cited Markdown file. |
| [`grilling`](skills/grilling/SKILL.md) | Interview the user one question at a time, each with a recommended answer, until a plan is fully understood. |
| [`domain-modeling`](skills/domain-modeling/SKILL.md) | Maintain the repo's ubiquitous language (`CONTEXT.md`) and ADRs. |
| [`to-spec`](skills/to-spec/SKILL.md) | Turn the conversation into a spec issue (problem, solution, user stories, implementation and testing decisions). No interview. |
| [`to-tickets`](skills/to-tickets/SKILL.md) | Break a spec into vertical-slice tickets with blocking edges and publish them to the tracker. |
| [`handoff`](skills/handoff/SKILL.md) | Compact the conversation into a document a fresh session can continue from. |
| [`implement`](skills/implement/SKILL.md) | Implement a spec or ticket: test-first at the agreed seams, typecheck and tests as it goes, `/code-review` at the end, commit to a branch. |
| [`tdd`](skills/tdd/SKILL.md) | Red-green-refactor, one behaviour at a time, testing through public interfaces. |
| [`code-review`](skills/code-review/SKILL.md) | Review the diff since a ref on two separate axes, run as parallel subagents: **Standards** (repo coding standards plus a baseline of Fowler code smells) and **Spec** (does it do what the issue asked, no more, no less). |

`setup-matt-pocock-skills`, `wayfinder`, `grilling`, `domain-modeling`, `research`, `prototype`, `to-spec`,
`to-tickets`, `handoff`, `implement`, `tdd` and `code-review` are adapted from [mattpocock/skills](https://github.com/mattpocock/skills).

## The planning workflow

For a feature too large for one agent session. The goal is a clear spec and then a series of small PRs, so the
code can be reviewed piece by piece without losing track of it.

### 0. Set up the repo once

Run `/setup-matt-pocock-skills` in the target repo. It records the issue tracker in `docs/agents/issue-tracker.md`;
that file's **Wayfinding operations** section tells `wayfinder` and `plan-orchestrator` how to create the map,
link child tickets, add blocking edges and query the frontier (GitHub sub-issues and native issue dependencies,
or files under `.scratch/` for the local tracker).

### 1. Map: decision tickets

Both planning skills chart the same structure on the tracker:

- **Map**: one issue holding the *Destination*, *Notes*, *Decisions so far* (an index linking closed tickets),
  *Not yet specified* (known but still vague questions) and *Out of scope*.
- **Tickets**: child issues, each one question sized for one agent session, typed by label, linked by blocking
  edges. The **frontier** is the set of open, unblocked, unclaimed tickets.

Resolving a ticket records its answer on the ticket, adds a line to *Decisions so far*, and turns newly clear
items from *Not yet specified* into new tickets.

**`/wayfinder`** works one ticket per session, with you. Most tickets are grilling sessions. This suits small
maps; on a large one it means many sessions of answering "agreed" to recommendations.

**`/plan-orchestrator`** keeps the map but changes who does the work:

1. **Create the map.** Research subagents explore first. The orchestrator then sends one proposal: destination,
   scope, initial tickets, *Not yet specified*, standing approvals, and only the questions it cannot answer
   itself. You correct it; it creates the issues.
2. **Rounds.** Each frontier ticket goes to a subagent (in parallel) with the prompt in
   [`SUBAGENT-PROMPT.md`](skills/plan-orchestrator/SUBAGENT-PROMPT.md). Ticket types: `research`, `design`
   (the subagent picks an option and records why), `spike`, `task` (all without you), plus `prototype` and
   `grilling` (with you; grilling is a last resort). Each subagent posts its full reasoning on its ticket and
   returns a short report. Subagents never inherit the session's model: Opus by default, Sonnet only for
   mechanical chores, Fable only for judgement-heavy tickets and only after you approve.
3. **Round summary.** One message per round: *Decisions needed* (numbered, with recommendation and default, so
   you can reply "1 B, 2 ok"), *Spikes to approve*, *Decided* (one line each), *Map changes*. If nothing needs
   you, it continues on its own.
4. **What reaches you** is defined in [`ESCALATION.md`](skills/plan-orchestrator/ESCALATION.md): data model and
   wire contracts, public API, domain terms, contradictions with ADRs or your decisions, scope changes, new
   dependencies, irreversible changes, security and cost, low-confidence high-impact calls, spikes that overturn
   an assumption. Everything else is decided and logged.
5. **Audit trail.** Each entry in *Decisions so far* is tagged `auto` (subagent, unreviewed), `user` or `spike`.
   Veto an `auto` decision at any time and the orchestrator reopens it and its dependants. The map's *Standing
   approvals* block lists spike budget, whether spike branches may be pushed, and areas to always or never
   escalate.

### 2. Spikes

Spikes are cheap with coding agents and settle questions that would otherwise be argued on paper: feasibility,
behaviour, performance, API ergonomics, data model fit. `/spike` writes down the question, success criteria and
budget first, builds in its own git worktree on a `spike/<slug>` branch, records the verdict and evidence in
`SPIKE.md`, and never merges. `plan-orchestrator` asks you before starting a spike unless your standing approvals
cover it or it is cheap and obvious. Use `/spike` directly whenever you want one outside a map.

### 3. Spec, then implementation epic

When the frontier and *Not yet specified* are empty, `plan-orchestrator`:

1. runs `/to-spec` from the closed tickets and spike verdicts, listing at the top every unreviewed `auto`
   decision the spec relies on. You review the spec;
2. runs `/to-tickets` into an **epic** issue whose sub-issues are each **one PR reviewable in one sitting**
   (vertical slices, prefactoring separate, links to reusable spike branches);
3. closes the map, linking the spec and the epic.

### 4. Implement, one ticket per PR

For each epic ticket on the frontier, start a fresh session and run `/implement <ticket>`. It works test-first
with `/tdd` at the seams the spec agreed on, runs typecheck and single test files as it goes and the full suite at
the end, then runs `/code-review` against the base branch and commits to a feature branch. You review the PR
with that report beside it:

- **Standards**: breaches of the repo's documented standards (hard violations) and possible code smells
  (judgement calls); a documented repo standard overrides the smell baseline.
- **Spec**: requirements from the ticket that are missing, partial or wrong, and behaviour nobody asked for.

The two axes are kept separate so code that follows every convention but does the wrong thing, or the reverse,
cannot hide. `/code-review` also works on its own: "review since main".

## Install

For every project (user-level), symlink so `git pull` keeps them current:

```sh
git clone git@github.com:vdespeisse/skills.git ~/dev/skills
mkdir -p ~/.claude/skills
for s in ~/dev/skills/skills/*/; do ln -s "$s" ~/.claude/skills/"$(basename "$s")"; done
```

For one repo only, copy the folders into that repo's `.claude/skills/`. The workflow needs all of them except
`ui-design`; skills reference each other by name and `plan-orchestrator` reads `../wayfinder/SKILL.md`,
so keep them side by side.
