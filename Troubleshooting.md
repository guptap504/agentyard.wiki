## Where to look

- **Activity** in the app (⌘⇧E): every step of every start, and what went wrong.
- **An agent's error** says why, and usually what to run next.
- `agentyard status`: the daemon, agentyard's Rex server, the logins reused, each agent and its inbox, disk space.
- `agentyard events`: live progress, step by step.
- `agentyard log -f`: the audit trail (also in `~/.agentyard/audit.db`).
- `~/.agentyard/agentyardd.log`: the daemon's log, as JSON Lines. `AGENTYARD_LOG_LEVEL=debug` adds template build output.

## An agent won't start

**It waits for a login.** The agent's harness (Claude Code, Codex and so on) has no login on that machine that agentyard can reuse, or its login expired or was refused. The start says every place it looked in. Sign in from the dialog, or run the command it shows in a terminal on that machine: the agent starts by itself once the login is there. See [[Logins and credentials|Logins-and-credentials#when-theres-no-login]].

**It's blocked as it starts.** The coding agent asks something in its window before it's up: the first time Claude Code runs on a machine it may ask for a theme, whether it trusts the folder, or whether auto mode should be its default. The agent shows **blocked**. Open it and answer; tasks wait until you have.

**The reused login isn't found, or isn't the one you expected.** The start's credentials step, in Activity and the CLI, says what happened. `agentyard status` has a `login:` line for each login it reuses.

- `reusing the host Claude login: its API key (ANTHROPIC_API_KEY in your login shell)`: it found a login, and says which kind and where. A harness takes its logins in its own order, so a key your login shell exports comes before Claude Code's sign-in, as it does for `claude` itself. Remove the variable from your shell, or set `auth` in mesh.yaml.
- `No Codex login was found on this Mac`, or the like, with the places it looked in: the harness has no login there. If you know you're signed in, compare those places with where your harness keeps its login: a variable such as `CODEX_HOME` set only in one terminal isn't seen. **Look again** checks at once.
- An agent that signed in in its own window keeps that login. To reuse the machine's login after all, sign in on the machine and set `auth: { codex: { mode: reuse } }`.
- `the host Claude Code uses Amazon Bedrock …` or `… can't be reused`: the harness has a login agentyard can't swap in (a cloud provider, a gateway, a token of the wrong kind). The message says what to use instead: an `api_key`, `mode: login`, or for Claude Code `isolation: none`.
- A key that a startup file in your **project folder** exports (an `.envrc`, say) isn't a login: logins are read from your login shell in your home folder, and on Windows from your user variables (one you set with `setx` is seen without restarting anything).

**Claude exits at once on a restart.** A restart continues the agent's last conversation (`claude --continue`). If Claude can't continue it and exits, agentyard starts the agent again with a new conversation, once, and says so in Activity. The old conversation stays in Claude's history (`claude --resume`). When a launch dies before it's ready, the error shows the last lines of its window.

**"Needs a sandbox".** Orchestrators, agy, `rex: vm` and ephemeral workers need a sandbox. If the agent has `isolation: none`, remove that, or pick `vm`, `gvisor` or `devcontainer`. If the machine has no sandbox, the Agents page shows the admin step that would give it one.

