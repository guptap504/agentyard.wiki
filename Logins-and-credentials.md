Agents use the logins you already have. You don't create keys or tokens for them: if you can run a harness on the machine, its agent can too, with nothing to set up. **A sandboxed agent never holds your credential.**

## When there's no login

Before an agent starts, agentyard looks for the login its harness would use on that machine. This is the same at every isolation level (a microVM, gVisor, a dev container or none), and for agents on other machines. If there's none, or it has expired, was refused, or is of a kind agentyard can't reuse, the start waits and says so, with every place it looked in. You choose:

![The question before a start: no login was found](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/sign-in.webp)

- **Sign in on this machine.** agentyard installs the harness first if it isn't there, and shows how far that is. Then the harness's own sign-in runs in a terminal in the app, as you: the same as running `claude auth login`, `codex login` and so on yourself. Every agent that reuses the login gets it.
- **Copy the command** and run it in a terminal of yours. The dialog goes on by itself once the login is there.
- **Sign in for this agent only.** The agent starts, and you sign in in its own window. The login stays in that agent's state and no other agent gets it. `mode: login` goes in its entry in `mesh.yaml`. For Claude Code this works only without isolation on a machine you added; elsewhere the dialog says why not.
- **Look again**, if you've just signed in or set a key, or **Cancel**.

**The agents that wait start by themselves** once a login is there, however it got there. An agent on another machine normally uses this computer's login, so the sign-in runs here; when it's set to use the login there, it runs there.

On the command line, `agentyard up`, `open` and `restart` ask the same on a terminal (`here`, `agent` or `cancel`). In a script they print the places and the exact command.

agentyard doesn't read, log or keep what the sign-in shows on its screen; it only looks at the harness's login again. No agent can start one.

**When a login ends while an agent runs,** or the provider refuses it, the agent's page says so and has **Sign in again…** (also in its **⋯** menu and ⌘K). The agent has the new login within a minute; then ask it again. If the login came from another computer, sign in on that computer, not in the agent's window.

OpenCode's free models need no login, so an OpenCode agent on them starts without a question (see [[OpenCode|OpenCode#free-models]]).

On Windows, signing in was tested with stand-in logins, not real ones.

## What stays on this computer

