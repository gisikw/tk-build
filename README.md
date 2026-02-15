# tk-build

A plugin for [ticket](https://github.com/wedow/ticket) that runs automated
build pipelines against tickets. Define your pipeline as YAML, drop in prompt
files, and let an LLM implement your tickets.

## Install

Symlink the binary onto your PATH:

```bash
ln -s /path/to/tk-build/bin/tk-build ~/.local/bin/tk-build
```

## Quick Start

```bash
# Initialize a pipeline in your repo
tk build init

# Run it against a ticket
tk build exo-1234
```

## How It Works

`tk build <ticket-id>` reads `.tk/pipeline.yml` from your repo and walks
through stages sequentially. Each stage is either:

- **prompt** — sends the ticket + context to an LLM via the `claude` CLI
- **run** — executes a shell command (tests, linting, etc.)

Stage outputs are fed forward to the next stage. If a stage fails, the
executor retries (up to `max_retries`) and then reports the outcome.

### Outcomes

| Outcome | Meaning |
|---------|---------|
| `SUCCEED` | All stages passed |
| `FAIL` | A stage failed after retries |
| `BADLY_DEFINED` | Triage says the ticket isn't actionable |
| `BLOCKED` | A dependency was identified during build |

Outcomes are written back to the ticket as notes via `tk add-note`.

## Pipeline Format

```yaml
# .tk/pipeline.yml
model: claude-sonnet-4-5-20250929   # default model for prompt stages
max_retries: 2                       # retries per stage
discretion: medium                   # low | medium | high

stages:
  - name: triage
    prompt: triage.md          # file in .tk/prompts/
    on_fail: badly_defined     # outcome if this stage fails

  - name: implement
    prompt: implement.md

  - name: verify
    run: just test             # shell command
    on_fail: fail

  - name: review
    prompt: review.md
    model: claude-opus-4-6     # override model for this stage
    on_fail: fail

on_succeed:                          # runs BEFORE ticket is closed
  - echo "${CHANGED_FILES}" | xargs git add
  - git add .tickets/${TICKET_ID}.md
  - git commit -m "tk-build: implement ${TICKET_ID}"
  - git push

on_close:                            # runs AFTER ticket is closed
  - just deploy                      # safe even if it kills the process
```

The ticket is automatically closed between `on_succeed` and `on_close`. This
separation matters when a post-close command might kill the build process (e.g.
restarting a service that's running the build). Since the ticket is already
closed, it won't be picked up again on restart.

### Stage Properties

| Property | Type | Description |
|----------|------|-------------|
| `name` | string | Stage identifier |
| `prompt` | string | Prompt file in `.tk/prompts/` (makes it a prompt stage) |
| `run` | string | Shell command (makes it a run stage) |
| `model` | string | Override the pipeline-level model |
| `on_fail` | string | Outcome on failure: `fail` (default), `badly_defined`, `blocked` |

### Lifecycle Hooks

| Hook | When | Use case |
|------|------|----------|
| `on_succeed` | After all stages pass, **before** ticket is closed | Commit, push, tag |
| `on_close` | **After** ticket is closed | Deploy, restart services, notify |

**Environment variables** available to hooks:

| Variable | Description |
|----------|-------------|
| `TICKET_ID` | The ticket being built |
| `CHANGED_FILES` | Files modified by the `implement` stage (newline-separated) |

### Discretion

The `discretion` setting (pipeline-level) controls how aggressively the agent
makes assumptions vs. flagging ambiguity:

| Level | Behavior | Good for |
|-------|----------|----------|
| `low` | Conservative. Flags anything ambiguous. | Production services, regulated code |
| `medium` | Investigate first, flag genuine architectural choices. | Most repos (default) |
| `high` | Make reasonable assumptions, note them, keep moving. | Personal projects, prototyping |

## Examples

Use `tk build list` to see available examples, then:

```bash
tk build init           # uses 'default'
tk build init minimal   # bare-bones, just implement
```

### default

Full pipeline: triage → implement → verify → review. Good starting point
for most repos.

### minimal

Just implementation, no gates. For when the ticket is already well-specified
and you want to skip ceremony.

## Build Logs

Each run creates a timestamped directory under `.tk/builds/` with:
- `ticket.md` — the ticket content at build time
- `<stage>.md` / `<stage>.log` — output from each stage
- `<stage>.stderr` — stderr from claude invocations
- `changed_files.txt` — files modified by the implement stage

Add `.tk/builds/` to `.gitignore`.

## Roadmap

- [ ] Pluggable model backends (local models, API-direct)
- [ ] Async execution (kick off and check later)
- [ ] `BLOCKED` outcome creates dependency tickets automatically
- [ ] Invariants scan stage type
- [ ] `tk build status` for async runs
