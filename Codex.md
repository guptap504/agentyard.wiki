`harness: codex` runs OpenAI's Codex CLI (pinned 0.179.0) as an agent, in a microVM, gVisor, a dev container, or with no isolation on macOS, Linux and Windows.

```yaml
projects:
  api: { path: ~/code/api, harness: codex, model: gpt-5.5-codex }
```

## Signing in

Codex signs in one of three ways (`auth: { codex: { mode: … } }`):

- **reuse** (the default when this machine has a fresh Codex login): whatever login you made with `codex` on this machine, a ChatGPT sign-in or an API-key login. agentyard looks where Codex does: `auth.json` in `$CODEX_HOME` (`~/.codex`), or the OS keyring (the macOS Keychain, the Linux Secret Service) when `cli_auth_credentials_store` in its `config.toml` says `keyring` or `auto`. It reads only the access token or the key (never the refresh token) and gives the agent a placeholder in its place.
  - A **ChatGPT sign-in**'s token is swapped in on its way to `chatgpt.com`, and only on the paths Codex uses (by the daemon's swap proxy; in a microVM smolvm swaps it on every chatgpt.com path, and `agentyard spec` warns: see [[Logins and credentials]]). The agent can't refresh it, and it never reaches `auth.openai.com`: your own Codex refreshes the login when you use it, and agentyard picks the new token up. When the token is close to expiring and nothing has refreshed it, agentyard tells you to run `codex` once (or set an API key for always-on agents).
  - An **API-key login**'s key is swapped in on requests to `api.openai.com`. A key doesn't expire; it's re-read at every check.
  - **Not reused:** a personal access token or agent identity (`CODEX_ACCESS_TOKEN`), Amazon Bedrock, a `model_provider` other than OpenAI or an `openai_base_url` elsewhere, and on Windows the encrypted store (set `cli_auth_credentials_store = "file"`, or use an `api_key`). The start says which and what to use instead.
- **api_key**: `auth: { codex: { api_key: keychain:openai-key } }` (or `env:`, `file:`). It overrides reuse. The agent holds a placeholder; the key is swapped in on requests to `api.openai.com`.
- **login**: Codex shows its own sign-in screen in the agent's window (choose the device code in a sandbox). That login is the agent's own, kept in its state dir, and only then can it reach `auth.openai.com`. With no Codex login on the machine, a start asks whether to sign in on the machine or for this agent only (see [[Logins and credentials|Logins-and-credentials#when-theres-no-login]]).

Only Codex's own login is ever used for Codex: never Claude's or another harness's.

## What agentyard sets up

Codex's home (`CODEX_HOME`) is the agent's `<state>/codex`, never your `~/.codex`, on every isolation. Before each start agentyard writes into it:

- `config.toml`, merged (Codex writes its own answers back into it, and those are kept): update checks, analytics, feedback, OpenTelemetry, Codex's background daemon, plugins and apps off; the project trusted; the agentyard MCP server with no approval prompt and a tool timeout past the longest `a2a_send_task` wait (62 minutes); the spec's MCP servers; and agentyard's hooks pre-trusted by their hash, so Codex never asks to review them.
- `hooks.json`: agentyard's hooks (session start, prompt, tool use, permission requests, stop, interrupt, session end).
- `AGENTS.md`: the spec's `instructions` (the project's own `AGENTS.md` is still read).
- `auth.json`: the placeholder login above (a login made in the agent is never overwritten: switching to reuse or an API key moves it aside to `auth.json.agentyard-login-backup`).

The peer brief reaches Codex through its SessionStart hook, at the first prompt. Codex fires no hook at launch, so agentyard reads its state from its window title: a spinner is working, `[ ! ] Action Required` is waiting for you. Tasks are typed in (bracketed paste, then Enter); an agent never sends Ctrl-C to Codex (it quits Codex at once). `codex resume --last` continues the folder's last session at a restart.

Permissions: under `default` Codex runs with approval `on-request` in its own `workspace-write` sandbox, in every isolation: commands and edits inside the workspace run without asking, and it asks to go outside it (another folder, the network). `permissions: skip` runs it with `--dangerously-bypass-approvals-and-sandbox`. Codex has no allow list agentyard can apply, so `allow` on a Codex agent is a warning (see [[Harnesses]]).

## Per isolation

- **microVM**: Codex is a tool layer (the pinned package, sha256-checked). Egress: `chatgpt.com` (a reused sign-in), `api.openai.com` (an API key, reused or named), plus `auth.openai.com` only in login mode. smolvm's credential swap doesn't forward WebSockets, so Codex uses HTTPS there (it switches at once).
- **dev container** and **gVisor**: the same files and egress; the daemon's swap proxy holds the credential, and Codex's WebSocket transport goes through it.
- **none**: the agent's first start installs the pinned package under `~/.local/share/agentyard/codex-0.179.0` (as you, never root), or uses a `codex` already on your PATH if it's on the pinned release line, 0.179.x at or above 0.179.0 (a newer minor version is left alone). The agent's own `CODEX_HOME` keeps your `~/.codex` sessions, settings and login apart.

Notes: Codex makes one small extra model call per new conversation (its thread title), and fetches an announcement tip from `raw.githubusercontent.com` at start, which no setting turns off (denied in a sandbox, harmless; an unisolated agent makes the request, as your own Codex does).
