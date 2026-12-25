agentyard reads two files. The app edits them for you, keeping your comments and layout; you can also edit them by hand. A mistake is reported with its file, line and column, and a typo in a key gets a suggestion.

- **`~/.agentyard/mesh.yaml`**: yours. Which projects exist, how they're linked, and your policy. (`AGENTYARD_HOME` moves the whole folder, agentyard's Rex server in `rex/` included.)
- **`<project>/.agentyard.yaml`**: the repo's, checked in, optional. What the agent needs.

`agentyard spec <project>` shows the result for one agent, with where each value came from.

## How values combine

From weakest to strongest: `defaults:` in mesh.yaml, then the repo's `.agentyard.yaml`, then the project's own entry in mesh.yaml. A stronger value replaces a weaker one, except for `egress`, `ports`, `mcp` and `init`, which **add up** across the three. A mesh entry can drop hosts that your defaults or the repo ask for with `egress_remove: [...]`.

Some keys are **mesh.yaml only**, so a cloned repo can't grant itself anything: `peers`, `reads`, `mounts`, `ssh`, `auth`, `isolation`, `lifecycle`, `ephemeral`, `inbound`, `idle_timeout`, `approval_required`, `rex` and `tabs`.

## mesh.yaml

```yaml
version: 1

hosts:                          # other machines (see Other machines)
  devbox: { url: ssh://me@devbox, agentyard: ~/.agentyard-k3f9x2/bin/agentyard, home: ~/.agentyard-k3f9x2, forward_login: true }

defaults:                       # for every agent, unless overridden
  model: sonnet
  lifecycle: on-demand
  inbound: auto
  egress: [github.com]
  guardrails: { max_hops: 6, max_tasks_per_trace: 12, max_turns_per_task: 25 }
  forward_ports: auto           # auto | ask: see Ports

projects:
  backend:  { path: ~/code/backend, lifecycle: resident, description: "Go API; owns openapi.yaml." }
  frontend: { path: ~/code/frontend, reads: [backend] }
  infra:    { path: ~/code/infra, approval_required: true, isolation: vm }
  trainer:  { host: devbox }    # a project added on devbox, shown here as trainer@devbox

orchestrator:
  lead: { coordinates: [backend, frontend, trainer@devbox] }

peers:                          # who may send tasks to whom
  frontend: [backend]
  backend: [frontend, infra]

# a2a: { listen: 127.0.0.1:7841, clients: { webtool: { peers: [backend] } } }   # see A2A endpoint
```

### A project's entry

Any key from the repo spec below (written flat, without its section), plus:

| Key | Values | Means |
|---|---|---|
| `path` | a folder | The project. `~` works |
| `host` | a host name | The project lives on that machine (added there) |
| `description` | text | What other agents see about it |
| `reads` | project names | Their folders, read-only, at `/peers/<name>` |
| `mounts` | `[{ path, at, writable }]` | Folders of this machine shared into its sandbox: `path` here (`~` works), `at` inside, such as `/data` or `/home/agent/notes`. Read-only unless `writable: true`. Not `/workspace`, `/state`, `/peers` or a system folder. A change recreates its sandbox at the next start. With no isolation they don't apply: it reaches your folders at their own paths |
| `ssh` | `{ keys: [SHA256:…], hosts: [github.com] }` | Your SSH keys it may use, by fingerprint, for logins to those servers, through agentyard; the keys never enter its sandbox (see [[Logins and credentials]]) |
| `lifecycle` | `on-demand` (default), `resident` (**Always on** in the app), `ephemeral` | When it runs (see [[Projects and agents]]) |
| `ephemeral` | `{ max_parallel, base, keep_failed }` | Settings for `lifecycle: ephemeral`: workers at once, what each branch starts from (`head` or a ref), keep failed workers |
| `isolation` | `vm`, `gvisor`, `devcontainer`, `none` | Unset: the best the machine has (see [[Isolation]]) |
| `inbound` | `auto` (default), `ask`, `queue` | What a new task does while you're at its terminal (see [[Agents working together]]) |
| `approval_required` | `true`, `false` | Every task to it waits for your approval |
| `idle_timeout` | `off` (default), a duration such as `30m` | Stop it after that long idle, only if agentyard started it for a task and you never touched it |
| `auth` | `{ <harness>: { api_key: … } }` or `{ <harness>: { mode: … } }` | How it logs in. Unset: it reuses any login its harness has on the machine (see [[Logins and credentials]]) |
| `egress_remove` | hosts | Hosts to take off the allowlist that your defaults and the repo add up to. It can't take away what the agent needs to work: a host its coding agent itself needs, or a server its SSH keys are for. `agentyard spec` and the agent's settings in the app warn when an entry has no effect, and say why |
| `tabs` | `vm` (default), `host` | Whether a plain tab someone opens in the session with a Rex client becomes a sandbox shell |
| `rex` | `host` (default), `vm` | `vm`: the project's whole Rex session runs inside its VM |

### `hosts:`

