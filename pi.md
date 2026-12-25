[pi](https://github.com/earendil-works/pi) is a small terminal coding agent. agentyard runs pi 1.10.0 in a microVM, in gVisor, in a dev container, or with no sandbox, on macOS, Linux and Windows. Use it with `harness: pi`, or `agentyard add <path> --harness pi`.

```yaml
projects:
  backend: { path: ~/code/backend, harness: pi, model: anthropic/claude-sonnet-5-5 }
```

Models are given as pi gives them, `provider/model`. With no model set, pi uses its own default.

## Signing in

| `auth: { pi: … }` | What the agent gets |
| --- | --- |
| (nothing) | Your own pi login on this machine. With none, a start [asks](Logins-and-credentials#when-theres-no-login) whether to sign in on the machine or for this agent only. An agent with a login of its own keeps it. |
| `mode: reuse` | Your own pi login: whatever pi itself would use on this machine (below). |
| `api_key: env:VAR` (or `keychain:…`, `file:…`) | An API key for the provider of the agent's model: Anthropic (`anthropic/…`, the default), OpenAI (`openai/…`), Google (`google/…`), or another of the 20 providers agentyard knows (OpenRouter, xAI, Groq, Mistral, DeepSeek and more). |
| `mode: login` | A login of the agent's own: run `/login` once in its pane. It stays in the agent's state dir. |

**What is reused** is the login pi itself would use, from pi's own files: `auth.json` in `~/.pi/agent` (or `$PI_CODING_AGENT_DIR`), then the provider's variables in your login shell. The provider is `defaultProvider` in pi's `settings.json` when it has a login, else the first with one in pi's own order. A key in `auth.json` may be the key itself, `$VAR` or `!command`, read as pi reads it.

- **Reused:** pi's Anthropic sign-in (`/login`, Claude Pro or Max), its OpenAI and OpenRouter sign-ins, and a key for any of the 20 providers agentyard knows (each has one fixed API host the key is swapped in for).
- **Not reused:** Amazon Bedrock and Google Vertex (they sign their requests), Azure and Cloudflare (your own resource's host), the GitHub Copilot, ChatGPT (Codex) and Google AI Ultra sign-ins (they need a token exchange), and a provider agentyard doesn't know. The start says which, and to use an `api_key` or `mode: login`.
- If the agent's model is from another provider than the reused login, `agentyard spec` and the app warn before it starts.

agentyard never uses another harness's login for pi. It reads only the access token or key, never the refresh token, and the agent never holds it: the sandbox gets a placeholder, and agentyard puts the real one in on the way out to that provider's API host. Before the Anthropic sign-in expires, agentyard runs `pi auth print-bearer-token` on this machine, so your own pi renews it in place, under pi's own lock. If that fails, agentyard reads the login as it is, and you can run pi once yourself. Keys are re-read at every check.

An API key is handled the same way: the agent gets a placeholder, and the key goes in only on the way to the provider.

Using a Claude subscription in pi is your choice to make; Anthropic may bill third-party use of a subscription as extra usage.

## What agentyard sets up

Each agent has a pi dir of its own in its state dir (`PI_CODING_AGENT_DIR`); your `~/.pi` is never used or changed. agentyard writes into it:

- `settings.json`: a quiet start, `pi update` turned off, and in a sandbox the workspace trusted. Anything else you or pi set there is kept.
- `mcp.json`: agentyard's tools, which pi offers to the model directly, with an hour's timeout. A long `a2a_send_task` with `wait=true` stays open as a running tool for as long as the peer takes. Your MCP servers from the spec go there too.
- `extensions/agentyard.ts`: pi has no hook commands, so this short extension reports pi's events to agentyard (states, tool calls, dialogs), and adds the peer brief to the conversation with the next prompt.
- `AGENTS.md`: the spec's `instructions:`.
- `auth.json`: one entry for the agent's login or key, which names the placeholder's variable, never a secret. A login made in the pane is kept; with `mode: reuse` or an API key, a pane login for the same provider is moved to `auth.json.agentyard-login-backup`.

pi has no permission prompts of its own. Unless the spec says `permissions: skip`, the extension asks in the pane before each tool that writes or runs (reads, searches and agentyard's tools never ask), and `permissions: { allow: [...] }` entries such as `Bash(git *)` or `Write` are let through. While it asks, the agent shows as blocked.

Tasks are typed into pi's input box. The state comes from pi's own status (OSC 7501) and the extension's events.

## Network

pi starts with `PI_OFFLINE=1`: no version check, no model catalog download and no downloads of `fd` or `rg` (the template has both). In a sandbox, egress is only the provider of the agent's auth (`api.anthropic.com` for an Anthropic login, the provider's own API host for another), or with `mode: login` the login hosts of Anthropic and OpenAI. `pi.dev` and GitHub are never allowed.

## Per isolation

- **microVM:** pi is in the template, from the pinned release archive, checked against its SHA-256 sum. The placeholder is swapped by smolvm.
- **Dev container:** the same template image. The placeholder is swapped by agentyard's credential proxy.
- **gVisor:** as the microVM, swapped by agentyard's credential proxy.
- **No sandbox:** agentyard installs the pinned pi into `~/.local/share/agentyard/pi-1.10.0` (on Windows, the same folder under your user profile) as you. Your own `pi` on your PATH is used instead only if it's on the pinned release line, 1.10.x at or above 1.10.0; it's never changed. The agent still has its own pi dir, and gets the placeholder through agentyard's credential proxy.

On Windows, pi's `bash` tool needs Git for Windows' bash.

## Conversations

An agent's conversation is in its own pi dir. A restart continues it (`pi --continue`); `session: fresh` starts a new one.
