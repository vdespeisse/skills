---
name: spike
description: Write throwaway code to answer a technical question with evidence (feasibility, behaviour, performance, API ergonomics, data model fit) and report a verdict. Use when the user asks for a spike, or when a design decision would otherwise rest on guesswork.
---

# Spike

A spike is **throwaway code whose output is a verdict**, not a deliverable. It differs from `/prototype`: a
prototype is an artifact for the user to interact with and react to; a spike runs without the user and returns
evidence. Use `/prototype` when the question is "how does it look/feel to the user", and a spike when it is
"does it work / how does it behave / which option holds up".

Spikes are cheap with a coding agent. Prefer one over a design discussion whenever the answer can be observed by
running code.

## Process

1. **Define it before writing code.** Write the spike's `SPIKE.md` header:
   - **Question**: one sentence.
   - **Success criteria**: what observation means yes, what means no.
   - **Budget**: time / scope limit. When hit, stop and report a partial verdict.
   - **Out of scope**: what this spike will deliberately fake or ignore.
2. **Isolate.** Work in a git worktree of the target repo on a `spike/<slug>` branch. Never on main, never in a
   shared working tree. Push only if the user (or the plan's standing approvals) allowed it.
3. **Hit the risky part first.** Build the thinnest path that exercises the uncertain thing. Use real components
   where they are the subject of the question; stub everything else. No polish, no error handling beyond what
   keeps it running, no tests unless a test is the cheapest harness.
4. **Observe.** Run it. Capture concrete output: logs, timings, types that compile or don't, the code shape the
   API forces. For comparisons, build each option to the same depth and run the same cases.
5. **Verdict.** Complete `SPIKE.md`:
   - **Verdict**: yes / no / partial, in one line.
   - **Evidence**: what was run and what was observed (outputs, numbers, error messages).
   - **Surprises**: anything unexpected, especially assumptions that turned out wrong.
   - **Implications**: what this means for the spec or the decision.
   - **Snippet**: if code encodes the decision better than prose (a type, schema, state machine, call shape),
     include the trimmed decision-relevant part.
6. **Capture.** Commit the spike and `SPIKE.md` to the spike branch. Never merge it. Post the verdict on the
   ticket (or in the conversation) with the branch name. The validated decision goes into the spec or the real
   code later; the spike code does not.

## Rules

- One question per spike. If a second question appears, note it and propose another spike.
- Respect the budget; an honest partial verdict beats an overrun.
- Report what was observed, not what was expected. If the success criteria were not met, say so.
- Follow the repo's tooling and language; do not add a runtime or package manager for the spike.
