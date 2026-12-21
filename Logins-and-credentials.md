Agents use the Claude login you already have. You don't create keys or tokens for them, and **an agent never holds your credential**, sandboxed or not.

## The default: reuse this machine's login

With `auth: {}` (the default), an agent reuses the login of the machine it runs on: the one `claude` on that machine uses. agentyard keeps a host-only copy of the current access token fresh, and:

- **In a sandbox,** the agent gets a placeholder in place of the token. When its request leaves the sandbox for Anthropic's API, the proxy swaps the real token in. The sandbox never sees it.
- **Without isolation,** the daemon runs a swap proxy on loopback. Claude gets the placeholder and `HTTPS_PROXY`; the proxy puts the real token in on the way to Anthropic, re-reading it on every request, so a token can rotate under a running agent. The proxy only serves the agent's own processes, its certificate can only vouch for the API hosts, and it scrubs the secret from any response that echoes it.

agentyard never refreshes the login itself and never touches the refresh token. When nothing has refreshed the login for a while, it asks you to run `claude` on that machine.

Any harness can use the swap: a credential is an env var, the hosts it may go to, and a secret.

## An API key instead

To use an API key for one agent (or for all, in `defaults:`), name where the key is. Never put the key itself in the file:

```yaml
projects:
  backend:
    path: ~/code/backend
    auth:
      claude: { api_key: keychain:anthropic }   # or env:ANTHROPIC_API_KEY, or file:~/.config/anthropic-key
```

The key gets the same treatment: a placeholder in the agent, swapped in on the way out.

## Codex: a reused ChatGPT login reaches only Codex's paths
- When a Codex agent reuses the host's ChatGPT login, the swap proxy puts the real token only on `chatgpt.com/backend-api/codex/...` and `chatgpt.com/backend-api/wham/...`. Any other path on chatgpt.com gets 403 from the proxy, and the token never reaches it. This holds for unisolated agents, gVisor and dev containers.
- In a microVM (smolvm), smolvm swaps the secret itself and can't limit it to paths. `agentyard spec` and the start's credentials step show a WARN line saying so. For an agent you don't trust that far, use `api_key` or `login` auth, or another isolation.
- `agentyard spec` shows a `paths` line for each credential that is limited this way.

## Copilot CLI: api.github.com is left alone
- An unisolated Copilot agent no longer has agentyard intercept api.github.com. `gh`, Go tools and anything else that ignores SSL_CERT_FILE work as before. Copilot is started with `COPILOT_GH_HOST=copilot.agentyard.invalid`, so it asks `api.copilot.agentyard.invalid`, which only agentyard answers (`/copilot_internal/...`, with the GitHub token added on the host). Every other path there is refused. The GitHub token never reaches the agent or api.github.com from it.
- Dev containers and gVisor: api.github.com is no longer on a Copilot agent's egress allowlist unless the agent uses login mode. Add it in the spec's egress if the agent needs `gh`.
- A Copilot agent started before the upgrade needs a restart to pick this up.
- New config: `auth.copilot.endpoint` (for example `https://api.business.githubcopilot.com`) picks the Copilot API endpoint for `api_key` (and reuse in a microVM). It used to always be individual. Only the githubcopilot.com endpoints are accepted.

## Agents on other machines

Nothing is copied between machines. An agent on another machine reuses **that** machine's login.

When that machine has no Claude login, it can **borrow short-lived tokens of this machine's login** instead. Adding the machine asks whether to; later, use the machine's sheet in the app (the gear on its sidebar group) or `agentyard host forward <machine> on|off`. Then the other machine's daemon asks this one, over the link, for an access token when it needs one:

- never the refresh token, which stays here;
- only while this machine is linked to it, and only for machines you've turned it on for; each answer is logged, without the token;
- the agent there never holds the token either: it's swapped in on the way out, as above;
- anyone with root on that machine could read the token until it expires (within hours).

One agent can ask for it too: `auth: { claude: { mode: forward } }`.

## The modes

| `auth: { claude: { … } }` | Means |
|---|---|
| (unset) | Reuse this machine's login |
| `mode: reuse` | The same, said explicitly |
| `api_key: <ref>` | An API key from `keychain:…`, `env:…` or `file:…` |
| `mode: forward` | Short-lived tokens of the login on the machine that links to this one |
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

Claude Code may stop at its own first-run screens (the theme, a login prompt) the first time it runs on a machine. Answer them once in the agent's terminal; its state keeps the answers.
