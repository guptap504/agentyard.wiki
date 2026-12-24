## Where to look

- **Activity** in the app (⌘⇧E): every step of every start, and what went wrong.
- **An agent's error** says why, and usually what to run next.
- `agentyard status`: the daemon, agentyard's Rex server, the logins reused, each agent and its inbox, disk space.
- `agentyard events`: live progress, step by step.
- `agentyard log -f`: the audit trail (also in `~/.agentyard/audit.db`).
- `~/.agentyard/agentyardd.log`: the daemon's log, as JSON Lines. `AGENTYARD_LOG_LEVEL=debug` adds template build output.

## An agent won't start

**It stopped at Claude Code's first-run screens.** The first time Claude Code runs on a machine it may ask for a theme, or to log in. Open the agent and answer them once.

**"Not logged in", or the login expired.** agentyard uses the login the agent's harness uses on that machine, and doesn't refresh it itself. Run the harness (`claude`, `codex`, `pi`…) once in a terminal on that machine. For another machine with no login of its own, see [[Logins and credentials]].

**The reused login isn't found, or isn't the one you expected.** The start's credentials step, in Activity and the CLI, says what happened. `agentyard status` has a `login:` line for each login it reuses.

- `reusing the host Claude login: its API key (ANTHROPIC_API_KEY in your login shell)`: it found a login, and says which kind and where. A harness takes its logins in its own order, so a key your login shell exports comes before Claude Code's sign-in, as it does for `claude` itself. Remove the variable from your shell, or set `auth` in mesh.yaml.
- `no <home>/.codex/auth.json (sign in with codex on this machine once)`, or the like: the harness has no login on this machine that agentyard can find. Log in with the harness once, and start the agent again. A login made after the agent's first start is picked up at its next start.
- `default: no fresh host Codex login, so sign in once in the agent's pane…` (agy, Codex, Copilot CLI, pi): the host had none when the agent started, so the agent signs in itself. Once it has, it keeps its own login. To reuse the host's login after all, log in on the host and set `auth: { codex: { mode: reuse } }`.
- `the host Claude Code uses Amazon Bedrock …` or `… can't be reused`: the harness has a login agentyard can't swap in (a cloud provider, a gateway, a token of the wrong kind). The message says what to use instead: an `api_key`, `mode: login`, or for Claude Code `isolation: none`.
- `no Claude login to reuse here … Claude asks you to log in once in its window`: an unisolated agent with nothing to reuse logs in in its own window.
- A key that a startup file in your **project folder** exports (an `.envrc`, say) isn't a login: logins are read from your login shell in your home folder, and on Windows from your user variables.

**Claude exits at once on a restart.** A restart continues the agent's last conversation (`claude --continue`). If Claude can't continue it and exits, agentyard starts the agent again with a new conversation, once, and says so in Activity. The old conversation stays in Claude's history (`claude --resume`). When a launch dies before it's ready, the error shows the last lines of its window.

**"Needs a sandbox".** Orchestrators, agy, `rex: vm` and ephemeral workers need a sandbox. If the agent has `isolation: none`, remove that, or pick `vm`, `gvisor` or `devcontainer`. If the machine has no sandbox, the Agents page shows the admin step that would give it one.

