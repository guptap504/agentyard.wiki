Each agent runs in a sandbox, chosen per agent. By default it gets the best this machine can run. Everything is set up as your user: agentyard never runs anything as root.

## The options

| | What it is | Strength | Where it runs |
|---|---|---|---|
| **MicroVM** (`vm`) | A smolvm Linux VM of its own: its own kernel, only its project and the folders you share, a network that reaches only its allowlist | The strongest | macOS on Apple silicon; Linux with a `/dev/kvm` you can open; Windows x86-64 with the Windows Hypervisor Platform and Developer Mode |
| **gVisor** (`gvisor`) | A rootless gVisor sandbox: its own kernel in user space answers the agent's system calls | Strong | Linux, when there's no usable hypervisor (most cloud VMs) |
| **Dev container** (`devcontainer`) | A Docker or Podman container, from a `devcontainer.json` agentyard writes itself | Shares the kernel | Anywhere with Docker or Podman; never the default |
| **None** (`none`) | Your own Claude Code in the project folder, as you | No isolation | Anywhere |

![Choosing isolation when adding a project](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/isolation.webp)

In the app, the choice is a set of cards (Add a project › Isolation & login, and the same tab in Settings). Each card says what the option gives, and when one isn't available, why, and what would make it so. In `mesh.yaml` it's `isolation:` on the agent's entry; unset means the best the machine has. `isolation: vm` refuses to start on a machine without microVMs rather than fall back. A repo's `.agentyard.yaml` can't set it.

## What every sandbox shares

- **Folders:** the project at `/workspace`, read-write. Other projects only when the agent `reads` them, read-only.
- **The network:** only the hosts on the agent's egress allowlist. Everything else is refused, and the refusals are logged.
- **Credentials:** the agent only ever holds a placeholder. The real token is put in on its way out to the API (see [[Logins and credentials]]).
- **Your git identity, the time zone, the env and ports** you forward.

## MicroVMs

The default on a Mac with Apple silicon, and on Linux with `/dev/kvm`. Each agent's VM is about 0.6 GB on disk, growing with what the agent installs; agents with the same toolchain share a template. A shell you open (⌘T) is a login shell in the VM, as the `agent` user, in `/workspace`.

**Linux, no access to `/dev/kvm`?** The app shows the admin step, for example `sudo usermod -aG kvm $USER`, with a **Copy** button. Run it, log out and back in, then press **Check again**. If the account is in the group but logged in before it joined, the app says that instead of the command: log out of the machine everywhere, or restart it, and log in again.

**Windows, no microVMs?** smolvm needs the Windows Hypervisor Platform, and Developer Mode for the Linux files it unpacks, links and all. The app shows one command for both. Run it in a Command Prompt opened with **Run as administrator**, restart Windows, then press **Check again**.

## gVisor

The default on Linux without a usable hypervisor. Setup installs gVisor into `~/.agentyard/runtime/gvisor` (about 77 MB) and checks that a rootless sandbox starts. No Docker, no daemon, no root.

- The sandbox has no network of its own, only `lo`: egress goes through agentyard's relay, with the same allowlist and credential swap as a VM.
- The agent is the sandbox's root, mapped to your account, so the files it writes are yours.
- Anything outside the shared folders (packages it installs, `/tmp`) is lost when it stops. Builds are slower than in a VM.
- CPU and memory limits aren't enforced (a rootless sandbox gets no cgroup of its own); the settings say so.
- Not available: `rex: vm`, ephemeral workers.

**Ubuntu 24.04 and later** block the user namespaces gVisor needs. Setup writes an AppArmor profile for it and shows the one admin command that installs it. Until then, agents run without isolation.

### Every harness in gVisor

