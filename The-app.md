A tour of the desktop app. On Linux and Windows, read **Ctrl+Shift** wherever this page says **⌘**, and **Ctrl+Shift** plus the key wherever it says **⌘⇧**.

## The layout

- **The sidebar** lists every agent, grouped by machine, with its state (idle, working, blocked, stopped…). **⌘B** hides or shows it. **+** adds a project; the icon next to it adds an orchestrator. At the bottom: **Add a machine…** and the daemon's status, whose menu has **Appearance**, **Check for updates** and **Stop agentyard…**. The first start's setup shows its steps there, with a progress bar for each download.
- **The top bar** has five buttons at the right, one per page: **Agents**, **Messages**, **Activity**, **Peers** and **Machines**.
- **An agent's page** is its terminals, as tabs.

## Agents (⌘⇧A)

![Agents](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/home.webp)

Every agent, as a card per machine, with its description and state. **Start the resident agents** starts the agents marked `lifecycle: resident` that are down. When agents on this computer run without isolation, this page also shows the steps that would give them a sandbox.

## An agent's page

![An agent's terminal](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/agent-terminal.webp)

- The first tab is the **agent's own window**: Claude Code, running in the project's sandbox.
- **+** on the tab bar, or **⌘T**, opens a **shell in the same sandbox**, as the `agent` user in `/workspace`. **⌘W** closes it. **⌘1–9** picks a tab; **⌘→** and **⌘←** step through them.
- Every tab is a terminal in the project's Rex session, on agentyard's own Rex server. Quitting the app closes nothing, and the tabs are where you left them when you open it again. You can also open the same session in a terminal such as kitty or Ghostty with `agentyard attach`.
- When the agent stops and starts again, its tabs come back as they were: the same order and names, the same tab in focus, each in its folder. A tab that ran a command comes back as a shell that says what ran there (see [[Projects and agents|Projects-and-agents#tabs-come-back]]).
- **⋯** at the top right: **Restart**, **Stop**, **Settings**, **Remove**.
- When you change an agent's settings while it runs, a note above the terminal says what changed and whether a restart applies it.
- While an agent starts, its page shows each step. A download has a progress bar: with how much is done when its size is known, and moving without a percentage when it isn't (a VM image pull, a template build).

**The terminal** is the same in every tab: 256 colours and true colour, a UTF-8 locale and your time zone. Icons from Nerd Fonts (nvim's file icons, prompts) draw if a Nerd Font is installed on the computer, such as Symbols Nerd Font Mono. It's built on Ghostty's terminal core, so it also has:

- **The kitty keyboard protocol.** Programs that ask for it (Claude Code, neovim, Helix) get keys such as Shift+Enter, Ctrl+I and Esc as themselves.
- **Images.** It draws images sent with the kitty graphics protocol (`kitten icat`, yazi, image previews), including its Unicode placeholders, which mdfried's headers and ratatui-image use. It doesn't draw sixel. An image doesn't come back when a tab is drawn again from Rex: after the app restarts, or in a tab you hadn't looked at in a while.
- **Whole emoji, flags and Indic scripts**, and curly, coloured and double underlines.
- **Links.** **⌘-click** (Ctrl-click on Linux and Windows) opens a link in your browser: one a program marks as a link (OSC 8), or a plain web address.
- **Copy from programs.** A program's copy (OSC 52, as tmux, neovim and programs over ssh use) reaches your clipboard, but only from the tab on screen. No program can read your clipboard.
- **Find.** **⌘F** finds text in the tab and its history: Enter and Shift+Enter go to the next and previous match, Esc closes it.

Select text with the mouse and copy it with **⌘C**; **⌘A** selects the whole tab, history included. On Linux and Windows, **Ctrl+Shift+C** and **Ctrl+Shift+V** copy and paste. In a program that uses the mouse (Claude Code, `vim` with `mouse=a`), hold **Shift** to select.

## Messages (⌘⇧M)

![Messages](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/messages.webp)

- **The box at the top** sends a task to any agent on this computer, as if a peer had sent it. A stopped agent starts for it. **⌘↵** sends.
- **Below it, every task** between agents, and yours to them: who asked whom, its status and when. Open and held tasks come first.
- **Click a task** to see the whole message and the reply: the answer, anything the agent did differently from what was asked, a breaking change if there was one, and the commit, files and tests.
- A task held for you has **Accept**, **Approve** or **Deny** (see [[Agents working together]]).
- **✕** removes a finished task; **Clear finished** removes them all.

## Activity (⌘⇧E)

![Activity](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/activity.webp)

What the daemon is doing (**Live**) and what happened (**Log**): starts and stops step by step, deliveries, replies, checkpoints, links made or taken back, and each settings change, with what changed. Filter it to one agent at the top right.

Notifications, at the bottom right of the window, are only for what needs you: an error, an agent that failed or is blocked, a task waiting for your approval. Everything else is here.

## Peers (⌘⇧P)

![Peers](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/peers.webp)

One row per agent, with the agents it's linked to as chips: **⇄** both ways, **→** it sends tasks to, **←** it takes tasks from. **+ Link** links it with another agent, both ways. Click a chip to make the link one way, or to unlink. Changes are written to `mesh.yaml` and apply at once.

## Machines (⌘⇧H)

![Machines](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/machines.webp)

This computer (its platform, its isolation, its agents) and the other machines you've added over ssh. Each other machine shows whether it's linked, with **Update** and **Remove**, and **Add a project** to add one there. Adding a machine shows each step, with a progress bar for each download. On a Mac, **Permissions** shows whether agents without isolation have Screen Recording and Accessibility, and names the app to add to each list: the one that started agentyard's Rex server. It asks from inside that server, so it shows what agents really get. See [[Other machines]] and [[Isolation]].

## Going to an agent (⌘L)

![The agent switcher](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/switcher.webp)

Running agents come first, then the ones that aren't, each in the sidebar's order. Type part of an agent's name, or of one of its windows, and press Enter: the best match comes first. Agents on other machines say which machine.

## Commands (⌘K)

![The command palette](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/palette.webp)

The actions for the agent on screen (a new shell, restart, stop, settings, remove), the pages, adding a project, an orchestrator or a machine, starting the resident agents, checking for updates, and **Stop agentyard…**.

## Stopping agentyard

Quitting the app leaves the agents and the daemon running. To stop everything on this computer, use **Stop agentyard…**: in the app menu on macOS (File on Linux and Windows), in the command palette, or in the daemon's menu at the bottom of the sidebar. Its dialog lists:

- the agents that will stop, with their VMs or sandboxes;
- the open tasks that fail back to their senders as "stopped by user";
- the agents on other machines, which keep running: their own daemons run them.

It then stops the agents, the daemon and agentyard's own Rex server, showing each step, and quits the app. It never stops a Rex server agentyard didn't start. Each agent's tabs come back at its next start. It's the same stop as `agentyard down`.

## Settings

![An agent's settings](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/settings.webp)

**Settings** (from **⋯** or ⌘K) edits the agent's entry in `mesh.yaml`. "Default" leaves a key unset, so the project's `.agentyard.yaml` or your mesh defaults apply. The tabs:

- **Agent:** the coding agent and model, the description other agents see, extra instructions, and how it takes work: resident or started when needed, an idle timeout, how it takes new tasks, and whether each needs your approval.
  The model starts at the coding agent's own default. Its last choice, **Choose another model…**, asks the coding agent on the agent's machine which models it can use with the login there, each time you choose it, so a login you've made since shows. OpenCode, Codex and agy answer with their own lists (agy needs you signed in); Claude Code offers its aliases (opus, sonnet, haiku). You can also type any model ID.
- **Isolation & login:** the sandbox, and how it logs in.
- **Access:** the hosts it may reach, the other projects it may read, ports, and **Folders**: folders of its machine it can use, each at a path you choose inside the sandbox, read-only unless you switch it to writable. It warns when a folder holds credentials (such as `~/.ssh`) or is writable. A change applies at its next start. **SSH** lets it use keys from your SSH agent for git over SSH, without copying them in: tick the keys and list the servers (see [[Logins and credentials]]).
- **Tools & MCP:** whether Claude asks before using a tool, the allowed tools, and MCP servers.
- **Advanced:** CPUs and memory, the toolchains and tool layers, and the template's setup commands.

Saving never restarts an agent. [[Projects and agents]] explains which changes need a restart, and the rare ones that replace the VM.

## Light and dark

The app follows your computer's light or dark appearance, and switches when it does. To choose one, open **Appearance** in the daemon status menu at the bottom of the sidebar, or ⌘K › **Theme: system**, **Theme: light** or **Theme: dark**. The choice is kept on this computer.

Terminals, the editor, the canvas and the window follow the theme, including terminals already open. Programs that ask the terminal for its colors, such as bat, delta and neovim, get the new ones too. If an agent's program draws dark bars that look wrong on light, **Dark terminal in light mode** (in the same menu, or ⌘K) keeps terminals dark.

On macOS the sidebar is frosted, like a native app's sidebar, in light or dark to match.

## Keyboard shortcuts (⌘/)

![The shortcuts sheet](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/shortcuts.webp)

The app takes these before the program in the terminal does.

| Keys (macOS) | Does |
|---|---|
| ⌘L | Go to an agent (type to find one of its windows too) |
| ⌘K | Commands: this agent's actions, the pages, add a project or machine |
| ⌘J | The next agent that needs you |
| ⌘↓, ⌘↑ | Next, previous agent |
| ⌘⌫ | Back to the agent or page you were on before, as it is now (it doesn't step between one agent's tabs: ⌘→ and ⌘← do) |
| ⌘B | Show or hide the sidebar |
| ⌘⇧A, ⌘⇧M, ⌘⇧E, ⌘⇧P, ⌘⇧H | Agents, Messages, Activity, Peers, Machines (press it again to go back to Agents) |
| ⌘1 … ⌘9 | A window of this agent, by its place |
| ⌘→, ⌘← | Next, previous tab: the agent, its canvas, its shells (in a text box, they stay its) |
| ⌘T | A new shell where the agent runs |
| ⌘W | Close the shell (the agent's own window stays) |
| ⌘F | Find in the window, its history too |
| ⌘-click | Open a link in your browser |
| Enter | On a stopped agent's page: start it |
| ⌘N | Add a project |
| Shift+Enter | A new line in Claude Code's prompt |
| ⌘/ | The list of shortcuts |

On Linux and Windows, **Ctrl+Shift+`** also goes back.