**It keeps saying it's out of disk space.** A start that can't succeed isn't retried in a loop: the agent shows `error` with the reason, and tasks for it wait. It tries again by itself every 15 s once there's room, or at once on `agentyard up`, `open` or `restart`. See [Disk space](#disk-space).

**"Belongs to another agentyard home".** A sandbox this home would use has the name of one another home made. Each home but the default one starts its sandboxes' names with its own prefix, so this happens only with sandboxes made by an agentyard before v0.6.1, which used no prefix. Run `agentyard clean` in the home the message names, or remove the agent there.

**Something else failed** (smolvm busy, Rex unreachable, a VM that didn't boot). It's retried after 30 s, 1 min, 2 min, then every 5 min. **Restart** tries at once.

## An agent is "blocked"

Its coding agent says it's waiting for you: a permission prompt, a question or a dialog. agentyard never types into one, so tasks for it wait. **⌘J** goes to it; answer it there.

## An agent shows idle, but its window asks something

agentyard takes an agent's state from the coding agent's own hooks and status, never from its screen. A coding agent that shows a screen without saying so (a sign-in, a trust question, an update notice) reads as idle, and a task sent to it then is typed into that screen. Answer the screen in its window, and send the task again if it went in there.

## gVisor doesn't start

On Ubuntu 24.04 and later, AppArmor restricts unprivileged user namespaces. Rootless gVisor needs them, so an admin installs a profile that allows them for agentyard's `runsc` only. Setup prints the exact command and never runs it.

If gVisor still doesn't start, setup now prints gVisor's own error. Before, it printed only `exit status 128`. Example:

    gVisor sandboxes: a rootless gVisor sandbox didn't start here: Error executing inside namespace: re-executing self: fork/exec /proc/self/exe: permission denied; an admin can fix it: sudo install -m 644 … && sudo apparmor_parser -r /etc/apparmor.d/agentyard-runsc

**Two profiles for one runsc.** AppArmor applies neither of two profiles that attach to the same program. One way this happens is a profile left behind by an older agentyard (or smolmesh) next to the current one. Setup reads `/etc/apparmor.d`, which every user can read, and looks for such a profile. If it finds one, its command removes that profile first:

    sudo apparmor_parser -R /etc/apparmor.d/smolmesh-runsc && sudo rm /etc/apparmor.d/smolmesh-runsc && sudo install -m 644 … && sudo apparmor_parser -r /etc/apparmor.d/agentyard-runsc

Then run `agentyard daemon restart`.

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

Nerd Font icons (nvim's file icons, prompts, powerline) need a Nerd Font installed on your computer, such as Symbols Nerd Font Mono. The app serves it to the terminal itself.

## Neovim says the terminal doesn't support kitty graphics

snacks.nvim decides by the terminal's name, and an agent window's terminal (Rex) calls itself `rex`, which snacks doesn't know. Every window sets `SNACKS_KITTY=1`, snacks' own switch for that, so its images use the kitty graphics protocol, which the app's terminal and kitty (`agentyard attach`) draw. Set `SNACKS_KITTY` yourself to override it. Other image plugins that pick a backend from `KITTY_WINDOW_ID` or `TERM` see `TERM_PROGRAM=rex`: tell them to use kitty's protocol.

## `agentyard open` doesn't show the session

`open` sets the session up and starts the agent, but no longer switches another app to it. Open the agent in the app, or run `agentyard attach <project>` in a terminal.

## agentyard's Rex server isn't answering

The daemon starts its own Rex server again by itself, and each agent's harness is relaunched to continue its conversation. Each agent's Activity says once that its Rex server isn't answering, and `agentyard status` says why on its `rex:` line. While it's down, agentyard checks for it at once, then quickly for a few seconds, then every 30 seconds, so a server that stays down costs one check every 30 seconds.

If it keeps failing, `agentyard down` and then `agentyard up` start it afresh. Its sessions are saved, and the agents' tabs come back.

## Screenshots or computer use don't work for an agent on a Mac

For an agent without isolation, add the app that started agentyard's Rex server to Screen Recording and Accessibility, not Claude Code or Rex. That's the app that started the daemon when the server first started: the agentyard app, or the terminal you ran `agentyard` from. **Machines › This computer › Permissions** names the app, says whether each list is on, and links to both. It asks from inside agentyard's Rex server, so it shows what agents really get. Rex's own privacy report names the `rex` program, which isn't who macOS asks.

The server keeps that app across daemon restarts. To change it, run `agentyard down`, then start agentyard from the app you want.

If it's listed and switched on but still off, you've probably updated the app since: remove its entry with **−** in each list and add it again. See [[Isolation]].

## The canvas is blank on Windows

In agentyard 0.5.6 and earlier, an agent's canvas tab stayed blank on Windows. Update the app: newer versions serve the canvas's frame on Windows too. If it's still blank, update the Microsoft Edge WebView2 Runtime (it usually updates itself): the fix needs version 1.0.2365.46 or later.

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

## The app won't update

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

Before a template build or a VM create, agentyard checks for room (about 3 × the template for a build, 1 GB for a create) and stops with a clear message if there isn't enough. `agentyard status` has a disk line, and warns under 5 GB free.

To free space:

```sh
agentyard clean                 # lists what nothing uses, with sizes; removes nothing
agentyard clean --yes           # removes it
agentyard clean --yes --seeds   # also smolvm's storage seeds of unused templates
agentyard remove <project> --purge   # a project you're done with: its VM and state too
```

`clean` never touches a running VM, a template something uses, or a VM it can't tie to this home.