- **The real token or key never enters a sandbox.** The agent has a placeholder; the real one is put in outside the sandbox, on requests to that provider only. `agentyard spec`, `status`, Activity and the logs name a login's kind and source, never its value.
- **Refresh tokens stay with the harness that owns them.** agentyard doesn't copy, use or send one.
- **A machine you add gets a copy of the logins its agents use,** unless you turn that off: a short-lived token where the login has one, else the key itself. See [below](#agents-on-other-machines).
- **In `mesh.yaml` a key is only a reference** (`keychain:…`, `env:…`, `file:…`, or `machine:…` for a key kept on another computer).
- **SSH keys** stay in your SSH agent (see [below](#ssh-keys-for-git-over-ssh)).

An agent without isolation runs as you, so it can read what you can. The placeholder doesn't change that.

## The default: reuse any login the harness has

With `auth: {}` (the default), an agent reuses whatever login its harness has on the machine it runs on: a sign-in or an API key, for any provider that harness supports, found where the harness itself keeps it. agentyard keeps a host-only copy of the current access token or key fresh, and:

- **In a sandbox,** the agent gets a placeholder in place of the token. When its request leaves the sandbox for the provider's API, the proxy swaps the real token in. The sandbox never sees it.
- **Without isolation,** the daemon runs a swap proxy on loopback. The agent gets the placeholder and `HTTPS_PROXY`; the proxy puts the real token in on the way to the provider, re-reading it on every request, so a token can rotate under a running agent. The proxy only serves the agent's own processes, its certificate can only vouch for the API hosts, and it scrubs the secret from any response that echoes it. The exception is Claude Code: an unisolated Claude agent is your own Claude Code, so when it has a sign-in of its own (the Keychain on macOS, `~/.claude/.credentials.json` elsewhere) it uses that itself. A key your shell exports, or a login forwarded from another machine, still goes in through the proxy.

An `api_key` you name in mesh.yaml always wins over a reused login (see [below](#an-api-key-instead)).

**Each harness reuses only its own login.** A Codex agent reuses your Codex's login, never Claude Code's, OpenCode's or pi's, even for the same provider. Gemini CLI's logins are never read for agy.

### What each harness reuses

Each harness's logins are tried in that harness's own order: the one it would use first is the one reused.

| Harness | Reused, in its order | Not reused |
|---|---|---|
| Claude Code | `ANTHROPIC_AUTH_TOKEN` (a bearer token), `ANTHROPIC_API_KEY`, the key its `apiKeyHelper` prints, `CLAUDE_CODE_OAUTH_TOKEN` (from `claude setup-token`), the Console login's API key, then the claude.ai sign-in | Amazon Bedrock, Google Vertex AI and Microsoft Foundry (`CLAUDE_CODE_USE_*`), a gateway (`ANTHROPIC_BASE_URL` other than `api.anthropic.com`), an Anthropic profile |
| agy | its Google sign-in, or `GEMINI_API_KEY` when its settings pick the Gemini API (`"modelProvider": "gemini"`) | Vertex AI with application default credentials (`AGY_ADC_AUTH`), an LLM gateway (`AGY_LLM_GATEWAY_URL`) |
| [[Codex]] | its ChatGPT sign-in, or its API-key login | a personal access token or agent identity (`CODEX_ACCESS_TOKEN`), Amazon Bedrock, a `model_provider` other than OpenAI, an `openai_base_url` elsewhere, the encrypted store on Windows |
| [[Copilot CLI]] | `COPILOT_GITHUB_TOKEN`, `GH_TOKEN`, `GITHUB_TOKEN`, what `GITHUB_ASKPASS` prints, its own stored sign-in, then the GitHub CLI's (`gh auth token`); `gho_`, `ghu_` and fine-grained `github_pat_` tokens | classic `ghp_` tokens (Copilot refuses them too), GitHub Enterprise hosts, your own model provider (`COPILOT_PROVIDER_BASE_URL`) |
| [[OpenCode]] | the login for the agent's model's provider: an API key (15 providers) or a sign-in (ChatGPT, GitHub Copilot, OpenCode Zen, xAI, a Google AI plan) | Claude Pro/Max, OpenCode 1.x's Copilot sign-in, Bedrock, Azure, Vertex, GitLab, GitHub Enterprise, providers agentyard doesn't know |
| [[pi]] | the provider pi itself would use (`defaultProvider`, else pi's own order): its Anthropic sign-in, its OpenAI and OpenRouter sign-ins, or a key for any of 20 providers | Bedrock, Vertex, Azure, Cloudflare, and sign-ins that need a token exchange (Copilot, ChatGPT's Codex, Google AI Ultra) |

When a login can't be reused, the start says what the harness has and why, and what to use instead: an `api_key` in mesh.yaml, or `mode: login` to sign in inside the agent. For Claude Code on a cloud provider or a gateway, `isolation: none` also works: Claude then uses it itself.

### Where agentyard finds them

agentyard reads each harness's logins on the host side only, where that harness keeps them:

| | macOS | Linux | Windows |
|---|---|---|---|
| Claude Code | the Keychain (`Claude Code-credentials`, `Claude Code`), `~/.claude/.credentials.json`, `~/.claude.json` | `~/.claude/.credentials.json`, `~/.claude.json` | the same files; the Credential Manager when `CLAUDE_CODE_FORCE_WINDOWS_CREDMAN` is set |
| agy | the Keychain (service `gemini`), or its token file, `~/.gemini/antigravity-cli/antigravity-oauth-token` | the Secret Service, or that file | the Credential Manager, or that file |
| Codex | `$CODEX_HOME/auth.json` (`~/.codex`), or the Keychain when `cli_auth_credentials_store` says so | `auth.json`, or the Secret Service | `auth.json` only |
| Copilot CLI | the Keychain (`copilot-cli`), `~/.copilot/config.json`, `gh` | the Secret Service, `config.json`, `gh` | the Credential Manager, `config.json`, `gh` |
| OpenCode | `opencode.db` (2.x) or `auth.json` (1.x) in `~/.local/share/opencode` | the same | the same, under `%USERPROFILE%` |
| pi | `~/.pi/agent/auth.json` (`$PI_CODING_AGENT_DIR`): a key itself, `$VAR`, or `!command` | the same | the same |

A harness's own variables that move its files (`CLAUDE_CONFIG_DIR`, `CODEX_HOME`, `COPILOT_HOME`, `XDG_DATA_HOME`, `PI_CODING_AGENT_DIR`) are followed. Keys in the environment are read from your **login shell** on macOS and Linux (at most once a minute), and on Windows as Windows stores them for new programs: your user variables, then the machine's (one you set with `setx` counts at once). Claude Code's also come from the `env` blocks of its settings and managed settings. The Keychain is read with `security`, the Secret Service with `secret-tool`, and the Credential Manager with Windows' own API.

### Renewal

agentyard never refreshes a login itself and never reads a refresh token into anything it keeps, so your own login is never rotated under you.

- **Sign-ins** are re-read from the host before they expire. Your harness renews its own when you use it. When nothing has renewed one for a while, the start and `agentyard status` ask you to run the harness on that machine once. pi's Anthropic sign-in is renewed with pi's own command (`pi auth print-bearer-token`), under pi's lock.
- **Keys** don't expire. They're re-read at every check, so a key you rotate on the host is picked up, and a changed kind or source (a new key in your shell, say) is taken at the next check.

### What it says

Each start's credentials step, in Activity and the CLI, and `agentyard status`'s `login:` lines name the harness, the kind of login and where it came from, never any of its value. For example: `reusing the host Claude login: its API key (ANTHROPIC_API_KEY in your login shell)`, or `reusing the host OpenCode's GitHub Copilot sign-in`.

A key your login shell exports never reaches an unisolated agent as it is: its launch leaves those variables out, and the key goes in through the swap proxy.

## OpenCode: any login it has, per provider

OpenCode keeps one login per model provider. An OpenCode agent reuses the one for its model's provider: an API key, or a sign-in (ChatGPT, GitHub Copilot, OpenCode Zen, xAI, a Google AI plan). Each provider's login is kept apart, so agents on one machine can use different providers.

- The agent's OpenCode gets a placeholder login with no refresh token and no expiry, so it never tries to refresh. Your OpenCode renews its own sign-ins when you use it; agentyard re-reads them before they expire and never refreshes one itself.
- The token goes only to that provider's API hosts (and paths, where its token endpoint shares the host). A sandbox's egress never includes a token endpoint.
- The agent's start and `agentyard status` say which login is reused (`reusing the host OpenCode's GitHub Copilot sign-in`). When there's none to reuse, the start says what your OpenCode has and why it can't be used.
- If OpenCode is writing to its database for long, the start says the database is busy, not that there's no login.

See [[OpenCode]] for the providers, where each version keeps its logins, and what isn't reused.

## An API key instead

To use an API key for one agent (or for all, in `defaults:`), name where the key is. Never put the key itself in the file:

```yaml
projects:
  backend:
    path: ~/code/backend
    auth:
      claude: { api_key: keychain:anthropic }   # or env:ANTHROPIC_API_KEY, or file:~/.config/anthropic-key
```

Each harness has its own entry under `auth` (`codex:`, `opencode:`, `pi:` and so on), and a key named there is only ever that harness's. The key gets the same treatment: a placeholder in the agent, swapped in on the way out.

## Codex: a reused ChatGPT login reaches only Codex's paths
- When a Codex agent reuses the host's ChatGPT login, the swap proxy puts the real token only on `chatgpt.com/backend-api/codex/...` and `chatgpt.com/backend-api/wham/...`. Any other path on chatgpt.com gets 403 from the proxy, and the token never reaches it. This holds for unisolated agents, gVisor and dev containers.
- In a microVM (smolvm), smolvm swaps the secret itself and can't limit it to paths. `agentyard spec` and the start's credentials step show a WARN line saying so. For an agent you don't trust that far, use `api_key` or `login` auth, or another isolation.
- `agentyard spec` shows a `paths` line for each credential that is limited this way.

## Copilot CLI: api.github.com is left alone
- An unisolated Copilot agent no longer has agentyard intercept api.github.com. `gh`, Go tools and anything else that ignores SSL_CERT_FILE work as before. Copilot is started with `COPILOT_GH_HOST=copilot.agentyard.invalid`, so it asks `api.copilot.agentyard.invalid`, which only agentyard serves: requests under GitHub's Copilot paths (`/copilot_internal/...` and `/copilot/...`) are passed through to api.github.com with the GitHub token added on the host. Every other path there is refused. The GitHub token never reaches the agent or api.github.com from it.
- Dev containers and gVisor: api.github.com is no longer on a Copilot agent's egress allowlist unless the agent uses login mode. Add it in the spec's egress if the agent needs `gh`.
- A Copilot agent started before the upgrade needs a restart to pick this up.
- New config: `auth.copilot.endpoint` (for example `https://api.business.githubcopilot.com`) picks the Copilot API endpoint for `api_key` (and reuse in a microVM). It used to always be individual. Only the githubcopilot.com endpoints are accepted.

## Agents on other machines

**Agents on a machine you add use this computer's logins.** You don't sign in again on the server. This works for all six harnesses, and for every login they can reuse here: sign-ins and API keys.

It's one choice per machine, on from the start for a machine you add. To change it, use **Machines** › **Isolation and login** in the app, or `agentyard host forward <machine> on|off`. With `--its-agentyard`, `host add` asks first, and that machine's own logins are used before this computer's.

What the server gets, over the ssh link:

- **A short-lived access token**, where the login has one. The server asks for the next one before it expires. **The refresh token never leaves this computer.**
- **The key itself**, where the login is one that doesn't expire: an API key, or Copilot CLI's GitHub token. If you change it here, the server gets the new one within minutes.

The copy is in your folder on the server, readable only by the account you use there. The agent itself holds only a placeholder, as here: the proxy that puts the real login in runs on the server. So agents go on working while this computer sleeps or is offline, for as long as the token lasts.

**Whoever can use that account, or has root on that machine, could read the copy.** If you don't want that on some machine, turn it off for it. Each agent there then signs in once in its own window, or uses another login you choose in its settings.

The copies are deleted when you turn it off, when the last agent there that uses them is removed, and when you remove the machine. If the machine can't be reached then, they go once it's linked again. A key that was on a server you no longer trust should be replaced at its provider. Each time a server gets a login, Activity records it, without the login.

When a login ends, sign in again on this computer: the server gets the new one by itself. The agent's page says which computer that is.

**For one agent** you can choose otherwise, in its settings:

- **Use the login that's on that machine.** It's the login of the account's owner there, and billed to them. In a folder of your own, agentyard never takes it unless you choose this.
- **Log in once in its window**, for that agent only.
- **An API key**, kept on this computer (that machine gets a copy) or kept on that machine.

A machine added with an earlier version keeps what it had. One with an older agentyard only knows Claude's sign-in: update it.

## The modes

| `auth: { <harness>: { … } }` | Means |
|---|---|
| (unset) | Reuse the login of that harness on the machine the agent runs on; in your own folder on another machine, the login of the computer that added it. With none, the start [asks you](#when-theres-no-login). An agent that has signed in in its own window (agy, Codex, Copilot CLI, pi) keeps that login |
| `mode: reuse` | Always the login of the machine the agent runs on, also when the agent has one of its own |
| `api_key: <ref>` | An API key from `keychain:…`, `env:…` or `file:…`, or `machine:<name>` for one kept on the computer that links to this machine. It wins over any reused login |
| `mode: forward` | The login on the computer that links to this machine, for any harness |
| `mode: login` | You log in once in the agent's terminal. That's a separate login of its own, kept in the agent's state, which never touches this machine's (not in dev containers) |

A repo's `.agentyard.yaml` can never set `auth`.

## SSH keys, for git over SSH

A sandboxed agent can push and pull over SSH with your own keys, without the keys entering its sandbox. In its settings, under **Access → SSH**, switch on **Use my SSH keys**, tick the keys it may use and list the servers it may log in to (`github.com` by default). In mesh.yaml that's:

```yaml
projects:
  site:
    path: ~/code/site
    ssh: { keys: [SHA256:…], hosts: [github.com] }
```

The keys come from the SSH agent of the machine the agent runs on: `ssh-agent` on Linux, the one macOS starts for you, or Windows' OpenSSH Authentication Agent. `ssh-add -l` lists them with their fingerprints. If a key isn't listed, add it (`ssh-add --apple-use-keychain ~/.ssh/id_ed25519` on a Mac, `ssh-add ~/.ssh/id_ed25519` elsewhere). On Windows the agent's service may need starting once, as an admin; the settings show the command.

Inside the sandbox, agentyard serves an SSH agent of its own, in front of yours:

- It lists only the keys you ticked.
- It signs only a login to one of the servers you listed. ssh tells the agent which server it's connected to (OpenSSH 8.9 or later), and agentyard checks that against the server's host key. GitHub's host keys are built in; for other servers it uses your `known_hosts`, so connect once from that machine first (`ssh -T git@your.server`) if the settings say the host key isn't known.
- It refuses everything else: other keys, other servers, signing anything that isn't a login, forwarding the agent on (`ssh -A`), and adding or removing keys.

Each signature, and each refusal, shows in Activity. Taking a key away in the settings stops it at once, without a restart. The agent's sandbox may reach those servers on its network (they join its allowlist); `git` uses this by itself, and `ssh -F /state/ssh/config` uses it for plain ssh.

With no isolation, an agent uses your SSH keys and settings directly, so there's nothing to set. A repo's `.agentyard.yaml` can't set `ssh`, and nor can an orchestrator.

## The first start on a new machine

Claude Code may stop at its own first-run screens the first time it runs on a machine: a theme, whether it trusts the folder, whether auto mode should be its default. The agent shows **blocked** until you've answered in its terminal; its state keeps the answers.
