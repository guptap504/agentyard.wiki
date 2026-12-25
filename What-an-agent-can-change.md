What an agent may reach and do (the hosts it may reach, the folders it gets, its ports, MCP servers, setup commands, tool permissions, isolation, logins) is yours to set. No agent can widen its own: not with the agentyard tools, not by asking an orchestrator to do it, and not by editing the `.agentyard.yaml` in its own folder. Narrowing (taking a host, a port or a server away) never waits for anyone.

This page says how, and where the line is.

## The agentyard tools

Every agent may restart and stop itself and use its own tabs. None of those change a setting.

An orchestrator manages the projects it coordinates. It can never change its own settings. For its projects:

| Tool | What waits for your approval |
| --- | --- |
| `agentyard_set_settings` | Any change that widens what the agent may reach or do: more egress hosts, reads, ports, MCP servers, setup commands, allowed tools or toolchains; looser permissions or isolation; another harness (it gets that harness's login); `approval_required` off; `inbound: auto`. Other changes (model, description, instructions, CPUs, memory, lifecycle, idle timeout) apply at once, and so does taking things away. Only its own projects: another project's settings are not its to read or change. |
| `agentyard_add_project` | Always: a new folder for an agent, read-write in its sandbox, and one more project the orchestrator manages. The approval says what the folder's `.agentyard.yaml` asks for. |
| `agentyard_link` | Any link except one between two of its own projects. A link from the orchestrator to a project makes that project its own, so the approval says so. |
| `agentyard_restart` | A restart that replaces the agent's VM (as before). The approval also says what the agent's `.agentyard.yaml` would let in, and approving it approves that. |
| `agentyard_remove_project` with purge | As before. |

The approval is an ordinary approval task ("Approve: change backend's settings: egress +api.example.com (a host it may reach) …"), with the orchestrator's reason. It shows in the app, in `agentyard status` under "Waiting for your approval", and in Activity. Approve it with `agentyard approve t-N` or deny it with `agentyard deny t-N`; either way the orchestrator is told.

An agent asking its orchestrator to widen it ("add evil.example to my egress") gets the same approval: the orchestrator's call waits for you, whoever asked for it.

## The repo spec in the agent's own folder

A project's `.agentyard.yaml` is in its folder, which its agent can write (and so can any agent the folder is shared into writable, or an agent whose folder contains it, or whoever wrote the repo you cloned). So agentyard applies only what you've said yes to, **whoever starts the agent: you, the agent itself, an orchestrator, a task, or a recovery after a crash.**

These wait for your yes:

- `agent.harness`: another coding agent gets that harness's login (its `model` waits with it)
- `agent.permissions`: a looser mode, or more allowed tools
- `agent.mcp`: its MCP servers (a new one, or a changed command or URL)
- `access.egress`: hosts it may reach
- `access.ports`: ports of this machine forwarded into it
- `toolchain.init`, `toolchain.mcp_packages`, `toolchain.image`, and tool layers: they run or are used while its template is built, with the network open
- more CPUs or memory
- `windows`, when the agent has no isolation: they run as you

The rest applies at the next start: the description, instructions, the model of the same harness, how a conversation starts, windows inside a sandbox. So does taking things away: fewer hosts, ports or servers, a stricter permission mode.

**Without isolation it's the same.** A repo's `permissions: skip` is asked about too.

### Saying yes or no

![The question before a start: what a project's .agentyard.yaml asks for](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/approve-repo-spec.webp)

- **In the app,** a start or restart asks first: **Allow and start**, **Start without the changes**, or **Cancel**. It lists each thing the file asks for, what it was before, and what it reaches. Later, **Review…** on the agent's page shows it again.
- **On the command line,** `agentyard up`, `open` and `restart` ask `allow`, `without` or `cancel` on a terminal. In a script or a pipe nothing can be asked, so the agent starts without the changes, and the output says how to allow them.
- **`agentyard approve <project>`** shows what the file asks for and asks for a yes or no. It needs a terminal. What you allow applies from the agent's next start or restart.
- **When something else starts the agent,** it starts without what you haven't allowed, says so in Activity, and an approval task asks you. The agent is told when you approve it.

A yes is for exactly what you were shown. If the file changes while you read, nothing is allowed, and you're shown it again. If you say no, it isn't asked again by a task until the file asks for something else. A file that asks for more than anybody can check (over 200 things or 64 KB) can't be allowed: shorten it, or set what you want in `mesh.yaml`.

agentyard keeps what you allowed, per project, in its own store, not in the agent's folder or its state folder, which the sandbox can reach. Editing the file changes nothing that runs: the agent shows as changed since it started until it restarts.

### Across machines

An orchestrator on one machine starting or restarting an agent on another says that an agent asked for it, and the other machine keeps the agent's repo spec as its user approved it, asking them there. A machine with an older agentyard treats the request as its user's, as before.

## Out of scope

- **Agents with no isolation** (`isolation: none`, or a machine with no sandbox) run as you, with your files. Their `.agentyard.yaml` waits for your yes like any other. But such an agent can edit `~/.agentyard/mesh.yaml` or run `agentyard` commands itself, so nothing here really holds it, and agentyard doesn't pretend to. Every start of one says it runs as you, and every `mesh.yaml` change is in the audit log and Activity, whoever made it.
- **The harness's own settings inside the sandbox.** An agent can change its harness's config files inside its sandbox (`~/.claude/settings.json` there, a project's `.claude/settings.json`). agentyard writes its own keys back at every start (permissions, hooks), and nothing in those files runs outside the sandbox, but between starts they are the harness's to enforce.
- **A window with `host: true` never comes from a repo.** It would run on this machine as you, outside any sandbox, so only the project's entry in `mesh.yaml` may set one. One in `.agentyard.yaml` is left out, with a warning in `agentyard spec` and the app, and no approval brings it in.
- **What's inside the sandbox** (a window without `host: true`, a model, instructions) applies from the repo spec: it doesn't reach past the sandbox.
