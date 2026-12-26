What works, what's tested where, and what isn't built yet. The [releases](https://github.com/guptap504/agentyard/releases) list what changed in each version.

## Works now

- **Agents:** Claude Code, agy, Codex, Copilot CLI, OpenCode and pi (see [[Harnesses]]). A project agent per folder, orchestrators, and ephemeral workers that take one task each in a fresh copy of the project.
- **Sandboxes:** smolvm microVMs (macOS, Linux with KVM, Windows with the Hypervisor Platform), rootless gVisor (Linux), dev containers (Docker or Podman), or none. See [[Isolation]].
- **Logins:** any login each harness has on the machine (a sign-in or an API key, for any provider it supports), reused and kept fresh, with a placeholder in the sandbox and the real token swapped in on its way to the provider; the harness's own sign-in, offered before a start when there's none; and on servers, the logins of the computer you work on, for all six harnesses. See [[Logins and credentials]].
- **Agents working together:** links, tasks and replies, the delivery rules (when a task is typed in, held or queued), approvals, checkpoints and rollback, traces, guardrails and emergency stops, all persisted, so a daemon restart loses no task. See [[Agents working together]].
- **Other machines** over ssh, set up as your user in a folder of your own, with their agents in the same app. See [[Other machines]].
- **The desktop app** for macOS, Linux and Windows, drawn natively, with signed self-updates. See [[The app]].
- **The command line:** everything the app does, with output you can pipe. See [[Command line]].
- **For other programs:** the agentyard skill and MCP server for your own coding agents, and an A2A 1.0 HTTP endpoint. See [[A2A endpoint]].
- **Progress:** every start shows its steps (spec, template, credentials, sandbox, config, Rex, harness, ready) in the app, in the CLI and in the daemon's log.

**agentyard never stops an agent on its own.** Stopping the daemon leaves every agent running, and the next daemon adopts them. Only a stop, `agentyard down`, closing the agent's window or `/exit` in it ends one.

## Tested live

Build, start, the isolation and key-swap checks, ports, a daemon restart, stop and up, `remove --purge` and `clean`:

| | smolvm microVM | gVisor | Dev container | None |
|---|---|---|---|---|
| macOS (Apple silicon) | ✓ | not on macOS | ✓ OrbStack | unit tests only |
| Linux x86-64 (Ubuntu 24.04, KVM) | ✓ | ✓ with the AppArmor profile | ✓ rootful Docker; ✓ rootless Docker, with a warning | ✓ |
| Linux arm64 (Ubuntu 26.04, no KVM) | no hypervisor | ✓ the default | no engine there | ✓ |
| Linux x86-64 cloud VM (no KVM until the `kvm` group) | ✓ after the admin step, then the default | admin step shown | ✓ rootless Docker | ✓ before the admin step |
| Windows 11 (x86-64) | ✓ | not on Windows | not on Windows | ✓ |

Checked on a Windows 11 VM with no sandbox: installing per user, an unisolated agent and its tabs across stops, the canvas, **Stop agentyard…**, and the uninstaller's stop and data removal, with no console windows. Built for Windows but not yet checked on a Windows machine: reading logins from the Credential Manager.

The table is from earlier versions. **With the new app,** all six harnesses were tried by clicks on real machines, mostly with made-up logins and stand-ins for the providers:

| | microVM | gVisor | None |
|---|---|---|---|
| macOS (Apple silicon) | ✓ (Codex with a made-up login: up to its sign-in) | not on macOS | ✓ |
| Linux x86-64 | ✓ | ✓ (Codex: up to its sign-in) | ✓ |
| Windows 11 (x86-64) | not tried again | not on Windows | ✓ |
| A Linux server added over ssh, with this computer's logins | ✓ (on a second, small server: Claude Code only) | not tried | ✓ |
| A Windows PC added over ssh | not tried | not on Windows | ✓ Claude Code, once |

The tests drive the real app on a desktop that draws no window. On a real screen it was used by hand on macOS, and tried with its real windows on Windows. On Windows the last full round ran a day before the release: the last fixes to the keyboard and to narrow windows, and the new key ⌘⇧S (Ctrl+Shift+S), weren't tried there by clicks, nor the key on Linux.

With real logins: Claude Code, agy, Codex and Copilot CLI answered on macOS, without isolation and in a microVM, and OpenCode with a paid model. On two Linux servers, with this computer's logins, Claude Code, agy, Codex, Copilot CLI and OpenCode (a paid model) answered. pi wasn't tried with a real login.

These haven't been tried with this version, or not at all:

- **Sandboxes:** microVMs on Windows; dev containers anywhere; gVisor on a machine added over ssh.
- **Logins:** real logins on Windows, and agy's reused login there; pi with a real login anywhere; an answer from one of OpenCode's free models inside a microVM (their limit was reached each time).
- **Windows:** random use on its real windows (it ran for an hour on the windowless desktop); the question the uninstaller asks; other display scalings; a real power-off; projects made to attack the machine.
- **Other machines:** a terminal from a Windows PC to a real ssh server while the network drops (tried with a stand-in for the server); a Windows PC as the other machine with any harness but Claude Code; OpenCode's tasks on a server.
- **Approving what a project's `.agentyard.yaml` asks for** was tried on macOS without isolation, not on Linux, on Windows or for an agent on another machine.
- **Linux:** typing Chinese, Japanese or Korean in the app; Linux on arm64 with this version.

The end-to-end scenario (one agent asks another for an API change, which makes it and replies) passes through the real binary, including a delegation of over two minutes, a killed agent, a closed window and a daemon restart mid-task. See [[Development]].

## Not built yet

- The daemon as a Windows logon task (`agentyard service` is macOS and Linux). On Windows the app starts the daemon.
- Windows on arm64.
- Dev containers and gVisor on Windows.
- Signing in to Claude Code for one agent only, except without isolation on a machine you added.
- In the editor: language servers, and creating, renaming and deleting files.
