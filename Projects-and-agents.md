An **agent** is a coding agent (Claude Code, or agy) bound to one project folder. It runs in that project's sandbox and in that project's Rex session.

**One folder, one agent.** A folder that's already a project can't be added again, from the app, the command line or an orchestrator: agentyard says which project it is.

**Names are unique in a home.** No two agents in one agentyard home may share a name. Two homes on one machine may each have an `api`: an agent's sandbox is named after it, and every home but the default one (`~/.agentyard`) starts its sandboxes' names with its own short prefix, so `api` runs in `api-agent` there and in, say, `ay3f9c2a-api-agent` in `$AGENTYARD_HOME`. The same goes for your own folder on another machine (see [[Other machines|Other-machines#your-own-folder-there]]).

**Machines may repeat names.** An agent's name is its own machine's: `api` is always this computer's, and `api@devbox` is another machine's, in `mesh.yaml`, in every command and in the app. A bare name still works in a command while only one machine has it; with two, agentyard says which to write. A machine can't have the name of an agent. A new agent can't be called `mesh`, or have two dashes in a row in its name.

This is since 0.9.1. **Update** a machine from [[Machines|Other-machines]] to list agents that 0.9.0 left out because their names were taken here. 0.9.0 can't read a `mesh.yaml` that lists two agents of one name.

## Two config files

| File | Whose | What it says |
|---|---|---|
| `~/.agentyard/mesh.yaml` | Yours, personal | Which projects exist and where, who may message whom (`peers`), what each may read (`reads`), how each logs in (`auth`), and your policy: `lifecycle`, `isolation`, `inbound`, `approval_required`… |
| `<project>/.agentyard.yaml` | The repo's, checked in (optional) | What the agent needs: harness and model, MCP servers, toolchain, resources, egress, windows. |

A project doesn't need an `.agentyard.yaml`: adding it writes what agentyard detects into your `mesh.yaml` entry. A mesh entry can override any key of the repo's spec.

**A repo can never grant itself access.** It can't set `peers`, `auth`, `reads`, `isolation` or your policy keys, so cloning a repo with a hostile `.agentyard.yaml` can't link it to your other agents or lower its sandbox. What it does ask for, such as hosts, MCP servers or setup commands, applies only once you've said yes to it, when you add the project or at a start (see [[What an agent can change]]).

`agentyard spec <project>` shows the resolved settings, with where each value came from. [[Configuration]] lists every key.

## When agents start and stop

`lifecycle` in the agent's mesh entry (in the app: Settings › Agent › Runs):

- **`on-demand`** (the default): it starts when you open it, or when a task arrives for it.
- **`resident`** (**Always on** in the app): `agentyard up`, and **Start the always-on agents** in the app, start it, and an idle timeout never stops it. Use it for agents others rely on.
- **`ephemeral`**: a fresh worker per task, each in its own VM with its own clone of the project on a new branch. `ephemeral: { max_parallel: 3, base: head, keep_failed: false }` sets how many run at once, what each branch starts from, and whether a failed worker is kept for you to look at. `agentyard discard <project>#<task>` removes one now. Workers need a microVM.

A new agent starts as soon as you add it in the app.

**agentyard never stops an agent on its own.** Only you do: Stop in the app, `agentyard stop`, `agentyard down`, closing the agent's own window, or `/exit` in it. Stopping or restarting the daemon leaves every agent running; the next daemon adopts them. `agentyard down` also stays in force: nothing starts agentyard again until you do. The one exception to agents running on is opt-in: `idle_timeout: 30m` stops an agent that agentyard started for a message and that you never touched, once it's been idle that long.

A stop fails the agent's in-flight tasks back to their senders, as "stopped by user".

**Stopping or restarting an agent that's still starting** (building its template, booting its VM) cancels that start. A stop puts down whatever the start got to, its VM included, and the agent stays stopped. A restart, or a start after the stop, begins again from its spec.

## Sessions are persistent

Every agent's windows are terminals in a Rex session, held by agentyard's own Rex server (one per agentyard home, see [[Install|Install#agentyards-rex-server]]), not by the app. Quit the app or restart the daemon, and the agent, its shells and whatever runs in them carry on. Reopen the app (or `agentyard attach`) and they're where you left them. If the Rex server itself stops, the daemon starts it again, and each agent's harness is relaunched to continue its conversation.

### Tabs come back

When an agent stops and starts again, its tabs come back as they were: the same order and names, the same tab in focus, each in the folder it was in. That holds after a VM or sandbox stop, a stop and start of an agent without isolation, `agentyard down`, and a daemon or Rex server restart.

- A shell comes back as a fresh shell in its folder. In a sandbox, that's the folder inside the sandbox.
- A tab that ran a command comes back as a shell in its folder, and its first line says what ran there. agentyard never runs the command again on its own, because it might have side effects. A `windows:` entry in the project's spec opens as the spec says.
- What was on screen isn't kept: a reopened tab is a new one.
- A tab on your computer (`shell --host`, a `host: true` window) of a sandboxed agent comes back on your computer. Such tabs aren't in the sandbox, so they usually stay open through a stop.
- A tab you closed while the agent ran stays closed, and so does every tab if you closed the whole session. Removing an agent forgets its tabs.

Activity says "reopened 3 tabs as they were when it stopped", with their names.

Claude Code's conversation lives in the agent's state folder (`~/.agentyard/state/<project>`), so a restart continues it (`--continue`). `session: fresh` in the spec starts a new conversation each time instead. `agentyard reset <project> --yes` wipes the state: logins and history.

## States

| State | Means |
|---|---|
| `building` | Its template is being built, before its first start |
| `starting` | Coming up, step by step (the Activity page and `agentyard events` show each step) |
| `idle` | At its prompt, waiting |
| `working` | In a turn |
| `waiting` | At its prompt, with background tasks still running |
| `blocked` | A permission prompt, a question or a dialog is on screen: it needs you |
| `error` | It failed to start, or its last turn failed; the reason says what to do |
| `stopped` | Not running |
| `unknown` | The daemon isn't running or just restarted, so it hasn't heard from the agent yet |

**⌘J** in the app goes to the next agent that needs you.

## Every tab runs in the sandbox

Claude runs on Linux in the project's sandbox, so the other tabs of its session do too: `agentyard shell <project>`, ⌘T in the app, the spec's `windows:`, and a plain tab someone opens in the session with a Rex client (agentyard swaps it for a sandbox shell before you type). That way a shell you open sees exactly what the agent sees.

Each of these is a login shell: the sandbox user's own shell (its passwd entry, not always bash), with its startup files read, so PATH, nvm, pyenv and the like are set as in a terminal there. A command given to a tab (`agentyard shell <project> -- cmd`, `windows:`, or an agent's `agentyard_open_tab`) runs inside that login shell, after the tab prints it. On a Mac or Linux host without a sandbox it's your own login shell. On Windows a command gets your account's environment as it is.

When you want a shell on your own computer instead:

- `agentyard shell <project> --host`: a shell in the project folder on your computer;
- a window with `host: true` in `windows:` (for example `logs: { host: true, cmd: [tail, -f, log] }`);
- `tabs: host` on the project in `mesh.yaml`, which stops agentyard swapping such plain tabs.

An orchestrator has no folder of its own, so its `--host` shell opens in your home folder.

`rex: vm` (in `mesh.yaml` only) goes further: the project's whole Rex session lives on a Rex server inside its VM, so every tab is a Linux shell from the start.

## The shell's environment

Before each start, agentyard gives the agent the environment a terminal in its folder would have. It runs the login shell there once, with no terminal attached, so it reads the shell's startup files (`~/.zshrc`, `~/.bashrc`, `config.fish` and the rest). Then it runs the shell's prompt hooks, which is how direnv, mise and similar tools load a folder's settings. Claude starts with the result, so `PATH`, version managers, and the variables from an allowed `.envrc` are the same as in your terminal.

- **With no isolation** it's your own shell on your computer (zsh, bash, fish or sh; on Windows every program already gets your environment).
- **In a sandbox** it's the sandbox's shell (bash) in `/workspace`, as the agent user, the same shell its tabs open. To load an `.envrc` there, install direnv in the sandbox and add its hook to the sandbox's `~/.bashrc`; put both in the agent's `init` so a rebuilt VM has them too:

  ```yaml
  init:
    - apt-get install -y direnv
    - echo 'eval "$(direnv hook bash)"' >> /home/agent/.bashrc
  ```

  Running the repo's `.envrc` in the sandbox needs no `direnv allow`, since the sandbox is there to run the repo's code.

agentyard's own settings always win: its variables, its proxy, and the Claude login it chose. A key exported in a startup file doesn't replace it. It's read again at every start, so changes apply at the next restart. Activity shows what was read and how long it took, or why the agent started without it: a startup file that takes more than 5 seconds, exits, or uses a shell agentyard can't read (such as nu or xonsh).

## What an agent can do to itself

Every agent's harness gets tools for its own agent, beside the `a2a_*` ones:

- `agentyard_restart`: restart itself, for example to pick up a changed setting or MCP server. The harness starts again with `--continue`, so its conversation carries on.
- `agentyard_stop`: stop itself. Its current task goes back to whoever sent it.
- `agentyard_open_tab`: open a tab in its session, running a command or a shell. It runs in the same sandbox and folder as the agent, so a dev server, a watcher or a long build keeps going beside it. You see the tab in the app. The tab first prints the command it runs (`$ npm run dev`), so you can tell what it is. Its output stays readable after the command ends, until the agent closes the tab. The agent is asked to watch the tab in the background, where its harness can, so it sees errors and the end without being told.
- `agentyard_read_tab`: list its tabs and read one's output as text. `scroll` reads further back.
- `agentyard_close_tab`: close a tab it opened. Its own tab and the tabs you opened are yours to close.

A stop or restart happens a few seconds after the tool returns, so the harness gets the result first. A restart that would replace its VM still waits for your approval. Each call takes a reason, shown in Activity under the agent's name. An agent can't use these on its peers: that's for you and for [[Orchestrators]].

## Toolchains and templates

Each sandbox starts from a **template**: a Debian base with git, curl, ripgrep, make, a C toolchain (`build-essential`) and vim, plus what the project needs. Adding a project detects that from its files:

| Files | Gets |
|---|---|
| `go.mod` | Go, at the `toolchain` line's version, else the newest patch of the `go` line |
| `package.json` (and `.nvmrc`, `.node-version`, `engines`, `packageManager`) | Node, and pnpm, yarn or bun from the lockfile |
| `pyproject.toml`, `requirements.txt`, `uv.lock`, `environment.yml` | Python, through **uv**, **pyenv** or **conda** (conda for an `environment.yml`, else uv, unless you pick) |
| `Cargo.toml` (and `rust-toolchain.toml`) | Rust, with rustfmt and clippy |
| `Gemfile`, `pom.xml`, `build.gradle`, `CMakeLists.txt` | Ruby, Java with Maven, CMake |

Go, Node, Python, Rust and Claude Code itself come as **tool layers**: read-only folders filled once per version and shared by every agent that uses them, so ten Go projects don't hold ten copies of Go. Agents with the same toolchain share one template too.

In the app, the toolchains are checkboxes when you add a project and in Settings › Advanced. From the command line, `agentyard detect <project>` shows what detection would change, and `--apply` writes it. Detection also adds the hosts each package manager needs to the agent's egress allowlist (`proxy.golang.org`, `registry.npmjs.org`, `pypi.org`…).

The first start with a new template builds it, about a minute plus downloads. `agentyard build` builds missing templates ahead of time.

## When a VM restarts

Changing an agent's settings never restarts it. Its page shows what changed above the terminal, and **Restart** applies it.

A restart restarts only the agent (Claude, with its conversation) in the same VM, so shells and whatever runs in them carry on. The VM itself is replaced only when something it was created with changed:

- its template: the image, the setup commands, MCP packages, the harness version;
- its VM settings: folders, network, ports, tool layers, CPUs, memory.

Replacing it closes its shells and loses anything installed outside `/workspace` (the project folder). The app says so and asks first.

## Removing a project

**Remove from agentyard…** in the app, or `agentyard remove <project>`, stops the agent, closes the terminals open in its session, and takes it out of `mesh.yaml`. The app says first which terminals close and what runs in them.

It leaves the sandbox, the saved state (history, logins) and the template. Adding the folder again picks them up, and `agentyard clean` lists what nothing uses. To delete them at once, tick **Also delete its …** in the app, or use `--purge`. The project folder itself is never touched.

A project on another machine is removed there and here. `agentyard remove <project> --here` only takes it off this computer's list: there it stays, and runs on.

**If you moved the project's folder,** you don't need to remove it: its page offers **Choose where it is now…**. For one on another machine, change its `path:` in the `mesh.yaml` there.
