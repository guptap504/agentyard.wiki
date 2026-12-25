An agent runs one coding agent, its **harness**: `harness: <name>` in mesh.yaml, or in the project's own `.agentyard.yaml`. Every harness runs in every isolation (a microVM, gVisor, a dev container, or none) on macOS, Linux and Windows, and each signs in with **its own** login: agentyard never gives one harness another's credentials.

| Harness | `harness:` | Version | Signs in with |
|---|---|---|---|
| Claude Code | `claude` (the default) | yours, if recent enough | any login your Claude Code has (its sign-in, a Console or API key, a token, an `apiKeyHelper`), or an `api_key` |
| agy | `agy` | 1.6.1 or later | your agy's Google sign-in or Gemini API key, or an `api_key` |
| [[Codex]] | `codex` | 0.179.0, exactly | your Codex's ChatGPT sign-in or API-key login, or an `api_key` |
| [[Copilot CLI]] | `copilot` | 1.0.129, exactly | the GitHub token your Copilot CLI uses (its sign-in, a token variable, or the GitHub CLI's), or an `api_key` |
| [[OpenCode]] | `opencode` | 2.6.6, exactly | your OpenCode's login for the model's provider (a key or a sign-in), an `api_key`, or a sign-in in the agent; its free models need no login |
| [[pi]] | `pi` | 1.10.0, exactly | the login your pi would use (a sign-in, or a key for one of 20 providers), an `api_key`, or a sign-in in the agent |

There's nothing to set up: whatever login you made in the harness on that machine, a sign-in or an API key, is the one its agents reuse, in the harness's own order. A sandboxed agent holds only a placeholder: the real token stays outside the sandbox and is swapped in on the way out. If there's no login yet, agentyard says so before the start and offers to run the harness's own sign-in. Agents on [[other machines|Other-machines]] use the logins on this computer. [[Logins and credentials]] lists, per harness, what's reused, where it's found on each OS, and what isn't reused and why.

## Versions

Codex, Copilot CLI, OpenCode and pi are used only at the version agentyard pins, because agentyard configures them through files and hooks that change between versions. A different one on your PATH, newer included, is left alone: setup installs the pinned one under `~/.local/share/agentyard/` for unisolated agents, and sandboxes get it in their template. Claude Code and agy use yours if it's recent enough.

## Permissions

`permissions: default` means what it means for Claude Code wherever the harness can express it: ask before a shell command or a file edit; reads don't ask. `agentyard spec` says what the mode does for the agent's harness.

| | default | allow (default plus the list) | skip |
|---|---|---|---|
| Claude Code | its default mode: asks before shell commands and edits | the list as `permissions.allow` | `bypassPermissions` |
| agy | Request Review: commands run in agy's own terminal sandbox (workspace, no network) without asking, ask to leave it (every command asks with no sandbox); web and MCP ask, agentyard's excepted | the list as `permissions.allow` (agy's ask and deny rules still come first) | `--dangerously-skip-permissions` |
| Codex | `on-request` in its own `workspace-write` sandbox: commands and edits inside the workspace run, it asks to go outside (another folder, the network) | as default: no allow list agentyard can render, so the plan warns and the list isn't applied | `--dangerously-bypass-approvals-and-sandbox` |
| opencode | rules in `opencode.json` (its build agent allows everything): ask for `shell`, `edit`, `write`, `execute`, `webfetch`; reads, searches and MCP tools don't ask. Never a rule for `*`: that would ask for `provider.use` too | then the list as allow rules (`action` or `action(resource)`), which win | `--auto` |
| Copilot CLI | its own: asks before shell commands and writes; `--allow-tool agentyard` | each entry as `--allow-tool` | `--yolo` |
| pi | no prompts of its own, so agentyard's extension asks before each tool that writes or runs | the listed tools run without asking | no questions |

Codex can't ask before every command the way Claude Code does (its stricter policy isn't accepted by its config in 0.179), so its default stays its own sandbox. It also has no allow list agentyard can apply: `allow` on a Codex agent is a warning in `agentyard spec` and the app.

## Keys and cancelling

agentyard never sends Ctrl-C to an agent: it quits an idle Codex or OpenCode at once, and the others on a second press. When you cancel a task an agent is working on, the progress line says how to stop its turn now: Esc (Claude Code, agy, Codex, pi) or Esc twice (OpenCode, Copilot CLI), in its window. The cancel itself is typed in once it's idle.

## Slow starts

A harness that takes longer than usual to come up (15 s; OpenCode 30 s) doesn't fail `agentyard up`: it prints a warning with what the agent's window shows, and the agent stays `starting`. If it comes up, the start succeeds and says it was late. It's an error (`start_timeout`) only at four times that.

## Restarts in a kept sandbox

Restarting an agent whose dev container, gVisor sandbox or VM is kept ends the harness the last start left, with everything it started (SIGTERM, then SIGKILL after 5 s), before the new one starts.