| Key | Means |
|---|---|
| `url` | `ssh://user@host[:port]`. No url: accept its links, never dial it |
| `ssh_args` | Extra ssh arguments, such as `[-i, ~/.ssh/key]`. Your `~/.ssh/config` applies without them |
| `agentyard` | The agentyard command there (default: found on its login PATH). `host add` writes the one in your folder there |
| `home` | The agentyard home to use there: your own folder, `~/.agentyard-<id>` (default `~/.agentyard`). See [Other machines](Other-machines#your-own-folder-there) |
| `autostart` | `false`: don't start a daemon there when none runs (when a systemd unit owns it) |
| `forward_login` | `true`: its agents use this computer's logins (see [Logins and credentials](Logins-and-credentials#agents-on-other-machines)) |
| `id`, `as` | Written by `host add`: the id of the computer that links in under this name, and the name that machine knows this one by, when it isn't its own |

### `orchestrator:`

Each entry takes `coordinates:` (the projects it plans across) and any agent key: `description`, `model`, `harness`, `isolation`… See [[Orchestrators]].

### `peers:`

`agent: [agents it may send tasks to]`. Both directions need listing for a two-way link; `agentyard peer` and the app write both. Use `name@host` for agents on other machines.

## .agentyard.yaml (the repo's spec)

What widens the agent (another harness, looser permissions, MCP servers, hosts, ports, setup commands, tools, an image, more CPUs or memory) applies only once you've allowed it: the app and the command line ask at a start, and `agentyard approve <project>` shows it. See [[What an agent can change]].

```yaml
agent:
  harness: claude                  # claude | agy | codex | copilot | opencode | pi
  model: opus
  description: "Go/Postgres API service; owns the OpenAPI schema."
  permissions: skip                # skip | default | { allow: [Bash(go test:*), Read] }
  session: resume                  # resume | fresh
  land: current                    # current | branch
  instructions: |
    When another project asks for an API change, update openapi.yaml and reply with the diff.
  mcp:
    postgres: { command: [npx, -y, "@modelcontextprotocol/server-postgres", "postgresql://localhost/dev"] }
    linear:   { url: "https://mcp.linear.app/mcp" }

toolchain:                         # the template: it rebuilds only when this changes
  image: debian:trixie-slim
  init: ["apt-get install -y postgresql-client"]
  layers: [go@1.27.5]
  mcp_packages: ["@modelcontextprotocol/server-postgres"]
  harness_version: 2.1.351

resources:                         # applied when the VM is created
  cpus: 4
  memory: 4096                     # MB

access:
  egress: [proxy.golang.org, sum.golang.org, mcp.linear.app]
  ports: ["8080:8080"]             # host:guest

windows:                           # Rex windows besides the agent's own
  nvim: [nvim, .]
  shell: {}
  logs: { host: true, cmd: [tail, -f, log/dev.log] }
```

| Key | Means |
|---|---|
| `agent.harness` | The coding agent: `claude` (default), `agy`, `codex`, `copilot`, `opencode` or `pi`, in any isolation (see [[Harnesses]]) |
| `agent.model` | Its model |
| `agent.description` | What other agents see about it |
| `agent.permissions` | `skip` (default in a sandbox: the sandbox, the allowlist and checkpoints are the boundary), `default` (it asks before shell commands and edits, as far as the harness can: see [[Harnesses]]), or `{ allow: [rules] }` |
| `agent.session` | `resume` (default) continues the conversation at each start; `fresh` starts a new one |
| `agent.land` | `current` (default): commit on the current branch; `branch`: on a new `agentyard/<task>` branch |
| `agent.instructions` | Extra system-prompt text for its work with other agents. `CLAUDE.md` is still read as usual |
| `agent.mcp` | MCP servers, on top of the repo's own `.mcp.json`: `{ command: [...] }` or `{ url: ... }` |
| `toolchain.image` | The base image (default `debian:trixie-slim`) |
| `toolchain.init` | Setup commands, run once when the template is built (with open network) |
| `toolchain.layers` | Shared tool layers, `name@version` |
| `toolchain.mcp_packages` | npm packages preinstalled, so starting needs no npm egress |
| `toolchain.harness_version` | Pins the coding agent's version (part of the template) |
| `resources.cpus`, `resources.memory` | The VM's size, in CPUs and MB. Not enforced under gVisor |
| `access.egress` | Hosts the agent may reach. Everything else is refused |
| `access.ports` | `host:guest` port forwards, for a dev server |
| `windows` | `name: [cmd…]`, `{}` for a shell, `{ host: true }` (or `{ host: true, cmd: [...] }`) for one on your computer (mesh.yaml only: a repo spec can't run things on your computer) |

An API key is always a reference (`keychain:NAME`, `env:VAR`, `file:~/path`), never the key itself. A harness's login is set under `auth.<harness>`: `mode` (`reuse`, `api_key` or `login`), `api_key`, and for Copilot CLI `endpoint` (a business or enterprise githubcopilot.com API).
