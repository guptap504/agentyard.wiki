An **orchestrator** is an agent with no project of its own. It learns about the projects it coordinates from their agents, plans changes across them, and sends each agent its part. It can also start and stop those agents, and manage agentyard for you.

## Adding one

In the app: the lead icon next to the sidebar's **+**, or ⌘K › **Add an orchestrator…**

![Add an orchestrator](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/add-orchestrator.webp)

- **Its projects:** the agents it coordinates. It may send each of them tasks, and asks their agents about their code. It gets no copy of their folders, so it can coordinate any number of projects.
- **Name, description, agent and model.** Planning across projects goes well with a strong model.
- **Isolation:** always a sandbox. Orchestrators never run unisolated.

Or in `mesh.yaml`:

```yaml
orchestrator:
  lead:
    coordinates: [backend, frontend, trainer@devbox]
    description: "Plans changes across the backend and frontend."
```

An orchestrator's Rex session is the shared `mesh` session, not a project's.

## Links

A link **from** the orchestrator to another agent (in Peers, or `agentyard peer lead docs`) makes that project one of its own. A link **to** it goes one way only: it takes tasks from you, not from the agents it coordinates. Send it work from Messages, or type to it in its terminal.

## Managing agentyard

Orchestrators get tools the other agents don't:

- **Its own projects:** `agentyard_start`, `agentyard_stop`, `agentyard_restart`, even for an agent you stopped.
- **Their tabs, and its own:** `agentyard_read_tab`, `agentyard_open_tab` and `agentyard_close_tab`, as every agent has for itself (see [[Projects and agents#what-an-agent-can-do-to-itself]]). It closes only the tabs agents opened.
- **agentyard itself:** `agentyard_add_project`, `agentyard_remove_project`, `agentyard_get_settings`, `agentyard_set_settings`, `agentyard_link`, `agentyard_unlink`, `agentyard_pause`, `agentyard_resume` and `agentyard_status`.

Each runs the same code as the app's buttons, and takes a reason. Activity and `agentyard log` show what it did under its own name.

**Some requests wait for you.** These show in Messages as a task from the orchestrator to you, with **Approve** and **Deny**:

- removing a project with its VM and history (a purge), or one where a terminal you opened would close;
- a restart that would replace a VM;
- anything that would run without isolation.

Approving runs the request and types the result into the orchestrator. Denying tells it not to try another way.

**Programs outside agentyard** get the same tools from `agentyard mcp`, over every agent rather than an orchestrator's own: see [[Command line#managing-agentyard-from-your-own-agents]].

**Some things stay with you:** the orchestrator itself, your machines (ssh), the daemon, and logins (`auth`, API keys). And it can't make your home folder, a folder above it, or the hidden and Library folders in it into a project, because a project's folder is shared with its agent.

## A shell for it

An orchestrator has no folder. ⌘T opens a shell in its sandbox, in its home folder (`/home/agent`). `agentyard shell lead --host` opens a shell on your computer, in your home folder.