**It keeps saying it's out of disk space.** A start that can't succeed isn't retried in a loop: the agent shows `error` with the reason, and tasks for it wait. It tries again by itself every 15 s once there's room, or at once on `agentyard up`, `open` or `restart`. See [Disk space](#disk-space).

**"Belongs to another agentyard home".** A sandbox this home would use has the name of one another home made. Each home but the default one starts its sandboxes' names with its own prefix, so this happens only with sandboxes made by an agentyard before v0.6.1, which used no prefix. Run `agentyard clean` in the home the message names, or remove the agent there.

**Something else failed** (smolvm busy, Rex unreachable, a VM that didn't boot). It's retried after 30 s, 1 min, 2 min, then every 5 min. **Restart** tries at once.

**It started without what the project's `.agentyard.yaml` asks for.** That waits for your yes: **Review…** on the agent's page, or `agentyard approve <project>`. See [[What an agent can change]].

**"Free usage limit reached" in OpenCode.** That's OpenCode's own limit on its free models. See [[OpenCode|OpenCode#free-models]].

## An agent is "blocked"

Its coding agent says it's waiting for you: a permission prompt, a question or a dialog. agentyard never types into one, so tasks for it wait. **⌘J** goes to it; answer it there.

## An agent shows idle, but its window asks something

agentyard takes an agent's state from the coding agent's own hooks and status, never from its screen. A question the coding agent reports shows as blocked, at its start too. One it shows without saying so (an update notice in the middle of work, say) reads as idle, and a task sent to it then is typed into that screen. Answer the screen in its window, and send the task again if it went in there.

A menu you open yourself in its window (`/model`, `/permissions`, `/resume`) doesn't show as blocked. Close it when you're done: a task that arrives while it's open may be typed into the menu, and fail.

## gVisor doesn't start

On Ubuntu 24.04 and later, AppArmor restricts unprivileged user namespaces. Rootless gVisor needs them, so an admin installs a profile that allows them for agentyard's `runsc` only. Setup prints the exact command and never runs it.

If gVisor still doesn't start, setup now prints gVisor's own error. Before, it printed only `exit status 128`. Example:

    gVisor sandboxes: a rootless gVisor sandbox didn't start here: Error executing inside namespace: re-executing self: fork/exec /proc/self/exe: permission denied; an admin can fix it: sudo install -m 644 … && sudo apparmor_parser -r /etc/apparmor.d/agentyard-runsc

**Two profiles for one runsc.** AppArmor applies neither of two profiles that attach to the same program. One way this happens is a profile left behind by an older agentyard (or smolmesh) next to the current one. Setup reads `/etc/apparmor.d`, which every user can read, and looks for such a profile. If it finds one, its command removes that profile first:

    sudo apparmor_parser -R /etc/apparmor.d/smolmesh-runsc && sudo rm /etc/apparmor.d/smolmesh-runsc && sudo install -m 644 … && sudo apparmor_parser -r /etc/apparmor.d/agentyard-runsc

Then run `agentyard daemon restart`.

## A start says there's too little memory for a microVM

Building a template needs a microVM of its own. Before it starts one, agentyard checks that the memory is there, and says how much is free when it isn't. Stop something on that machine, or choose another isolation in the agent's settings. The agent starts by itself once there's room.

Where agentyard runs under a memory limit (in a container, or a systemd slice), the limit is what counts, and the message says so. Memory that only holds files read lately counts as free.

## Linux still says the account isn't in the `kvm` group

A group you join applies to logins made after it. The app says so: log out of the machine everywhere (ssh sessions too), or restart it, and log in again. Then press **Check again**, or run `agentyard setup`.

## A task doesn't arrive

- Is the receiving agent **linked** to the sender? Check **Peers**.
- Is it **working** or **blocked**? A task waits for the agent's next stable idle.
- Are you at its terminal? Its `inbound` policy may be asking you: look in **Messages** for **Accept**.
- Does it need **approval** (`approval_required`)? **Approve** it in Messages.
- Is delivery **paused**? `agentyard resume`.

## A tab I opened with a Rex client became a sandbox shell

That's on purpose: every tab in a project's session runs where the agent does, so what you see matches what it sees. For a shell on your computer, use `agentyard shell <project> --host`, or set `tabs: host` on the project in `mesh.yaml`.

## A variable from my shell or `.envrc` isn't in the agent

Each start reads the shell's environment in the agent's folder (see [[Projects and agents|Projects-and-agents#the-shells-environment]]), and Activity says how that went. Check:

- **The change is newer than the start.** Restart the agent: it's read at each start.
- **Activity says it started without it.** A startup file took more than 5 seconds, exited, or asked a question. Fix that, then restart.
- **It's an `.envrc` on your computer.** Run `direnv allow` in the folder: agentyard follows direnv's allow list.
- **The agent is sandboxed.** Your computer's startup files don't apply there: set things up in the sandbox's own shell (its `init`).
- **It's a login variable** (`ANTHROPIC_API_KEY`, `GH_TOKEN` and the like). It never reaches the agent as itself. agentyard keeps the login it chose, read from your login shell in your home folder: set `auth` in mesh.yaml to pick another.

## Icons show as boxes in the terminal

Nerd Font icons (nvim's file icons, prompts, powerline) need a Nerd Font installed on your computer, such as Symbols Nerd Font Mono. The app finds it and uses it for those characters.

## Neovim says the terminal doesn't support kitty graphics

snacks.nvim decides by the terminal's name, and an agent window's terminal (Rex) calls itself `rex`, which snacks doesn't know. Every window sets `SNACKS_KITTY=1`, snacks' own switch for that, so its images use the kitty graphics protocol, which the app's terminal and kitty (`agentyard attach`) draw. Set `SNACKS_KITTY` yourself to override it. Other image plugins that pick a backend from `KITTY_WINDOW_ID` or `TERM` see `TERM_PROGRAM=rex`: tell them to use kitty's protocol.

## An agent still reaches a host I took off with `egress_remove`

`egress_remove` takes hosts out of the agent's `egress`. It doesn't take out what the agent can't do without: the hosts its coding agent itself needs, and the servers its SSH keys are for. `agentyard spec <project>` and the agent's settings in the app warn when an entry has no effect, and say why. See [[Configuration]].

## agentyard doesn't start again after I stopped it

That's on purpose: after `agentyard down`, or **Stop agentyard…**, it stays stopped until you start it. Press **Start agentyard** in the app, or run `agentyard up`. A machine you stopped over ssh isn't started by the link from this one either: run `agentyard up` there.

## `agentyard open` doesn't show the session

`open` sets the session up and starts the agent, but no longer switches another app to it. Open the agent in the app, or run `agentyard attach <project>` in a terminal.

## agentyard's Rex server isn't answering

The daemon starts its own Rex server again by itself, and each agent's harness is relaunched to continue its conversation. Each agent's Activity says once that its Rex server isn't answering, and `agentyard status` says why on its `rex:` line. While it's down, agentyard checks for it at once, then quickly for a few seconds, then every 30 seconds, so a server that stays down costs one check every 30 seconds.

If it keeps failing, `agentyard down` and then `agentyard up` start it afresh. Its sessions are saved, and the agents' tabs come back.

## Screenshots or computer use don't work for an agent on a Mac

For an agent without isolation, add the app that started agentyard's Rex server to Screen Recording and Accessibility, not Claude Code or Rex. That's the app that started the daemon when the server first started: the agentyard app, or the terminal you ran `agentyard` from. **Machines › This computer › Permissions** names the app, says whether each list is on, and links to both. It asks from inside agentyard's Rex server, so it shows what agents really get. Rex's own privacy report names the `rex` program, which isn't who macOS asks.

The server keeps that app across daemon restarts. To change it, run `agentyard down`, then start agentyard from the app you want.

If it's listed and switched on but still off, you've probably updated the app since: remove its entry with **−** in each list and add it again. See [[Isolation]].

## The canvas doesn't show

**It says it needs a web view.** Install what it names: WebKitGTK 6.0 on Linux (`sudo apt install libwebkitgtk-6.0-4` on Debian and Ubuntu), or Microsoft's WebView2 Runtime on Windows (`winget install Microsoft.EdgeWebView2Runtime`). Then quit the app and open it again. Agents keep running.

**It stopped, or stays blank.** Press **Open it again**, or close the tab (⌘W) and open it from the agent's **⋯** menu. The drawing is safe in its file.

## Windows keep popping up on Windows

agentyard starts the programs it runs without a window: rex, smolvm, PowerShell, git and wsl run hidden. What needs you, such as `agentyard attach` or a harness's sign-in, runs in the terminal you started it from. Older versions opened a console window for many of these, and while their Rex server was down they tried again every 2 seconds, each time with a new window.

If windows keep appearing after you uninstalled or upgraded an older agentyard, its programs are still running. Stop them from PowerShell:

```powershell
Get-Process agentyard*, smolvm*, rex* -ErrorAction SilentlyContinue | Stop-Process -Force
```

This ends **every** Rex session on that computer, your own too, and every smolvm VM, not only agentyard's. The current uninstaller stops agentyard by itself first, and only its own programs (see [[Install|Install#uninstalling]]).

## Git in a VM agent on Windows says an object is corrupt

On a Windows PC, git in a microVM agent sometimes can't read back an object it has just written to your folder ("loose object … is corrupt", or "invalid object … Error building trees"). It's a smolvm 1.42 problem with Windows folders; nothing is lost on your disk. Run the commit again, or commit from Windows. Ephemeral workers don't hit it: their VM works on its own disk's copy of the clone, and only the result comes back.

## Another machine won't link

- ssh must log in without a password prompt: try `ssh <host> true` in a terminal.
- **Machines** shows the ssh error for a machine that isn't linked.
- A machine with an older agentyard says so: **Update** it.
- A Windows PC answers in plain words: when a program is missing there, the message names it.
- After `agentyard down` on that machine, a link doesn't start it again. Start it there.

## A machine I want to remove can't be reached

**Remove** offers **Try to reach it again** and **Remove here only**. The second takes it off this computer (`agentyard host remove <name> --here`); your folder on it stays, with your agents and the copies of your logins. Run the command it shows on that machine when you can. If you can't any more, replace the API keys it had at their providers.

## An agent on another machine says its login ended

It uses this computer's login. Sign in again on this computer, not in the agent's window, even when the coding agent's own message there says so. The agent has the new login within a minute; then ask it again.

## A project's folder was moved or renamed

The agent's page says that the folder isn't there any more. **Choose where it is now…** points the agent to the new place; putting the folder back works too. For a project on another machine, put it back there, or change its `path:` in the `mesh.yaml` there.

## A start says it couldn't reach a server

The first start in a sandbox, and the first start of a coding agent, download what they need. The message names the server. Check the network, a VPN or a firewall; agentyard tries again by itself.

## A coding agent ended by itself

It was quit in its window (`/exit`), or it crashed. **Start** it: it goes on with its conversation. If it ends each time, its page shows its last words.

## The app doesn't open on Linux

If it says it needs GTK 4.14 or later, install GTK 4 from your distribution (`sudo apt install libgtk-4-1`, `sudo dnf install gtk4`). A distribution whose GTK is older can't run the app. The command line and the daemon don't need GTK, so agents run there, and you can reach them from an app on another machine.

## The app won't update

**From 0.8.5 or earlier**, install the new version once by hand: see [[Install|Install#from-085-or-earlier]].

On macOS, move `agentyard.app` out of Downloads (to Applications) first: macOS runs a downloaded app from a read-only copy. A build from source doesn't update itself.

## Disk space

What agentyard keeps, roughly:

| What | Where | Size |
|---|---|---|
| A template (one per toolchain, shared) | `~/.agentyard/templates/` | about 0.3 GB |
| Its storage seed (macOS) | `~/Library/Caches/smolvm/vms/_pack-storage-seeds/` | 0.6 to 0.9 GB |
| An agent's VM | smolvm's cache, `vms/<hash>/` | about 0.6 GB, growing with what the agent installs |
| Tool layers (Go, Node, Python, Claude Code…) | `~/.agentyard/layers/` | shared by all agents |
| An agent's state (logins, history) | `~/.agentyard/state/<project>/` | MBs |

On a machine you added, `~/.agentyard/` is your own folder there, `~/.agentyard-<id>/`. Removing the machine deletes it.

Before a template build, a VM create or installing a coding agent, agentyard checks for room (about 3 × the template for a build, 1 GB for a create). If there isn't enough, the agent's page says how much is free and how much it needs. `agentyard status` has a disk line, and warns under 5 GB free.

To free space:

```sh
agentyard clean                 # lists what nothing uses, with sizes; removes nothing
agentyard clean --yes           # removes it
agentyard clean --yes --seeds   # also smolvm's storage seeds of unused templates
agentyard remove <project> --purge   # a project you're done with: its VM and state too
```

`clean` never touches a running VM, a template something uses, or a VM it can't tie to this home.
