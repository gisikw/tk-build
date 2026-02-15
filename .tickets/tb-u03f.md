---
id: tb-u03f
status: open
deps: []
links: []
created: 2026-02-15T03:11:26Z
type: task
priority: 1
assignee: Kevin Gisi
---
# Project registry and lazy cross-project dep resolution in tk ready

tk needs a project registry (for ask routing and dep resolution). Cross-project deps use qualified IDs (prefix identifies repo). tk ready checks cross-project deps ONLY when local ready queue is empty, and short-circuits on first unblocked ticket found. No caching, no sync, no drift. Just lazy filesystem reads against other repos on the same machine.


## Notes

**2026-02-15T03:11:54Z**

Key design constraint: lazy evaluation. tk ready algorithm is: (1) find locally unblocked tickets, return first match, done. (2) ONLY if local queue empty, walk project registry checking cross-project deps. Short-circuit on first unblocked. No caching, no background sync, no event bus. Just stat files on the local filesystem. Cross-project deps identified by qualified ID prefix (repo prefix differs from current repo). Registry needed for routing asks AND for knowing where to check deps.
