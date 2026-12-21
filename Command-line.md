Everything the app does is a command too. `agentyard` with no arguments prints grouped help; with no `mesh.yaml` yet, it starts with the three steps to take. See [[Install]] for putting it on your PATH.

## Getting started

```sh
agentyard add ~/code/backend                     # register a folder; detects its toolchain
agentyard add ~/code/frontend --peer backend     # and link it with backend, both ways
agentyard open frontend                          # its Rex session, the agent started if stopped, shown in Rex.app
agentyard attach frontend                        # or: the agent's window in this terminal
```

`add` takes `--name N`, `--peer P` (repeatable), `--harness agy`, `--model M`, `--python uv|pyenv|conda` and `--no-detect`.

## Terminals

| Command | Does |
|---|---|
| `open <project> [--no-focus]` | The project's Rex session, its agent started if stopped, shown in Rex.app |
| `attach <project> [--window W] [--shell]` | The agent's window in this terminal (kitty, Ghostty, iTerm…), like `tmux attach`. **Ctrl-\\** detaches. **Ctrl-]** then **n**/**p** for the next or previous window, **j**/**k** for another agent, **c** for a new shell, **g** for a picker |
| `shell <project> [-- cmd]` | A new window in the session: a shell (or `cmd`) in the agent's sandbox |
| `shell <project> --host` | A shell on this computer, in the project folder |

## Agents

| Command | Does |
|---|---|
| `up [projects…]` | Start the resident agents, or the named ones, step by step |
| `stop <project>` | Stop one agent; its in-flight tasks fail back as stopped by user |
| `restart <project>` | Restart one agent to pick up settings; it carries on with its conversation |
| `down` | Stop every agent, then the daemon (the only bulk stop) |
| `discard <project>#<task>` | Remove an ephemeral worker now |
| `peer <a> <b> [--one-way]`, `unpeer …` | Link or unlink two agents |
| `spec <project> [--json]` | The resolved settings, where each came from, the template hash and the start plan |
| `detect <project> [--apply]` | Re-run toolchain detection; show (or write) what changed |
| `remove <project> [--purge]` | Stop its agent and unregister it; `--purge` deletes its VM and state too |

## Seeing what's going on

| Command | Does |
|---|---|
| `list` | One line per agent (below) |
| `ports [agents…] [--json]` | The ports agents listen on, and the forwards to this computer: a table on a terminal, TSV in a pipe, JSON Lines with `--json` (see [[Ports]]) |
| `status [--json]` | The daemon, the login's expiry, each agent's state and inbox, tasks, traces, and disk |
| `events [--json] [agents…]` | Live progress from the daemon: starts, builds, recovery |
| `log [-f] [--trace T] [--json]` | The audit log: sentences on a terminal, columns in a pipe |

### `list`, for pipes

`list` prints a table on a terminal, tab-separated lines in a pipe, and JSON Lines with `--json`. Columns are only ever added at the end, so scripts keep working. `--watch` streams changes.

```sh
agentyard list | fzf | cut -f1 | xargs agentyard attach
agentyard list --json | jq -r 'select(.state == "blocked") | .name'
```

`list` and `status` work with no daemon running: an agent with a running VM shows as `unknown` until the daemon is back.

### Progress output

`up`, `open`, `shell`, `restart`, `build` and `events` print each step as it happens: coloured on a terminal (`--color auto|always|never`, or `NO_COLOR`), plain in a pipe, and JSON Lines with `--json` (`time`, `agent`, `op`, `step`, `status`, `msg`, `detail`, `elapsed_ms`). `-q` prints only each agent's final line; `-v` adds the template build's output. A failed step carries the error and the command to run next (`detail.hint`).

## Tasks

| Command | Does |
|---|---|
| `accept <task>`, `defer <task>` | Hand a held task to its agent now, or once you're away from its terminal |
| `approve <task>`, `deny <task>` | Let a task through to an `approval_required` agent, or refuse it |
| `rollback <agent> <task> [--yes]` | Show what undoing a task would remove; `--yes` restores the checkpoint |
| `git review <project>`, `git accept <project>` | What the agent changed in `.git` that could run a command on your computer; accept it |
| `pause [trace]`, `resume [trace]` | Hold all delivery, or one trace's (agents keep running) |
| `kill [trace]` | Cancel every open task in the trace, or all |
| `send <agent> <message> [--wait S] [--json]` | Give an agent a task from you, as Messages does; `--wait` waits up to S seconds for its reply |
| `task <task-id> [--wait S] [--json]` | A task's status, and its reply once it's in |
| `a2a status`, `a2a token` | The [[A2A endpoint]] |
| `mcp` | An MCP server on stdio, for programs outside agentyard to manage it as you (below) |
| `skills [install\|remove\|show] [--to claude,agents,gemini] [--project DIR]` | The agentyard skill for your own coding agents (below) |

### Managing agentyard from your own agents

`agentyard skills install` writes the agentyard skill where each coding agent you have looks for skills:

| Folder | Read by |
|---|---|
| `~/.claude/skills` | Claude Code |
| `~/.agents/skills` | Codex, GitHub Copilot, OpenCode, pi |
| `~/.gemini/skills` | Gemini CLI |

It only writes for the agents it finds; `--to` names them. `--project DIR` writes into that project's `.claude/skills` and `.agents/skills` instead. A new session picks it up.

`agentyard mcp` gives an MCP client the same operations as tools. For Claude Code: `claude mcp add agentyard -- agentyard mcp`. In Claude Desktop or an editor, add a server with the command `agentyard` and the argument `mcp`. It acts as you, over every agent, and can also open, read and close the tabs of an agent's session (`agentyard_read_tab` reads the latest output, or further back with `scroll`). Stop, restart, remove and closing a tab are marked destructive, so the client asks first. Approving an orchestrator's held request is left to you.

## Maintenance

| Command | Does |
|---|---|
| `build [project]` | Build missing templates ahead of time |
| `reset <project> --yes` | Wipe a stopped agent's state (logins, history) |
| `clean [--yes] [--seeds] [--json]` | List (or, with `--yes`, remove) unused templates, build leftovers and removed agents' VMs |
| `setup [--check]` | Set this machine up, as you; `--check` only shows |
| `service install\|uninstall\|status` | Run the daemon at login |
| `daemon` | Run the daemon in the foreground (other commands start it on demand) |
| `daemon restart` | Restart the daemon on this build; agents keep running |
| `version` | The version |

## Other machines

| Command | Does |
|---|---|
| `host add <name> <ssh-target>` | Set up another machine over ssh, as you |
| `host forward <name> on\|off` | Lend that machine short-lived tokens of this machine's Claude login |

## Environment

| Variable | Does |
|---|---|
| `AGENTYARD_HOME` | Use another folder in place of `~/.agentyard` (its `mesh.yaml`, state, templates, logs). Handy to try things without touching your real setup |
| `AGENTYARD_REX_SERVER`, or `-S <server>` | The Rex server to use; the default is your default server |
| `AGENTYARD_LOG_LEVEL=debug` | Add template build output to the daemon log |
| `NO_COLOR` | No colours |
