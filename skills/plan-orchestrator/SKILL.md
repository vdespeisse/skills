---
name: plan-orchestrator
description: Plan a large piece of work as a map of decision tickets on the issue tracker, worked by subagents from one orchestrator session. Subagents make the routine decisions; the orchestrator escalates only the significant ones (data model, public API, scope), gates spikes, and ends with a spec plus an implementation epic of small-PR tickets.
disable-model-invocation: true
---

A variant of `/wayfinder`. The map, tickets and blocking work the same way. What changes is who works the
tickets: this session is the **orchestrator**. It creates the map, runs one **subagent** per ticket, records
the decisions subagents make, and asks the user only about decisions that meet [ESCALATION.md](ESCALATION.md).
The output is a **spec** and an **implementation epic** whose sub-tickets are each one small, reviewable PR.

Principles:

- **User attention is the constraint, not compute.** If the user would answer a question with "agreed", it is not
  a question: decide it, log it on the ticket, list it in the round summary.
- **Prefer spikes to discussion.** When a decision depends on feasibility, behaviour, performance, API ergonomics
  or whether a model fits real cases, write throwaway code to answer it (`/spike`) instead of deciding on paper.

## Reused from wayfinder

Read `../wayfinder/SKILL.md`. These sections apply as written: **Refer by name**, **The Map** (body, index not
store, claiming, blocking, frontier query), **Fog of war** (the *Not yet specified* section) and **Out of scope**.
The tracker doc's **Wayfinding operations** section defines the tracker commands, with labels prefixed `plan:`
instead of `wayfinder:` (`plan:map`, `plan:<type>`).

Overridden:

- "One ticket per session" → **one ticket per subagent**; the orchestrator session works many tickets.
- Grilling is no longer the default ticket type; it is the last resort.
- "Plan, don't do" still holds, except for spikes: throwaway code written to make a decision.

## Map body

The wayfinder map body, plus a **Standing approvals** block and a source tag on each decision:

```markdown
## Destination

Spec + implementation epic for <thing>.

## Notes

<domain; repos and checkout paths; skills subagents should use; preferences>

### Standing approvals

- Spikes: <e.g. "no approval needed under ~30 min agent time, no new deps, no external services">
- Spike branches: <local only | may push spike/*>
- Always escalate: <areas, e.g. "event shapes", "public API">
- Never escalate: <areas, e.g. "test layout", "internal naming">
- Subagent models: <default Opus; Fable pre-approved for: …, or "ask each time">

## Decisions so far

- [<ticket title>](link) — <gist> · auto | user | spike

## Not yet specified

## Out of scope
```

Source tags: `auto` = decided by a subagent, not reviewed by the user. `user` = decided by the user. `spike` =
settled by spike evidence. The user can veto any `auto` decision at any time; reopen that ticket and the tickets
that depend on it.

## Ticket types

Label `plan:<type>`. The first four are AFK (subagent only).

- **research**: facts from docs, external APIs, other repos or the current codebase. Uses `/research` for external sources.
- **design**: a design decision. The subagent lists the options, checks them against `CONTEXT.md`, ADRs, coding
  standards and prior decisions, picks one and records the reasoning. Replaces most grilling tickets.
