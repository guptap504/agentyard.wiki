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

## The first start on a new machine

Claude Code may stop at its own first-run screens (the theme, a login prompt) the first time it runs on a machine. Answer them once in the agent's terminal; its state keeps the answers.
