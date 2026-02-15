---
id: tb-v8yv
status: open
deps: [tb-7fty, tb-34e0]
links: []
created: 2026-02-15T01:03:51Z
type: task
priority: 2
assignee: Kevin Gisi
---
# DECOMPOSE outcome: triage creates child tickets and wires deps


## Notes

**2026-02-15T03:11:49Z**

Design settled: DECOMPOSE creates child tickets with hierarchical IDs (depth in the ID via dots). Parent blocked on children via deps. Max decomposition depth enforced by counting dots in ticket ID — at depth limit, outcome is FAIL/HITL instead. When all children close, parent floats back to tk ready for a verification pass. Build run limited to 1 external ask (cross-project) but unbounded local subtasks within depth ceiling.