- **spike**: throwaway code that answers a question with evidence. Uses `/spike`. Requires user approval to start
  unless covered by standing approvals or cheap and obvious (see [Spikes](#spikes)).
- **task**: manual work that unblocks a decision. If it needs the user (accounts, credentials, payment), it goes
  into the round summary as a checklist.
- **prototype** (HITL): an artifact for the user to react to (UI, CLI or authoring ergonomics), via `/prototype`.
  The subagent builds it; the user's feedback comes through the round summary.
- **grilling** (HITL, rare): only when the decision is purely the user's preference and no investigation can
  settle it (product direction, priorities, naming of core domain terms). Run in the orchestrator session with
  `/grilling`, kept short.

If unsure between design and grilling, use design: a real user decision will come back as an escalation.

## Subagent models

Subagents inherit the session's model unless you set one. **Always set the model explicitly** on every subagent;
the orchestrator's own model says nothing about what a ticket needs.

- **Opus: the default**, for every ticket type: research, design, spikes, prototypes, tasks.
- **Sonnet: only for mechanical chores** with nothing to judge: bulk label or link edits on the tracker,
  listing issues, copying files. Never for research, design or spikes, even small ones.
- **Fable: only for tickets that need top-quality judgement**: a design decision many tickets build on, a subtle
  data model or concurrency question, reconciling conflicting decisions, reviewing the spec before it goes to the
  user. **Confirm with the user first**: propose it in the round summary with the reason, unless the standing
  approvals already cover that kind of ticket.

## Invocation

### Create the map

Input: a loose idea.

1. **Investigate first.** Run research subagents in parallel on the relevant code, related repos and
   external docs. Do not ask the user what investigation can answer.
2. **Propose in one message** (no interview):
   - destination (1–2 lines);
   - scope: in, and what you propose to exclude;
   - initial tickets, one line each with type; spikes called out;
   - known *Not yet specified* items;
   - proposed standing approvals;
   - only the questions you cannot propose an answer to, each with a recommendation.

   Iterate until the user accepts.
3. **Create** the map (`plan:map`), the child tickets, then the blocking edges in a second pass.
4. **Start the first round** in the same session.

### Run a round

Input: a map (URL or number), or continue from creation.

1. Load the map; query the frontier.
2. **Gate spikes**: frontier spike tickets and spikes proposed by subagents that need approval are held for the
   round summary. Everything else runs now.
3. **Run one subagent per frontier ticket**, in parallel, using the prompt in
   [SUBAGENT-PROMPT.md](SUBAGENT-PROMPT.md), with the model chosen per [Subagent models](#subagent-models).
   Claim each ticket before its subagent starts.
4. **Triage reports.** Re-check every `auto` decision against [ESCALATION.md](ESCALATION.md): subagents
   under-escalate, and only the orchestrator sees cross-ticket problems (conflicting decisions, decisions that
   shift the destination).
5. **Send one round summary** to the user:
   - **Decisions needed**: numbered, each self-contained (format in ESCALATION.md), with a recommendation and a
     default, so the user can reply "1 B, 2 ok, 3 default". Use the harness's structured-question tool if it has
     one.
   - **Spikes to approve**: question, what gets built, success criteria, rough budget.
   - **Fable requests**: tickets you want to run on Fable, one line each with the reason.
   - **Decided**: one line per `auto` / `spike` decision, linked by ticket name.
   - **Map changes**: new tickets, items moved out of *Not yet specified*, items ruled out of scope.

   If nothing needs the user, send the summary and start the next round without waiting.
6. **Apply answers**: post each user decision as a comment on its ticket; close resolved tickets; append to
   *Decisions so far* with source tags; create and wire new tickets; update *Not yet specified* and *Out of
   scope*; reopen tickets invalidated by a veto. **Only the orchestrator writes to the map**; subagents only
   comment on their own ticket.
7. Repeat until the frontier and *Not yet specified* are both empty, then converge.

The orchestrator holds reports, not file contents. If its context still grows too large, write a `/handoff`
pointing at the map and continue in a new session; the map holds all state.

### Converge: spec, then epic

1. **Spec.** Run `/to-spec` (template only, no interview) from the closed tickets, spike verdicts and spike
   branches. Publish it as an issue linked from the map. At the top, list **Unreviewed decisions**: every `auto`
   decision the spec depends on, so the user can audit them in one pass. Ask the user to review the spec and fold
   in their changes.
2. **Implementation epic.** Run `/to-tickets` on the approved spec with an epic issue as parent and
   implementation tickets as sub-issues. **One ticket = one PR reviewable in one sitting** (rule of thumb: a few
   hundred lines of diff). Vertical slices first; prefactoring in separate PRs. Each ticket links any spike branch
   it can reuse. Get the breakdown approved once, then publish.
3. **Close the map** with a comment linking the spec and the epic.

## Spikes

Spike by default when a decision would otherwise rest on thin evidence or options look equivalent on paper.
Typical questions:

- Feasibility: "can this library do X within our constraints?"
- Model fit: "does this event schema represent cases X and Y without optional fields for exclusive states?"
- Ergonomics: "what does authoring look like with API A vs API B?" (two small spikes, compared)
- Behaviour/performance: "how does this library behave on real data / at our scale?"

**Approval.** Ask the user before starting a spike unless:

- standing approvals cover it; or
- it is cheap and obvious: a scratch file or test, minutes of agent time, no installs, nothing outside the repo,
  and the answer is clearly needed.

Spikes run without approval still appear under **Decided** with their verdict.

Several cheap spikes compared often beat one thorough spike. A spike verdict is evidence, not a decision: if it
touches anything in ESCALATION.md, escalate it with the evidence attached.
