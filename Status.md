What works, what's tested where, and what isn't built yet. The [releases](https://github.com/guptap504/agentyard/releases) list what changed in each version.

## Works now

- **Agents:** Claude Code, agy, Codex, Copilot CLI, OpenCode and pi (see [[Harnesses]]). A project agent per folder, orchestrators, and ephemeral workers that take one task each in a fresh copy of the project.
- **Sandboxes:** smolvm microVMs (macOS, Linux with KVM, Windows with the Hypervisor Platform), rootless gVisor (Linux), dev containers (Docker or Podman), or none. See [[Isolation]].
- **Logins:** any login each harness has on the machine (a sign-in or an API key, for any provider it supports), reused and kept fresh, with a placeholder in the sandbox and the real token swapped in on its way to the provider; the harness's own sign-in, offered before a start when there's none; or a Claude login forwarded from the machine you work on. See [[Logins and credentials]].
- **Agents working together:** links, tasks and replies, the delivery rules (when a task is typed in, held or queued), approvals, checkpoints and rollback, traces, guardrails and emergency stops, all persisted, so a daemon restart loses no task. See [[Agents working together]].
- **Other machines** over ssh, set up as your user, with their agents in the same app. See [[Other machines]].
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

The table is from earlier versions. **Since the latest changes** (the new app, sign-in before a start, approval of a project's `.agentyard.yaml`), these haven't been tried again on a real machine:

- microVMs on Windows, and gVisor and dev containers anywhere;
- on Windows: the harnesses with real logins (the app's sign-in screens were tested there with stand-in logins), and the question the uninstaller asks;
- signing in on another machine through agentyard, and a sign-in for one agent inside a sandbox;
- an answer from one of OpenCode's free models inside a microVM (their limit was reached);
- projects made to attack the machine, on Windows;
- typing Chinese, Japanese or Korean in the app on Linux.

The end-to-end scenario (one agent asks another for an API change, which makes it and replies) passes through the real binary, including a delegation of over two minutes, a killed agent, a closed window and a daemon restart mid-task. See [[Development]].

## Not built yet

- The daemon as a Windows logon task (`agentyard service` is macOS and Linux). On Windows the app starts the daemon.
- Windows on arm64.
- Dev containers and gVisor on Windows.
- Signing in to Claude Code for one agent only.
- In the editor: language servers, and creating, renaming and deleting files.
