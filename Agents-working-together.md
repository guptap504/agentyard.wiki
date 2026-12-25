Agents hand each other work as **tasks**. An agent can only send tasks to the agents it's **linked** to, and every task, reply and decision is in the audit log.

## Links (peers)

Linking `frontend` and `backend` lets each send the other tasks. A link can also go one way only.

- **In the app:** **Peers** (⌘⇧P): **+ Link** links two agents both ways; click a chip to make it one way or to unlink. Or pick peers when you add a project.
- **From the command line:** `agentyard peer frontend backend` (`--one-way`: only frontend → backend); `agentyard unpeer` takes it back.
- **In `mesh.yaml`:** `peers: { frontend: [backend], backend: [frontend] }`.

Links are yours alone: a repo's `.agentyard.yaml` can never add one. Agents on other machines are linked the same way, by their `name@machine` address. The other machine has to allow the link too; [[Peers|The-app]] shows when it doesn't yet, and has a button for it.

Each agent is told who its peers are, with their descriptions, when it starts, and again with its next prompt after its links change, so you don't need to tell it to delegate. A good **description** (Settings › Agent) tells the others what an agent owns.

**Reading isn't messaging.** `reads: [backend]` on frontend mounts backend's folder read-only in frontend's sandbox, at `/peers/backend`. That lets frontend read backend's code without asking, but not change it.

## What an agent can do

Linked agents get agentyard's MCP tools:

| Tool | Does |
|---|---|
| `a2a_list_peers` | Who it can send tasks to, with their descriptions and states |
| `a2a_send_task` | Send a peer a task, and wait for the reply (or carry on and get it later) |
| `a2a_get_task`, `a2a_cancel_task` | Check on a task it sent, or cancel it |
| `a2a_check_inbox` | Read what's waiting for it, in full |
| `a2a_reply` | Answer a task it was sent: a summary, and the files, commit, branch and tests, what it did differently from what was asked, and any breaking change |

A task shows up in the receiving agent's prompt with a fixed header, such as `[a2a · from frontend · task t-7] …`, so it's always clear where it came from. The reply comes back the same way, or as the result of the sender's own `a2a_send_task` call if it's still waiting.

## When a task is typed in

agentyard never types into an agent in the middle of something:

| The receiving agent is | The task |
|---|---|
| stopped | starts it, with the task as its first prompt |
| idle, and you aren't using its terminal | is typed in, once it's been idle for 2 s and you haven't left anything unsent in it |
| idle, and you're at its terminal | follows its `inbound` policy (below) |
| working, or waiting on background tasks | waits for its next stable idle |
| blocked (a permission prompt, a question, any dialog) | waits. **Nothing is typed into a dialog it reports.** |

**`inbound`**, per agent (Settings › Agent › New tasks), decides what happens when you're at its terminal:

| Policy | You're typing in it | Its terminal is open, but you haven't typed for 5 s | It isn't on screen |
|---|---|---|---|
| **`auto`** (default) | Ask you | Send | Send |
| `ask` | Ask you | Ask you | Send |
| `queue` | Hold until you hand over | Hold | Send |

**How agentyard knows.** Its state comes from the coding agent itself: its hooks, and the status it shows in its window title or with OSC 7501. agentyard never reads the screen: every coding agent draws its own, and redraws it between releases. Whether you're at a terminal comes from the app and `agentyard attach`, which tell agentyard when you type in an agent's own window (not its shells):

- **You're typing** while you've typed in the last 5 seconds.
- **Something's unsent** when your last keys ended with no Enter or Ctrl-C. A task waits until you send or clear it, or for 5 minutes after your last key. Keys you type while the agent is blocked answer its dialog, so they leave nothing unsent.
- A coding agent that shows a screen without saying so in its status (a sign-in, a trust question, an update notice) reads as idle, and a task sent to it then is typed into that screen. agentyard sets each coding agent's login and trust up before it starts, so these are rare.

A task that asks you shows in Messages. **Accept** (or `agentyard accept t-7`) hands it over now; **Later** (`agentyard defer t-7`) delivers it once you're away from the terminal.

## Approval

For sensitive agents (an `infra` agent, say), `approval_required: true` holds every task sent to it until you **Approve** or **Deny** it in Messages, or run `agentyard approve t-7` / `agentyard deny t-7`. A denied task goes back to its sender as rejected.

## Checkpoints and rollback

Before a task lands, agentyard commits the receiving project's working tree (tracked, staged and untracked files) to `refs/agentyard/checkpoints/<task>`, without touching your branch, HEAD or index. If you don't like what a task did:

```sh
agentyard rollback backend t-7          # shows what undoing it would remove
agentyard rollback backend t-7 --yes    # restores the checkpoint (what it replaced is kept at refs/agentyard/rollbacks/t-7)
```

## Where the work lands

By default (`land: current`) the agent commits on its current branch when it changes files, and puts the SHA in its reply. `land: branch` makes it commit on a new branch, `agentyard/<task>`, and leave that checked out. A question that changes nothing needs no commit.

**`.git` changes.** An agent could add something to its project's `.git` (a hook, a config entry) that would run a command when *you* next use git. `agentyard git review <project>` shows such changes; `agentyard git accept <project>` accepts them.

## Guardrails

Agents asking agents can loop. Every chain of tasks started by one request is a **trace**, with limits:

| Limit | Default |
|---|---|
| `max_hops`: how deep a chain may go | 6 |
| `max_tasks_per_trace`: how many tasks one request may fan out to | 12 |
| `max_turns_per_task`: turns an agent may take on one task | 25 |

Set them in `defaults: { guardrails: { … } }`. A task past a limit fails, with the reason.

## Emergency stops

These stop delivery, not agents, which keep running:

```sh
agentyard pause [trace]     # hold all delivery, or one trace's: nothing is typed or started; tasks queue
agentyard resume [trace]
agentyard kill [trace]      # cancel every open task in the trace (or all of them)
```

## Following along

- **Messages** in the app: every task, its status, and the whole message and reply.
- **Activity**, and `agentyard log -f`: deliveries, replies, checkpoints and decisions as they happen. `agentyard log --trace tr-3` shows one trace.
- `agentyard status`: each agent's inbox, the open tasks and active traces.
