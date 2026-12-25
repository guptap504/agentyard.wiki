Ten minutes from opening the app to two agents working something out together. You need two project folders (git repositories work best) and a Claude login on this computer. Without one, agentyard offers to sign you in when the agent starts.

## 1. Add your first project

Press **⌘N** (Ctrl+Shift+N on Linux and Windows), or the **+** next to **This computer** in the sidebar.

![Add a project](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/add-project.webp)

Only the folder is needed: **Choose…** opens a folder browser. Then press **Add and start**.

The rest has defaults, which you can change later in the agent's settings:

- **Name:** how you and the other agents refer to it. Left empty, it's the folder's name.
- **Agent:** the coding agent it runs. Claude Code, unless you pick another.
- **More options:** its toolchains, model, description, peers and how it takes work. The line says what's set, such as "Go, from go.mod".
- **Isolation & login:** which sandbox it runs in. **Automatic** picks the best one this computer has. See [[Isolation]].

If the folder has an `.agentyard.yaml` that asks for more than your defaults, it's shown first, and you choose whether to allow it. **Review** shows what will be written even when nothing needs an answer.

**The first start takes a few minutes in a sandbox.** It downloads what's missing and sets the agent up once. Its page shows each step, and you can leave it. Later starts take about a second. If the coding agent has no login on this computer, the start asks you to sign in, installs the coding agent first if need be, and goes on by itself after.

## 2. Talk to it

Click the agent in the sidebar. Its page is a live terminal with Claude Code running in the project's sandbox:

![An agent's terminal](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/agent-terminal.webp)

Type to it as you would in any terminal. **⌘T** opens a shell in the same sandbox, as another tab; **⌘W** closes it. The agent's own window always stays.

Quitting the app closes nothing: the agent and its shells keep running in their Rex session, and they're where you left them when you open the app again.

## 3. Add a second project, linked to the first

Add another project the same way. Under **More options**, in **Peers**, pick the first project: that links them both ways, so each can send the other tasks.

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
- **Start the always-on agents** on the Agents page (⌘⇧A) starts every agent set to **Always on**.

agentyard never stops an agent on its own. Only you do: Stop, `agentyard stop`, `agentyard down`, closing the agent's own window, or `/exit` in it.

## Next

- [[The app]]: every page, and all the shortcuts (⌘/ shows them in the app).
- [[Agents working together]]: what happens to a task, and how to control it.
- [[Orchestrators]]: one agent that plans across several projects.
- [[Other machines]]: agents on a dev box or a cloud VM.
