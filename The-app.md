A tour of the desktop app. On Linux and Windows, read **Ctrl+Shift** wherever this page says **⌘**, and **Ctrl+Shift** plus the key wherever it says **⌘⇧**. If you used 0.8.5 or earlier, see [[What's different from the old app|Whats-different-from-the-old-app]].

The agents in the pictures, and what they say, are made up.

## The layout

- **The sidebar** lists every agent, grouped by machine, with its state (idle, working, blocked, stopped…). **⌘B** hides or shows it. **+** adds a project; the icon next to it adds an orchestrator. When agents need you, a button at the top says how many, and goes to the next one. At the bottom: **Add a machine…** and the daemon's status, whose menu pauses delivery, restarts the daemon, checks for updates, changes the appearance and has **Stop agentyard…**. What needs your attention shows there too: an update, a file of agentyard's that can't be read, unsaved files. The first start's setup shows its steps there, with a progress bar for each download.
- **The top bar** has five buttons at the right, one per page: **Agents**, **Messages**, **Activity**, **Peers** and **Machines**.
- **An agent's page** is its terminals, as tabs.
- **The menu bar** is macOS's own on a Mac. On Linux and Windows it's hidden: **Alt** or **F10** shows it.
- **By keyboard alone:** a terminal and the editor keep Tab for themselves. **⌘⇧S** takes the keyboard to the sidebar's button, from where Tab goes through the sidebar and the header; the same key gives it back. It's also **Keyboard to the Sidebar and Header** in the Go menu, and in ⌘K.

**Closing the window** on a Mac leaves the app running: click its Dock icon to bring the window back, and hold it for a list of the agents. On Linux and Windows it quits the app. Quitting asks first when a file in the editor has unsaved changes. Agents keep running in every case. The app opens on the agent you left it on.

## Agents (⌘⇧A)

![Agents](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/home.webp)

Every agent, as a card per machine, with its description and state. **Start the always-on agents** starts the agents set to **Always on** (`lifecycle: resident`) that are down. When agents on this computer run without isolation, this page also shows the steps that would give them a sandbox.

## An agent's page

![An agent's terminal](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/agent-terminal.webp)

- The first tab is the **agent's own window**: Claude Code, running in the project's sandbox.
- **+** on the tab bar, or **⌘T**, opens a **shell in the same sandbox**, as the `agent` user in `/workspace`. **⌘W**, or a middle click on its tab, closes it. Drag a tab to move it. **⌘1–9** picks a tab; **⌘→** and **⌘←** step through them.
- Every tab is a terminal in the project's Rex session, on agentyard's own Rex server. Quitting the app closes nothing, and the tabs are where you left them when you open it again. You can also open the same session in a terminal such as kitty or Ghostty with `agentyard attach`.
- When the agent stops and starts again, its tabs come back as they were: the same order and names, the same tab in focus, each in its folder. A tab that ran a command comes back as a shell that says what ran there (see [[Projects and agents|Projects-and-agents#tabs-come-back]]).
- The two icons at the top right open its [[Canvas]] and [[Editor]]. The editor shows the project's files with an icon each, colours code, and has the project's git changes. **⋯** has them too, with **Restart**, **Stop**, **Settings**, **Sign in again…** and **Remove from agentyard…**.
- When you change an agent's settings while it runs, a note above the terminal says what changed and whether a restart applies it.
- **Before a start, the app may ask you something:** how to sign in, when its coding agent has no login here (see [[Logins and credentials|Logins-and-credentials#when-theres-no-login]]), or whether to allow what the project's `.agentyard.yaml` asks for (see [[What an agent can change]]).
- While an agent starts, its page shows each step. A download has a progress bar: with how much is done when its size is known, and moving without a percentage when it isn't (a VM image pull, a template build).
- **You can type before the window is ready.** It arrives once the window is there. If some keys may not have arrived, a line says so and offers **Type them again**. When the coding agent may be asking something as it opens (whether to trust the folder, say), keys from the first moment aren't sent, so they can't answer it by accident.
- **When the coding agent asks something as it starts** (a theme, whether it trusts the folder, Claude Code's question about auto mode), the agent shows **blocked** and counts among those that need you. Answer it in its window; tasks wait until you have. A menu you open yourself there, such as `/model`, isn't reported to you as blocked.
- **When a start can't go on, the page says why once, and what to do:**
  - *Its folder isn't there any more.* Choose **Choose where it is now…**, or put the folder back and it starts by itself.
  - *Not enough disk space.* It says how much is free and how much the start needs.
  - *A server couldn't be reached.* It names it, and tries again by itself.
  - *The coding agent ended by itself.* It was quit in its window, or crashed. Start it, and it goes on with its conversation.

**The terminal** is the same in every tab: 256 colours and true colour, a UTF-8 locale and your time zone. Icons from Nerd Fonts (nvim's file icons, prompts) draw if a Nerd Font is installed on the computer, such as Symbols Nerd Font Mono. It's built on Ghostty's terminal library, so it also has:

- **The kitty keyboard protocol.** Programs that ask for it (Claude Code, neovim, Helix) get keys such as Shift+Enter, Ctrl+I and Esc as themselves.
- **Images.** It draws images sent with the kitty graphics protocol (`kitten icat`, yazi, image previews), including its Unicode placeholders, which mdfried's headers and ratatui-image use. It doesn't draw sixel. Images come back with the tab after the app restarts. In a sandboxed agent's window, an image must be sent as data: one named by a file's path isn't opened, since that file would be your computer's.
- **Whole emoji, flags and Indic scripts**, and curly, coloured and double underlines.
- **Links.** **⌘-click** (Ctrl-click on Linux and Windows) opens a link in your browser: one a program marks as a link (OSC 8), or a plain web address. The app shows where it goes as you point at it. Only `http` and `https` links open.
- **Copy from programs.** A program's copy (OSC 52, as tmux, neovim and programs over ssh use) reaches your clipboard, but only from the tab on screen. No program can read your clipboard.
- **Find.** **⌘F** finds text in the tab and its history: Enter and Shift+Enter go to the next and previous match, Esc closes it.

Select text with the mouse and copy it with **⌘C**; **⌘A** selects the whole tab, history included. On Linux and Windows, **Ctrl+Shift+C** and **Ctrl+Shift+V** copy and paste. In a program that uses the mouse (Claude Code, `vim` with `mouse=a`), hold **Shift** to select.

## Messages (⌘⇧M)

![Messages](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/messages.webp)

- **The tasks** between agents, and yours to them, are in three parts: finished ones, open ones, and the ones waiting for you, the newest at the bottom. The search box at the top finds one by its text.
- **The box at the bottom** sends a task to any agent on this computer, as if a peer had sent it. A stopped agent starts for it. **⌘↵** (Ctrl+Enter) sends.
- **Click a task** to see the whole message and the reply: the answer, anything the agent did differently from what was asked, a breaking change if there was one, and the commit, files and tests.
- A task held for you has **Accept**, **Approve** or **Deny** (see [[Agents working together]]). You can approve one once its whole text shows, with any hidden characters written out.
- A task's menu pauses, resumes or kills its trace. **Cancel all** cancels every open task.
- **✕** removes a finished task; **Clear finished** removes them all.

## Activity (⌘⇧E)

![Activity](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/activity.webp)

What the daemon is doing (**Live**) and what happened (**Log**): starts and stops step by step, deliveries, replies, checkpoints, links made or taken back, and each settings change, with what changed. Filter it to one agent at the top right.

Notifications are only for what needs you: an error, an agent that failed or is blocked, a task waiting for you. They show at the bottom right of the window (**⌘⇧O** moves the keyboard to them), or as your system's notifications while another window is in front. Everything else is here.

## Peers (⌘⇧P)

![Peers](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/peers.webp)

One row per agent, with the agents it's linked to as chips: **⇄** both ways, **→** it sends tasks to, **←** it takes tasks from. **+ Link** links it with another agent, both ways. Click a chip to make the link one way, or to unlink. Changes are written to `mesh.yaml` and apply at once.

A link with an agent on another machine needs that machine's yes too. When it hasn't allowed the link yet, the row says so, shows the lines its `mesh.yaml` needs, and has a button that writes them there: **Allow it on …**. When the machine can't be asked just now, the row says that it isn't known.

## Machines (⌘⇧H)

![Machines](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/machines.webp)

This computer (its platform, its isolation, its agents) and the other machines you've added over ssh. Each other machine shows whether it's linked, whose logins its agents use, and its agents, with **Add a project**, **Isolation and login**, **Update** and **Remove**. **Isolation and login** also says which folder there is yours. **Remove** first says what it deletes there (see [[Other machines|Other-machines#removing-a-machine]]). Adding a machine shows each step, with a progress bar for each download. On a Mac, **Permissions** shows whether agents without isolation have Screen Recording and Accessibility, and names the app to add to each list: the one that started agentyard's Rex server. It asks from inside that server, so it shows what agents really get. See [[Other machines]] and [[Isolation]].

## Going to an agent (⌘L)

![The agent switcher](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/switcher.webp)

Running agents come first, then the ones that aren't, each in the sidebar's order. Type part of an agent's name, or of one of its windows, and press Enter: the best match comes first. Agents on other machines say which machine.

## Finding a file (⌘P)

With an agent on screen, **⌘P** (**Ctrl+Shift+G** on Linux and Windows) finds a file of its project by name and opens it in the [[Editor]], also for an agent on another machine. Type `name:12` to open it at line 12. The files are the ones git lists, so ignored ones aren't there.

## Finding a text in the files (⌘⇧F)

With an agent on screen, **⌘⇧F** (**Ctrl+Shift+R** on Linux and Windows) lists the lines of its project that have a text, as you type. ↑ and ↓ move, and Enter opens the file at that line with the match selected. It's also **Find in Files…** in the **Go** menu and in the commands.

- **What it finds:** plain text. Capitals count only when you type one. The buttons in the list make capitals always count (**Aa**, ⌥⌘C), find whole words only (**Word**, ⌥⌘W) or take a regular expression (**.\***, ⌥⌘R), in Go's syntax. On Linux and Windows they're Alt+C, Alt+W and Alt+R.
- **Where it looks:** in the files ⌘P lists, so not in ignored ones. Files over 12 MB, and those that aren't UTF-8 text, are left out. It shows 300 lines at most; type more to narrow them.
- **On another machine** the search runs there. A machine with 0.9.0 says to update it in Machines first.

## Commands (⌘K)

![The command palette](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/palette.webp)

The actions for the agent on screen (a new shell, restart, stop, settings, signing in again, remove), going to a file, the pages, adding a project, an orchestrator or a machine, starting the always-on agents, showing or hiding its canvas and editor, the theme, checking for updates, and **Stop agentyard…**. With an editor on screen, its commands are here too.

## The launcher (⌥⇧Space)

A small panel over whatever app you're in, to go to an agent or one of its windows: press **⌥⇧Space** (Alt+Shift+Space on Linux and Windows) and type. Change its keys or turn it off in **Settings › Launcher**. Some Linux desktops don't let an app have a shortcut everywhere.

## Stopping agentyard

Quitting the app leaves the agents and the daemon running. To stop everything on this computer, use **Stop agentyard…**: in the app menu on macOS (File on Linux and Windows: press Alt), in the command palette, or in the daemon's menu at the bottom of the sidebar. Its dialog lists:

- the agents that will stop, with their VMs or sandboxes;
- the open tasks that fail back to their senders as "stopped by user";
- the agents on other machines, which keep running: their own daemons run them.

It then stops the agents, the daemon and agentyard's own Rex server, showing each step, and quits the app. It never stops a Rex server agentyard didn't start. Each agent's tabs come back at its next start. It's the same stop as `agentyard down`.

**It stays stopped.** After either, nothing starts agentyard again by itself. If the app is open, or you open it later, it says **agentyard is stopped** and offers **Start agentyard**. (A daemon that crashed is another matter: the app starts it again.)

## The app's settings (⌘,)

- **Appearance:** see [below](#light-and-dark).
- **Keep this computer awake:** never, while agents are working, or whenever the app is open. A closed laptop lid still puts it to sleep.
- **Updates:** whether to check by itself, and whether to install without asking.
- **Launcher:** its shortcut.

## An agent's settings

![An agent's settings](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/settings.webp)

**Settings** (from **⋯** or ⌘K) edits the agent's entry in `mesh.yaml`. "Default" leaves a key unset, so the project's `.agentyard.yaml` or your mesh defaults apply. The tabs:

- **Agent:** the coding agent and model, the description other agents see, extra instructions, and how it takes work: always on (never stopped for being idle, and started by **Start the always-on agents**), on demand or a fresh VM for each task, an idle timeout, how it takes new tasks, and whether each needs your approval.
  The model starts at the coding agent's own default. **Ask it** asks the coding agent on the agent's machine which models it can use with its login; **Ask again** does it once more, after a new login say. OpenCode, Codex and agy answer with their own lists (agy needs you signed in); Claude Code offers its aliases (opus, sonnet, haiku). You can also type any model ID.
- **Isolation & login:** the sandbox, and how it logs in.
- **Access:** the hosts it may reach, the other projects it may read, ports, and **Folders**: folders of its machine it can use, each at a path you choose inside the sandbox, read-only unless you switch it to writable. It warns when a folder holds credentials (such as `~/.ssh`) or is writable. A change applies at its next start. **SSH** lets it use keys from your SSH agent for git over SSH, without copying them in: tick the keys and list the servers (see [[Logins and credentials]]).
- **Tools & MCP:** whether Claude asks before using a tool, the allowed tools, and MCP servers.
- **Advanced:** CPUs and memory, the toolchains and tool layers, and the template's setup commands.

**Removing an agent** (**⋯** › **Remove from agentyard…**) says which of its terminals close and what runs in them. It leaves the agent's sandbox, history and logins, unless you tick the box to delete them too; the box says how much space that frees. The project folder is never touched.

Saving never restarts an agent. [[Projects and agents]] explains which changes need a restart, and the rare ones that replace the VM.

## Light and dark

The app follows your computer's light or dark appearance, and switches when it does. To choose one, open **Settings** (⌘,), **Appearance** in the daemon's menu at the bottom of the sidebar, or ⌘K and type **Theme**. The choice is kept on this computer.

Terminals, the editor, the canvas and the window follow the theme, including terminals already open. The editor has its own colours for code, in light and in dark. Programs that ask the terminal for its colors, such as bat, delta and neovim, get the new ones too. If an agent's program draws dark bars that look wrong on light, **Dark terminal in light mode** (in the same places) keeps terminals dark.

On macOS the sidebar is frosted, like a native app's sidebar, in light or dark to match.

## Keyboard shortcuts (⌘/)

![The shortcuts sheet](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/shortcuts.webp)

The app takes these before the program in the terminal does.

| Keys (macOS) | Does |
|---|---|
| ⌘L | Go to an agent (type to find one of its windows too) |
| ⌘P | Find a file of this agent's project by its name (Ctrl+Shift+G on Linux and Windows) |
| ⌘⇧F | Find a text in this agent's project's files (Ctrl+Shift+R on Linux and Windows) |
| ⌘K | Commands: this agent's actions, the pages, add a project or machine |
| ⌘J | The next agent that needs you |
| ⌘, | The app's settings |
| ⌘⇧O | The notifications in the window's corner: again for the one before, Tab for their buttons, Esc closes one |
| ⌘⇧S | The keyboard to the sidebar and the header, from a terminal or the editor (which keep Tab for themselves): Tab and Shift+Tab go through the buttons, and the key again goes back. It doesn't save: that's ⌘S |
| ⌘↓, ⌘↑ | Next, previous agent |
| ⌘⌫ | Back to the agent or page you were on before, as it is now (it doesn't step between one agent's tabs: ⌘→ and ⌘← do) |
| ⌘B | Show or hide the sidebar |
| ⌘⇧A, ⌘⇧M, ⌘⇧E, ⌘⇧P, ⌘⇧H | Agents, Messages, Activity, Peers, Machines (press it again to go back to Agents) |
| ⌘1 … ⌘9 | A window of this agent, by its place |
| ⌘→, ⌘← | Next, previous tab: the agent, its canvas and editor, its shells (in a text box, they stay its) |
| ⌘T | A new shell where the agent runs |
| ⌘W | Close the shell, the canvas (its drawing stays) or the editor's file (the agent's own window stays) |
| ⌘F | Find in the window, its history too |
| ⌘+, ⌘-, ⌘0 | Text larger, smaller, the usual size, in terminals, the editor and changes (Ctrl+Shift+=, Ctrl+Shift+-, Ctrl+Shift+0 on Linux and Windows). On the canvas they zoom the drawing |
| ⌘-click | Open a link in your browser |
| Enter | On a stopped agent's page: start it |
| ⌘N | Add a project |
| Shift+Enter | A new line in the coding agent's prompt |
| ⌘/ | The list of shortcuts |

On Linux and Windows, **Ctrl+Shift+`** goes back; so does **Ctrl+Shift+Backspace**, where the desktop doesn't take it.

## When a part of the app breaks

A bug in one page stays there: it says so, with **Try again** and **Copy details** for a report, and the rest of the app goes on. Your agents don't run in the app, so they aren't affected.