Every harness runs in a rootless gVisor sandbox (`isolation: gvisor`). Each was tested live on x86_64 Linux (Ubuntu 24.04, with agentyard's AppArmor profile), against a mock model inside the sandbox and with fake keys only.

| Check | Claude | agy | Codex | opencode | pi |
|---|---|---|---|---|---|
| start → idle and ready | pass | pass | pass | pass (after the relay fix) | pass (after the relay fix) |
| typed prompt → working → idle | pass | pass | pass | pass | pass |
| a peer's task, answered with `a2a_reply` | pass | pass | pass | pass | pass |
| an MCP call reaching agentyard (`a2a_list_peers`) | pass | pass | pass | pass | pass |
| a long `wait=true` `a2a_send_task` | 82 s | 200 s+ (a background task; the result starts a new turn) | 367 s (past Codex's 300 s) | 171 s (past 2 min) | 83 s (past pi's 60 s) |
| the brief in the model's requests | pass | pass | pass (with the first prompt) | pass | pass (and the instructions) |
| only the placeholder in the auth header | pass | pass | pass | pass | pass |
| egress: a host not allowed is refused; the provider's API host goes through | pass | pass | pass | pass | pass |

With no proxy, a sandbox can't resolve any host: it has only loopback.

The first template build (Debian, about 3 minutes on a 2-CPU machine) is shared by every harness. Each harness is a layer on top of it, so later starts take a few seconds.

#### Fixed along the way

Running `agentyard status`, `clean` or `build` while gVisor or dev container agents ran used to cut those agents off from the daemon. The command started a second relay into each sandbox, and when that relay ended it removed the agent socket. Hooks and MCP then failed: an opencode or pi agent never came up, and a task typed into Claude was never confirmed. Now only the daemon starts relays.

## Dev containers

You don't need a `devcontainer.json`: agentyard writes one from the agent's settings into `~/.agentyard/containers/<agent>/`, where the agent can't change it, and runs it with the devcontainer CLI (setup installs a pinned copy, and Node if yours is older than 22.12).

- The container has no network (`--network=none`), no capabilities and `no-new-privileges`. Egress goes through agentyard's proxy, with the allowlist and the credential swap; tools must honour `HTTPS_PROXY`.
- On a Mac the engine runs in its own Linux VM (OrbStack, Docker Desktop…), so an escape lands in that VM. With rootful Docker on Linux, an escape is root on that machine, and the app says so.
- **Rootless Docker on Linux works, with a warning.** The agent's uid inside is a subordinate uid outside, so agentyard shares the folders with it through ACLs and gives its files back to you when it stops. Rootless Podman maps the agent to your own account and avoids this.
- Not available: `rex: vm`, ephemeral workers, and `auth: login`.

## No isolation

When the machine has no sandbox, or you pick `isolation: none`, the agent's harness runs on this machine as you, started in its project folder in the project's Rex session. It can read and change everything your account can, so:

- the harness asks before each tool use, unless the agent's spec sets `permissions: skip`;
- every start, the add dialog and the Agents page say that it isn't isolated, and why;
- where an admin step would give it a sandbox, the Agents page shows that step.

Even unisolated, an agent's harness runs with its own config folder and a placeholder, and agentyard's swap proxy puts the real token in on its way to the provider. Claude Code is the exception: unisolated, it's your own Claude Code, and uses its own sign-in when it has one (see [[Logins and credentials]]). An agent's Claude Code doesn't make itself the program that opens `claude-cli://` links, though: that stays with the Claude Code you start yourself.

Not available without a sandbox: `rex: vm`, orchestrators and ephemeral workers.

### On a Mac: screenshots and computer use

An unisolated agent that takes screenshots or uses computer use needs **Screen Recording** and **Accessibility** (called Device Control and Data Access on newer macOS). macOS gives these to the app responsible for a process, and a process inherits its starter's. Agents run in agentyard's Rex server, so the app that started that server answers for every agent in it and everything they run. That's the app that started the daemon when the server first started: the agentyard app, or your terminal app (kitty, say) after an `agentyard` command there. Claude Code and Rex don't need adding.

The server keeps that app across daemon restarts. To change it, run `agentyard down`, then start agentyard from the app you want.

macOS never asks for these two on its own, so add that app to both lists yourself. **Machines › This computer › Permissions** names the app and shows whether each list is on. It asks from inside agentyard's Rex server, so it shows what agents really get. It has **Show in Finder**, **Copy path**, a link to each list in System Settings, and **Check again**. In each list, click **+**, choose the app, and switch it on. A program that's already running may need a restart to get them.

The agentyard app isn't signed with an Apple Developer ID yet, so macOS takes each update for a new app: its entry stays in the list, even switched on, but no longer counts. After an update, select agentyard in each list, remove it with **−**, and add it again. **Permissions** warns when this applies.

A Rex server started by a daemon with no app above it (by launchd, or over ssh) has no app for macOS to judge it by, so its agents can't have these. Run `agentyard down`, then start agentyard from the agentyard app, or with `agentyard up` in a terminal app.

Rex's own privacy report names the `rex` program. That isn't who macOS asks: go by **Permissions**.

## Checking a machine

```sh
agentyard setup --check     # what this machine has, and what it would use; changes nothing
agentyard setup             # set up now, e.g. after an admin step
agentyard daemon restart    # switch to what's now available (agents keep running)
```
