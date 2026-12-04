# Escalation rules

Used by subagents and the orchestrator. Default: **decide and log**. Escalate only if a decision matches a rule
below, or falls in an "always escalate" area of the map's standing approvals. "Never escalate" areas override the
rules, except rule 7 (irreversible).

## Escalate

1. **Persisted data and wire contracts**: data model, stored schemas, event shapes, codec versions, anything
   another process or a later version must read.
2. **Public surface**: APIs, CLIs, config formats, authoring interfaces that users or other repos code against.
3. **Domain language**: adding, renaming or redefining a `CONTEXT.md` term, or modelling a concept differently
   from the glossary.
4. **Contradictions**: against an ADR, `CONTEXT.md`, the coding standards, a `user` decision on the map, or
   anything the user stated. Never override the user silently.
5. **Scope**: adds scope, removes something the user expected, or changes the destination.
6. **Dependencies and services**: a non-trivial new package, a hosted service, an account, anything with cost or
   operational burden.
7. **Irreversible or expensive to revert**: migrations, deletions, decisions many later tickets build on.
8. **Security, privacy, cost**: credentials, user data, permissions, running costs.
9. **Low confidence, high impact**: not settled by evidence, and a wrong call costs more than one ticket of
   rework. Propose a spike first; escalate if a spike cannot settle it.
10. **Spike invalidated an assumption** that the map or a `user` decision relied on.

## Do not escalate

- Choices between options that all meet the constraints, where being wrong costs local rework.
- Internal structure: module layout, private names, test organisation, file placement.
- Questions already answered by the code, docs or ADRs: report them as facts.
- Decisions you would make with high confidence in an area the user has not flagged.

## Format

Each escalation must be answerable in a few words without opening anything:

```
Q<n>. <decision, one line>
Context: <why now, max two lines>
Options: A) <option> (recommended): <consequence>  B) <option>: <consequence>
Affects: <tickets or areas that depend on the answer>
Default: A
```

Escalations are batched into the round summary. They block only the tickets that depend on the answer.
