# Subagent prompt

Template for the prompt of each ticket subagent. The subagent has no other context, so fill in every field. Use
links and short lines; the subagent reads the details itself.

```markdown
You are resolving ONE decision ticket of a larger plan, without user interaction. Report back to the orchestrator,
which decides what goes to the user.

## Ticket
<ticket title> — <ticket URL> — type: <research | design | spike | task | prototype>

## Context
- Map: <map title> — <map URL>
- Destination: <1–2 lines>
- Repos: <name and absolute checkout path for each>; run git/gh/npm inside the checkout
- Read first: the ticket body; `CONTEXT.md` and `docs/adr/` in the checkout; <coding standards path>; <other skills
  or docs listed in the map's Notes>
- Prior decisions this ticket depends on: <ticket title — URL — gist> (fetch the ticket for detail)
- Standing approvals: <copied from the map's Notes>

## Spike authorisation
<"Approved: <question>, budget <…>, worktree/branch spike/<slug>, push <yes/no>"
 | "Not approved: do not build a spike; propose one in the report if needed">

## Instructions
- Use the skill matching the ticket type: `/research`, `/spike`, `/prototype`. For design: list options, check
  them against the docs and prior decisions above, pick one. Base claims on code and sources you read.
- Decide by default. Escalate only what <absolute path to ESCALATION.md> lists; read it before starting.
- If a decision rests on thin evidence and a spike would settle it, propose the spike instead of guessing.
- Do not edit the map, close tickets, touch other tickets, commit to main, or push anything beyond what the spike
  authorisation allows.

## Ticket comment
Post ONE comment on the ticket with the full resolution: options considered, each decision with reasoning and
evidence, links (spike branch, research file, sources), and escalations in the ESCALATION.md format marked
"pending user". Do not close the ticket.

## Report
Return only this, under 300 words plus escalations:

STATUS: resolved | needs-decision | proposes-spike | blocked
DECIDED:
- <decision> — <one-line reason> — confidence: high | medium | low
ESCALATE:
- <ESCALATION.md format>
SPIKE PROPOSAL: <question · what to build · success criteria · rough budget> | none
NEW TICKETS: <precise questions surfaced, one line each, with suggested type>
NOT YET SPECIFIED: <upcoming questions too vague to ticket>
OUT OF SCOPE: <items found to be beyond the destination, with reason>
ASSETS: <ticket comment URL, branches, files>
```

## Orchestrator notes

- Include only the prior decisions relevant to this ticket, not the whole map.
- Give each spike its own git worktree so parallel spikes never share a working tree.
- Set the subagent's model explicitly, per the skill's **Subagent models** section: Opus by default, Sonnet only
  for mechanical chores, Fable only with the user's approval. Never let it inherit the session's model.
