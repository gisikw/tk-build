---
id: tb-7fty
status: open
deps: []
links: []
created: 2026-02-15T01:03:24Z
type: task
priority: 2
assignee: Kevin Gisi
---
# Simplify outcomes to SUCCEED/FAIL/BLOCKED with reason strings


## Notes

**2026-02-15T03:11:44Z**

Design settled: three outcomes with reason strings. SUCCEED (close), FAIL (mark blocked/HITL, needs human), BLOCKED (wire dep, stays off ready). Every outcome removes the ticket from tk ready — no outcome leaves a ticket open for the loop to hammer. DECOMPOSE is a fourth outcome (separate ticket tb-v8yv): creates depth-bounded subtasks, parent blocked on children, floats back to ready when children close for a verification pass.
