# conductor

**An orchestrator for a crew of coding agents.**

Instead of opening ten terminals, hand-creating ten git worktrees, and
babysitting ten agent sessions, you hand work to `conductor`. It fans the
work out across isolated worktrees and tmux windows, runs one coding agent
per task, and (optionally) routes each change through a validation gate.

You manage **one** thing — the conductor session — instead of ten.

## Captain vs. first mate

Think of yourself as the **captain**. You set the destination and the
standards. You should not be down in the engine room turning every valve.

`conductor` is your **first mate**: you give one order, and it does the
fiddly, repetitive coordination — provisioning a clean worktree per task,
spawning a tmux window, launching the agent with the right prompt, and
queuing the validation gate behind it. You command one orchestrator; it
commands the crew of agents.

## Why

Running agents in parallel is genuinely useful, but the *operational* cost is
real and boring:

- every parallel task wants its **own worktree** so agents don't stomp on
  each other's files;
- every task wants its **own terminal** so you can watch and intervene;
- every change should ideally pass the **same validation** before you trust
  it.

`conductor` automates exactly that loop so the marginal cost of "also try
this in three other repos" drops to a single command.

## Install

`conductor` is a single bash script. Put it on your `PATH`:

```sh
git clone <this-repo> conductor
cd conductor
chmod +x conductor
ln -s "$PWD/conductor" /usr/local/bin/conductor   # or copy it anywhere on PATH
```

### Requirements

- **tmux** (required) — `brew install tmux`
- **git** (required)
- a coding agent CLI: **`claude`** is used if present, otherwise **`codex`**
- **optional**: [`wt-pool`](#how-it-composes-wt-pool--guardrail) for worktree
  provisioning, and [`guardrail`](#how-it-composes-wt-pool--guardrail) for
  validation. Both are auto-detected; conductor works without them.

## Usage

```sh
# One task in the current repo, validated with the PR gate afterward
conductor task "Add retry/backoff to the HTTP client" --gate pr

# One task in a specific repo, no validation gate
conductor task "Write unit tests for the parser" --repo ~/code/myapp

# Local-only gate (faster than the full PR gate)
conductor task "Fix the flaky timezone test" --gate local

# Same task, fanned out across several repos in parallel (one window each)
conductor fanout "Bump the logging library to v2 and fix call sites" \
  ~/code/service-a ~/code/service-b ~/code/service-c

# See what the crew is doing
conductor status

# Watch / drive any agent directly
tmux attach -t conductor
```

What `conductor task` does, concretely:

1. ensures a tmux session named `conductor` exists;
2. creates a **fresh worktree** off the repo's current HEAD (via `wt-pool`,
   or `git worktree add` if `wt-pool` is absent);
3. opens a **new tmux window** rooted in that worktree;
4. launches the **agent CLI** seeded with your task description;
5. if `--gate pr|local` was given, queues `guardrail run --gate <gate>` to
   run **after** the agent finishes in that same window.

`fanout` is just step 1–4 repeated once per target repo, so all the agents
run side by side.

## How it composes wt-pool + guardrail

`conductor` is deliberately thin. It is the *coordinator*; the heavy lifting
of worktrees and validation belongs to focused tools. If those tools are on
your `PATH`, conductor uses them; if not, it falls back so it always works.

| Concern             | Preferred tool | Fallback when absent             |
| ------------------- | -------------- | -------------------------------- |
| Worktree per task   | `wt-pool`      | `git worktree add` (built in)    |
| Validation pipeline | `guardrail`    | skipped (with a visible notice)  |
| Parallel terminals  | `tmux`         | *required* — no fallback         |
| The actual coding   | `claude`       | `codex`                          |

**Worktrees (`wt-pool`).** When `wt-pool` is on `PATH`, conductor runs
`wt-pool add <branch>` inside the target repo and uses the worktree path it
reports. If `wt-pool` is absent (or doesn't yield a usable path), conductor
provisions the worktree itself with `git worktree add -b <branch>` under
`../.conductor-worktrees/<repo>/`.

**Validation (`guardrail`).** A `--gate pr` or `--gate local` flag appends a
`guardrail run --gate <gate>` step to the window, so each change is checked
the moment the agent is done. If `guardrail` isn't installed, the gate is
skipped and the window prints a notice instead of failing.

The result: conductor reads as *"fan out, run an agent, validate"* and each
of those verbs is a tool you can swap, upgrade, or run on its own.

## Status

Be honest about what's real. This is a working skeleton with real tmux + git
wiring, not a demo.

### Works now

- **Explicit `fanout`** across multiple repos, one tmux window each.
- **Per-task wiring**: tmux session/window management, fresh git worktree
  creation, agent launch seeded with the task, and an optional `guardrail`
  gate chained after the agent.
- **Graceful integration**: auto-detects and uses `wt-pool` and `guardrail`
  when present; falls back to `git worktree add` and skips validation when
  they aren't.
- `conductor status` reporting on the live crew.

### Roadmap (not yet implemented)

- **Natural-language decomposition** — handing conductor one high-level
  request (e.g. *"migrate the codebase off the deprecated SDK"*) and having
  it automatically plan and fan out N parallel tasks. Today you express the
  parallelism yourself via `fanout`.
- **Interactive "talk-to-it" mode** — a conversational front end where you
  steer the crew, reassign work, and merge results without dropping to
  individual tmux windows.

## License

MIT — see [LICENSE](LICENSE). Copyright (c) 2026 David Chung.
