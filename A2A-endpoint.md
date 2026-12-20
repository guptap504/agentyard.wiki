Tools and agents outside agentyard (another A2A agent, a web tool, a script, CI) can find the mesh's agents and send them tasks over HTTP, on this computer. It speaks **A2A 1.0**, with the JSON-RPC binding.

It's off until `mesh.yaml` has an `a2a:` section. The daemon picks up a change within seconds.

```yaml
a2a:
  listen: 127.0.0.1:7841          # loopback only, unless allow_remote: true
  # token: env:VAR | file:PATH | keychain:SERVICE   (default: generated into ~/.agentyard/secrets/a2a-token)
  clients:
    webtool: { peers: [backend] }                     # webtool may send tasks to backend
    ci:      { peers: [backend], token: env:CI_A2A }  # a client can have its own token
  # cors: [http://localhost:3000]                     # browser origins allowed (none by default)
  # limits: { requests_per_minute: 60, burst: 20, max_body_kb: 256, max_streams: 4, max_open_tasks: 10 }
```

`agentyard a2a status` shows the address, the clients and their peers, where the token comes from, the limits, and a `curl` line to try. `agentyard a2a token` prints the token (`--client C` for a client's own).

## Trying it

```sh
TOKEN=$(agentyard a2a token)
curl -s -H "Authorization: Bearer $TOKEN" \
  http://127.0.0.1:7841/agents/backend/.well-known/agent-card.json

curl -sN -H "Authorization: Bearer $TOKEN" -H 'A2A-Version: 1.0' -H 'Content-Type: application/json' \
  http://127.0.0.1:7841/agents/backend \
  -d '{"jsonrpc":"2.0","id":1,"method":"SendStreamingMessage","params":{"message":{"role":"ROLE_USER","messageId":"m1","parts":[{"text":"Add a /healthz endpoint."}]}}}'
```

## What it serves

- **Methods:** `SendMessage` (blocking by default; `configuration.returnImmediately` returns the task at once), `SendStreamingMessage` (server-sent events: the task, a status update per step, the reply as the artifact `reply`, then the final status), `GetTask`, `CancelTask`, `ListTasks`, `SubscribeToTask` and `GetExtendedAgentCard`. A2A 0.3 method names get an error naming the 1.0 one. Push notifications aren't served.
- **Discovery:** each agent's card is at `/agents/<name>/.well-known/agent-card.json`, and its endpoint is `POST /agents/<name>`. The mesh card at `/.well-known/agent-card.json` is a router at `POST /`, with one skill per agent, routing by `metadata.agent`. A client only sees the agents in its `peers`.

## A task from outside is an ordinary task

It comes from `http:<client>`, whose `peers` are what it may reach. The receiving agent's `inbound` policy, `approval_required`, the guardrails, `pause`/`kill` and checkpoints all apply, and the audit log records the client.

The task id is agentyard's (`t-7`), and `contextId` is its trace: send the same `contextId` to group tasks. The reply is the final status message plus an artifact: the summary as text, and `{files, commit, branch, tests, deviations, breaking}` as data.

## Safety

- A bearer token on every call, compared in constant time and never logged. Bad tokens are audited and rate limited.
- Loopback only, and a `Host` check against DNS rebinding, unless `allow_remote: true`.
- Per-client caps on request rate, body size, open streams and open tasks.
- No CORS unless `a2a.cors` lists the origin; any other browser origin is refused.
