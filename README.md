# cxt-manager

**Git for AI context.** A CLI tool for multi-agent workflows.

---

## The problem

Agents don't know where they are. Every session starts cold — re-reading files, re-deriving state, losing time on context that the previous agent already had. In a multi-agent workflow, this compounds: Agent A finishes, Agent B starts, and the handoff lives in conversation history that B can't read.

## The solution

`cxt commit` is `git commit` for agent state. When an agent reaches a natural breakpoint, it calls `cxt commit` with a message. cxt updates `plan.md`, git-commits the change with attribution, and exits. The next agent calls `cxt read`, gets the current state, and picks up without needing the conversation history.

The files live in the project repo. The git log is the history of agent work. Nothing is locked to a platform.

---

## Two files

```
.cxt/
  context.md   — stable project truth (what this is, architecture, decisions)
  plan.md      — live work state (focus, what's done, what's next)
```

`context.md` changes rarely. `plan.md` changes at every breakpoint.

---

## Three commands

```bash
cxt init                        # scaffold .cxt/context.md and .cxt/plan.md
cxt read                        # print current state to stdout
cxt commit "message"            # update plan.md, git commit with attribution
  --agent   <name>              # which agent is committing (required)
  --focus   "new focus"         # update the Focus field
  --done    "item"              # mark an item complete (repeatable)
  --next    "next action"       # update Next action field
  --open    "question"          # add to Open field (repeatable)
```

---

## How agents use it

```
session start  →  cxt read
                  agent reads plan.md, knows where to pick up

agent works    →  ...

natural break  →  cxt commit "completed breakdown — 7 tasks queued" \
                    --agent fugue-planning \
                    --done "breakdown" \
                    --next "run write-task on all 7 tasks"

next agent     →  cxt read
                  sees: next action is write-task on 7 tasks
                  no conversation history needed
```

---

## Design principles

- **No daemon.** Invoked at breakpoints, exits when done.
- **No platform lock.** Any agent system can shell out to `cxt`.
- **Git-backed.** The commit log is the audit trail.
- **Schema-validated.** Bad plan.md updates are rejected before commit.
- **Attribution in every commit.** The git log shows which agent did what.

---

## Integration

Any agent system can call cxt at natural breakpoints. Orchestra (the first integration) calls it after breakdown, after each task PR merge, and at session end. See `github.com/codewithbre/orchestra` for a worked example.

---

## Status

Planning complete. Implementation not started. See `.claude/tasks/` for the task docs.
