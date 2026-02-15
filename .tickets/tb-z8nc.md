---
id: tb-z8nc
status: open
deps: [tb-8rv7, tb-u03f]
links: []
created: 2026-02-15T02:24:45Z
type: task
priority: 2
assignee: Kevin Gisi
---
# Inbox routing: tk add with #tag capture and cross-repo triage

Support 'tk add thing #fort-nix' for frictionless capture with routing tags. Triage step (manual or pipeline) resolves inbox items into properly-shaped tickets in target repos.


## Notes

**2026-02-15T03:11:38Z**

Design settled: capture is always local (tk add 'thing #project'). Routed ask lands in target repo with a non-ready status (name TBD, not 'ask' yet). Triage rewrites with project context. Rewritten ticket goes to open, enters ready queue. No human approval gate — agents can create asks for other repos, but limited to 1 external ask per build run. Depth-bounded subtasks + single-external-ask = bounded blast radius.
