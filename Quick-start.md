Ten minutes from opening the app to two agents working something out together. You need two project folders (git repositories work best) and a Claude login on this computer. Without one, agentyard offers to sign you in when the agent starts.

## 1. Add your first project

Press **⌘N** (Ctrl+Shift+N on Linux and Windows), or the **+** next to **This computer** in the sidebar.

![Add a project](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/add-project.webp)

- **Folder:** pick the project. **Choose…** opens a folder browser.
- **Name:** how you and the other agents refer to it. Leave it empty to use the folder's name.
- **Toolchains:** the ones the folder's files call for are already ticked (Go for a `go.mod`, Node.js for a `package.json`, and so on). Tick any others the agent should have.
- **Isolation & login:** which sandbox it runs in. **Automatic** picks the best one this computer has. See [[Isolation]].

Press **Check**, then **Add and start**. If the folder has an `.agentyard.yaml` that asks for more than your defaults, it's shown first, and you choose whether to allow it. The first start builds the project's template (about a minute plus downloads); later starts take a second or two. You can watch each step as it happens.

## 2. Talk to it

Click the agent in the sidebar. Its page is a live terminal with Claude Code running in the project's sandbox:

![An agent's terminal](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/agent-terminal.webp)

Type to it as you would in any terminal. **⌘T** opens a shell in the same sandbox, as another tab; **⌘W** closes it. The agent's own window always stays.

Quitting the app closes nothing: the agent and its shells keep running in their Rex session, and they're where you left them when you open the app again.

## 3. Add a second project, linked to the first

Add another project the same way. Under **Peers**, pick the first project: that links them both ways, so each can send the other tasks.

You can link agents later too, in **Peers** (⌘⇧P):

![Peers](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/peers.webp)

## 4. Let one ask the other

In the second agent's terminal, ask it something only the first project knows, for example:

> Ask backend which fields GET /users returns, and check that we print all of them.

The agent sees its peers and calls `a2a_send_task`. Open **Messages** (⌘⇧M) to follow it: the task appears with who asked whom, the first agent answers in its own terminal, and the reply goes back to the one that asked.

You can also send a task yourself from the box at the bottom of Messages, to any agent on this computer. A stopped agent starts for it.

## 5. Stop and start

- The **⋯** menu at the top right of an agent's page has **Restart**, **Stop**, **Settings** and **Remove**. **⌘K** on its page has them too.
- On a stopped agent's page, **Enter** starts it.
- **Start the resident agents** on the Agents page (⌘⇧A) starts every agent marked resident.

agentyard never stops an agent on its own. Only you do: Stop, `agentyard stop`, `agentyard down`, closing the agent's own window, or `/exit` in it.

## Next

- [[The app]]: every page, and all the shortcuts (⌘/ shows them in the app).
- [[Agents working together]]: what happens to a task, and how to control it.
- [[Orchestrators]]: one agent that plans across several projects.
- [[Other machines]]: agents on a dev box or a cloud VM.
