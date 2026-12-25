An agent can run [OpenCode](https://opencode.ai) instead of Claude Code: `harness: opencode` in mesh.yaml, or in the project's own `.agentyard.yaml`. agentyard runs OpenCode 2.6.6 in every isolation (a microVM, gVisor, a dev container, or none) on macOS, Linux and Windows.

```yaml
projects:
  api: { path: ~/code/api, harness: opencode, model: anthropic/claude-sonnet-5-5 }
```

The model comes from mesh.yaml (or the app's settings), as `provider/model`. A model with no provider is Anthropic's. In the app, **Choose another model…** lists what `opencode models` lists with your login: an OpenCode Zen key lists the `opencode/…` models. A model of another provider can be typed in, such as `opencode-go/deepseek-v4-pro`, which uses the same key.

## How it signs in

The agent never holds a real key or token. It gets a placeholder, and agentyard swaps the real one in on requests to that provider's API hosts only. The swap is done by smolvm in a microVM, and by agentyard's swap proxy everywhere else.

- **Reuse** (the default): whatever login your own OpenCode has on this machine for the agent's model's provider: an API key, or a sign-in. With no model, the first login agentyard can reuse; with no login either, OpenCode's [free models](#free-models). It never reads another harness's login (not Claude Code's for Anthropic, not Codex's for OpenAI).
  - **Sign-ins:** ChatGPT, GitHub Copilot, OpenCode Zen, xAI and a Google AI plan.
  - **API keys:** Anthropic, OpenAI, Google, OpenRouter, Groq, Mistral, DeepSeek, Together, Fireworks, Cerebras, Moonshot, Cohere, DeepInfra, xAI and Zen.
  - agentyard copies the access token or key only. The refresh token never leaves your OpenCode.
  - The agent's own OpenCode is signed in with a placeholder, a login that never expires, so it never refreshes. Your OpenCode renews its own sign-ins when you use it, and agentyard picks up the new token before the old one expires.
  - If a sign-in is about to expire and nothing has renewed it, agentyard says so: run `opencode` on this machine once.
  - The agent's start says which login it reuses, and so does `agentyard status`, for example `reusing the host OpenCode's ChatGPT sign-in (you@example.com)`. They name the provider and the kind of login, never the secret.
- **API key**: `auth: { opencode: { api_key: keychain:anthropic-key } }` (also `env:` and `file:`). This overrides the reused login.
- **Login**: set `auth: { opencode: { mode: login } }` and sign in once inside the agent's own window (`/connect`). This is what agents use for a provider agentyard doesn't know. agentyard opens only that provider's sign-in and API hosts.

### Free models

OpenCode has models that are free to use (`opencode/…`, those with no price). An agent can use them with no login: with no OpenCode login on the machine, an agent with no model set, or one of OpenCode's own, starts without asking you to sign in.

- **They reach OpenCode signed out.** agentyard sends no login with them, not even a placeholder, also when your OpenCode is signed in. They go straight to `opencode.ai` over an encrypted connection that agentyard doesn't open.
- **OpenCode limits them by your public internet address.** So one allowance is shared by all your agents on that connection, your own OpenCode, and anybody else behind the same address. Signing in makes no difference to it. When it's used up, OpenCode says **Free usage limit reached**; wait, or use a model with a login.
- agentyard doesn't decide which models are free or how much you get. That's OpenCode's, and can change.

Not proven yet: an answer from a free model inside a microVM. The request leaves as it should, but the limit was already reached when it was tried.

A paid OpenCode Zen model uses your login, as above. When it's signed in, OpenCode names each session with one of its small paid models, which counts on your account.

### Where your OpenCode keeps logins

| Version | Where | What |
|---|---|---|
| 2.x (2.0 to 2.6, including 2.2.6 and 2.6.6) | `opencode.db` in its data dir | one or more logins per provider; the active one is used |
| 1.x | `auth.json` in its data dir | one login per provider |

Its data dir is `$XDG_DATA_HOME/opencode` if that's set, else `~/.local/share/opencode`. That holds on Windows too: `%USERPROFILE%\.local\share\opencode`, not `%APPDATA%`.

agentyard reads it without disturbing a running OpenCode. If OpenCode holds the database locked for longer than agentyard waits, the agent's start says the database is busy, not that you have no login, and agentyard tries again later.

### What isn't reused, and why

The start fails and says what your OpenCode has and why it can't be used. `agentyard spec` and the app warn before the start.

- **Claude Pro/Max**: OpenCode 2.6.6 has no such sign-in.
- **1.x's GitHub Copilot sign-in**: it keeps the GitHub token as its refresh token. Sign in again with 2.x.
- **GitHub Enterprise, another OpenCode Console, a Copilot endpoint agentyard doesn't know**: the token would go to hosts agentyard doesn't swap for.
- **Amazon Bedrock** (each request is signed, not sent with a token), **Azure**, **Google Vertex** and **GitLab**: each needs its own endpoint or a login another tool keeps.
- **A provider agentyard doesn't know**: use `api_key` or `mode: login`.

If a provider refuses the reused login (a 401), that turn fails, and agentyard says the reused login was refused. The agent can't renew the login itself, and nothing changes in your OpenCode: use `opencode` on this machine, or sign in there again.

## What's reused, and what isn't

Each agent has its own OpenCode config, data and state, in `<state>/opencode` (in `/state/opencode` in a sandbox). It always starts with `--standalone`, so it never joins your own OpenCode server, sessions or settings. Restarting the agent continues its last session (`--continue`). A new `model` in its settings applies to that session too.

agentyard writes four files into the agent's config dir:

- **`opencode.json`**: agentyard sets only its own keys and keeps everything else. It turns off updates, sharing and web search, adds the MCP servers (agentyard's, and the spec's, with code mode off), adds the permission rules (see below), and turns off the claude-agent provider.
- **`plugins/agentyard.js`**: signs OpenCode in with the reused login at its start, sends the free models' requests signed out, reports OpenCode's events to agentyard (that's how agentyard knows whether the agent is working, blocked or idle), and puts the agent's brief (who it is, its peers) into the session's instructions.
- **`agentyard-login.json`**: the login the plugin signs in with: the placeholder, never a secret. It's rewritten at every start, and removed when the agent reuses nothing.
- **`AGENTS.md`**: the spec's `instructions`. The repo's own `AGENTS.md` is still read.

The project's own `opencode.json` (or `.opencode/opencode.json`) still applies on top, as in OpenCode itself. MCP servers it declares are listed in the app.

Tasks are typed into the agent's window, like a person would type them. A `wait=true` `a2a_send_task` stays open for as long as the peer takes (tested past two minutes).

## Per isolation

- **microVM**: the template installs the pinned Linux build (checked against its sha256) into `/opt/opencode`. Its egress is only the reused login's API hosts, never a sign-in's token endpoint. `models.dev` and `opencode.ai` are always allowed, for OpenCode's model list (its current catalog and its free models). smolvm can't limit a token to paths, so a Zen sign-in's token could reach its token endpoint on `opencode.ai` too.
- **gVisor and dev container**: the same template. The placeholder comes from the agent's env file, and OpenCode reaches the provider through agentyard's swap proxy, whose CA it trusts (`NODE_EXTRA_CA_CERTS`). The swap proxy also limits a sign-in's token to its paths where a host serves the token endpoint too (OpenCode Zen's `opencode.ai`).
- **None**: the agent's first start installs the pinned build for your OS into `~/.local/share/agentyard/opencode-2.6.6`, unless your own OpenCode is on the pinned release line, 2.6.x at or above 2.6.6 (agentyard's plugin uses OpenCode's experimental plugin API, so a newer minor version, 2.7 say, isn't used for agents until agentyard pins it; yours stays as it is). The agent runs as you, with its own config, data, state and cache dirs (`OPENCODE_CONFIG_DIR`, `XDG_DATA_HOME`, `XDG_STATE_HOME`, `XDG_CACHE_HOME`), so it doesn't see your sessions or logins. An agent whose dirs would be yours doesn't start. On Windows the install is a PowerShell download, checked against its sha256.

## Good to know

- **Permissions.** `permissions: default` asks before a shell command, a file edit or write, code it runs and a web fetch, as Claude Code's default does; reads, searches and MCP tools don't ask. (OpenCode's own defaults allow everything, so agentyard writes these rules into `opencode.json`.) `allow` adds your list after them, as allow rules (`shell(git status)`, `webfetch`), and `skip` runs with `--auto`. A permission prompt shows the agent as **blocked** until you answer it in its window.
- **Ctrl+C** on an empty prompt quits OpenCode. agentyard never sends it; to stop a working turn, press **Esc twice** in its window. If you quit it yourself, agentyard sees the exit, and the agent restarts on its next task.
- **Starting** can take a while on a busy machine. Past 30 s without OpenCode's start event, `agentyard up` warns that the start is late and keeps waiting; it's an error only after 2 minutes.
- **`/models` lists what your own OpenCode lists**: OpenCode's free models and its current catalog from models.dev, alongside your login's provider. A workspace that disables every paid model (an OpenCode organisation can) leaves the agent the free ones, as it leaves you.
- **Agents on one machine can reuse different providers' logins.** Each provider's login is kept apart, so an OpenAI agent and a Copilot agent each get their own.
