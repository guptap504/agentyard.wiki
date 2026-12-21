## Where to look

- **Activity** in the app (⌘⇧E): every step of every start, and what went wrong.
- **An agent's error** says why, and usually what to run next.
- `agentyard status`: the daemon, the login's expiry, each agent and its inbox, disk space.
- `agentyard events`: live progress, step by step.
- `agentyard log -f`: the audit trail (also in `~/.agentyard/audit.db`).
- `~/.agentyard/agentyardd.log`: the daemon's log, as JSON Lines. `AGENTYARD_LOG_LEVEL=debug` adds template build output.

## An agent won't start

**It stopped at Claude Code's first-run screens.** The first time Claude Code runs on a machine it may ask for a theme, or to log in. Open the agent and answer them once.

**"Not logged in", or the login expired.** agentyard uses the login `claude` uses on that machine, and doesn't refresh it itself. Run `claude` once in a terminal on that machine. For another machine with no login of its own, see [[Logins and credentials]].

**Claude exits at once on a restart.** A restart continues the agent's last conversation (`claude --continue`). If Claude can't continue it and exits, agentyard starts the agent again with a new conversation, once, and says so in Activity. The old conversation stays in Claude's history (`claude --resume`). When a launch dies before it's ready, the error shows the last lines of its window.

**"Needs a sandbox".** Orchestrators, agy, `rex: vm` and ephemeral workers need a sandbox. If the agent has `isolation: none`, remove that, or pick `vm`, `gvisor` or `devcontainer`. If the machine has no sandbox, the Agents page shows the admin step that would give it one.

**It keeps saying it's out of disk space.** A start that can't succeed isn't retried in a loop: the agent shows `error` with the reason, and tasks for it wait. It tries again by itself every 15 s once there's room, or at once on `agentyard up`, `open` or `restart`. See [Disk space](#disk-space).

**"Belongs to another agentyard home".** Two homes on this machine have an agent of the same name, so their sandboxes share a name (`<name>-agent`), and only the first to start can run. `agentyard status` and the app warn about such names. Remove the agent in one home and add it again with another name.

**Something else failed** (smolvm busy, Rex unreachable, a VM that didn't boot). It's retried after 30 s, 1 min, 2 min, then every 5 min. **Restart** tries at once.

## An agent is "blocked"

A permission prompt, a question or a dialog is on its screen. agentyard never types into a dialog, so tasks for it wait. **⌘J** goes to it; answer it there.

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

## A tab I opened in Rex.app became a sandbox shell

That's on purpose: every tab in a project's session runs where the agent does, so what you see matches what it sees. For a shell on your computer, use `agentyard shell <project> --host`, or set `tabs: host` on the project in `mesh.yaml`.

## A variable from my shell or `.envrc` isn't in the agent

Each start reads the shell's environment in the agent's folder (see [[Projects and agents|Projects-and-agents#the-shells-environment]]), and Activity says how that went. Check:

- **The change is newer than the start.** Restart the agent: it's read at each start.
- **Activity says it started without it.** A startup file took more than 5 seconds, exited, or asked a question. Fix that, then restart.
- **It's an `.envrc` on your computer.** Run `direnv allow` in the folder: agentyard follows direnv's allow list.
- **The agent is sandboxed.** Your computer's startup files don't apply there: set things up in the sandbox's own shell (its `init`).
- **It's a Claude login variable** (`ANTHROPIC_API_KEY` and the like). agentyard keeps the login it chose: set `auth` in mesh.yaml instead.

## Icons show as boxes in the terminal

Nerd Font icons (nvim's file icons, prompts, powerline) need a Nerd Font installed on your computer, such as Symbols Nerd Font Mono. The app serves it to the terminal itself.

## `agentyard open` doesn't switch Rex.app

Turn on Rex.app › Settings › General › Remote Control, or press ⌘K S in Rex.app and pick the session.

## Screenshots or computer use don't work for an agent on a Mac

For an agent without isolation, add the app that started agentyard's daemon (usually the agentyard app) to Screen Recording and Accessibility, not Claude Code or Rex. **Machines › This computer › Permissions** names the app, says whether each list is on, and links to both.

If it's listed and switched on but still off, you've probably updated the app since: remove its entry with **−** in each list and add it again. See [[Isolation]].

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
