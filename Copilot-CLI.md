agentyard pins Copilot CLI 1.0.129 and checks each download against the release's SHA-256 sums. It runs in a microVM, in gVisor, in a dev container, and with no isolation on macOS, Linux and Windows.

## Signing in

Copilot signs in with a GitHub token: the `gho_` token its own sign-in makes, a GitHub App user token (`ghu_`), or a fine-grained token (`github_pat_`) with the Copilot Requests permission. These tokens don't expire, and there's no refresh token to protect. Copilot refuses classic `ghp_` tokens.

There are three auth modes:

- **reuse**, the default. agentyard reuses the GitHub token your own Copilot would use on the machine the daemon runs on. It looks where Copilot looks, in Copilot's order:
  1. `COPILOT_GITHUB_TOKEN`, `GH_TOKEN`, then `GITHUB_TOKEN`, from your login shell
  2. what the `GITHUB_ASKPASS` program prints
  3. Copilot's own sign-in: in the OS store (the macOS Keychain item `copilot-cli`, the Linux Secret Service, the Windows Credential Manager), for the user `~/.copilot/config.json` names, or in that file when Copilot stores its token in plaintext (`storeTokenPlaintext`)
  4. `gh auth token`: the GitHub CLI's login, which Copilot falls back to as well

  `$COPILOT_HOME` moves `~/.copilot`, as it does for Copilot. A classic `ghp_` token isn't reused (Copilot refuses those too), and nor is a login on a GitHub Enterprise host (`COPILOT_GH_HOST`, `GH_HOST`) or your own model provider (`COPILOT_PROVIDER_BASE_URL`): the start says so, and to use an `api_key` or `mode: login`. agentyard reads only Copilot's own login, never another harness's. Run `copilot login` (or `gh auth login`) on the host once.
- **api_key**: a GitHub token that mesh.yaml names, for example `auth: { copilot: { api_key: keychain:copilot-pat } }`. Use a fine-grained token with only the Copilot Requests permission.
- **login**: the agent signs in itself, once, in its window: type `/login` and follow the device flow. The login stays in the agent's state dir. With no Copilot login on the machine, a start asks which of the two you want: sign in on the machine, or for this agent only (see [[Logins and credentials|Logins-and-credentials#when-theres-no-login]]).

Each prompt uses your Copilot plan's premium requests, just as it does when you run Copilot yourself. The peer brief goes in as hook context, not as an extra prompt, so it costs nothing.

## The token never enters the sandbox

A GitHub token can do much more than talk to Copilot. So the agent never holds it; it holds a stand-in, and the real token is used only on the host:

- **microVM.** Copilot holds a fake token. smolvm sets the `Authorization` header with the real token on requests to the Copilot API hosts (`api.individual.githubcopilot.com` and the business and enterprise ones), and only there. `api.github.com` is closed in the VM. What Copilot reads there about the account and its policies goes to agentyard's daemon instead: five read-only paths, asked on the host with the real token. Every other path is refused. agentyard also looks up the account's API endpoint on the host and writes it into Copilot's settings (`copilotUrl`).
- **gVisor and dev containers.** Copilot holds a placeholder shaped like a GitHub token (`gho_smph…`). The daemon's swap proxy swaps the real token in on the Copilot API hosts. Copilot is started with `COPILOT_GH_HOST=copilot.agentyard.invalid`, so its GitHub API calls go to `api.copilot.agentyard.invalid`, a host only agentyard serves. Every request there under GitHub's Copilot paths (`/copilot_internal/…`, such as its account and endpoint, and `/copilot/…`, such as the MCP registry policy) is passed on to `api.github.com` as it is, with the real token added on the host, and GitHub's answer comes back unchanged. agentyard keeps no list of the endpoints under those paths. Every other path there is refused, so the token can't push, read a repository or change your account. `api.github.com` itself is left alone, so `gh` and other tools work as usual.
- **No isolation.** The same as a dev container: the agent holds a placeholder, and its traffic goes through the daemon's swap proxy.

## What agentyard sets up

Copilot's home (`COPILOT_HOME`) is the agent's own: `<state>/copilot`, which is `/state/copilot` in a sandbox. With no isolation that also holds: your own `~/.copilot` is never used. Before each start agentyard writes:

- `settings.json`: no self-update, none of the account's Connectors, no session export to GitHub, no Copilot Memory (it's kept on GitHub per account, which a separate home doesn't isolate), no banner, no IDE auto-connect, and the spec's model. Your other settings stay.
- `config.json`: the project folder trusted, so there's no folder-trust question. Copilot's own state stays.
- `hooks/agentyard.json`: agentyard's hooks. Other hook files stay.
- `mcp-config.json`: agentyard's MCP server, with a 30-minute timeout that agentyard's progress messages keep open, so `a2a_send_task` can wait for a long reply, plus the spec's servers.
- `copilot-instructions.md`: the spec's instructions. The project's own `AGENTS.md` and `.github/copilot-instructions.md` are still read.

Copilot starts with `--no-auto-update --disable-client-telemetry --disable-builtin-mcps`. The last flag turns off Copilot's built-in GitHub MCP server, which would read your repositories with your token. With `permissions: skip` it gets `--yolo`. Otherwise agentyard's own tools are allowed (`--allow-tool agentyard`) and Copilot asks before anything else.

Copilot shows agentyard's tools to the model as `agentyard-<tool>`, for example `agentyard-a2a_send_task`, and the brief uses those names.

## Per isolation

| | microVM | gVisor, dev container | no isolation |
|---|---|---|---|
| Binary | in the template, `/opt/copilot` | in the image | installed by setup under `~/.local/share/agentyard` |
| Token | smolvm sets the header | swap proxy | swap proxy |
| `api.github.com` | closed; the daemon answers Copilot's reads about the account | closed, unless the agent signs in itself (add it to egress if it needs `gh`) | your machine's, untouched |
| Network | the Copilot API hosts | the Copilot API hosts | your machine's |

The template unpacks Copilot's 381 MB package once, at build time, into `/opt/copilot/cache`, so an agent's first start doesn't. setup does the same for agents with no isolation, into its own folder rather than your cache.

## State

agentyard reads Copilot's state from its OSC 7501 status (the same protocol agy uses) and its hooks:

- **ready**: Copilot's first status. Its `sessionStart` hook fires only with the first prompt.
- **working**: a submitted prompt (`userPromptSubmitted`), or its status.
- **blocked**: a permission dialog on screen (the `notification` hook with `permission_prompt`), or its status.
- **idle**: the end of a turn (`agentStop`), or its status. An interrupt with Esc Esc fires no hook, so its status says idle.

Tasks from peers are typed into Copilot's input box, as a bracketed paste followed by Enter, once Copilot is idle and you haven't left anything unsent there.

## Windows

Copilot runs on Windows with no isolation, using the pinned `win32` build. agentyard's hooks give Copilot both a `bash` and a `powershell` command. Copilot's shell tool on Windows needs PowerShell 6 or later. agentyard reads Copilot's login from the Windows Credential Manager, from a token stored in plaintext in `%USERPROFILE%\.copilot\config.json`, or from `gh auth token`.

## Business and enterprise accounts

`auth: { copilot: { endpoint: https://api.business.githubcopilot.com } }` picks the Copilot API endpoint for `api_key` (and for reuse in a microVM, where agentyard can't look it up). Only the githubcopilot.com endpoints are accepted. A Copilot agent started before agentyard 0.5.6 needs a restart to pick up the new host.
