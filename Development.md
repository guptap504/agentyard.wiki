Building agentyard from source, testing it, and releasing it. The design, and the proofs of concept behind it, are in [PLAN.md](https://github.com/guptap504/agentyard/blob/main/PLAN.md).

## Build

Go 1.27, and Node for the app's canvas.

```sh
make                 # bin/agentyard (this machine) and the Linux build that runs inside VMs
make linux           # bin/linux-{arm64,amd64}/agentyard, which Add a machine copies to Linux machines
make desktop         # the app: bin/agentyard-desktop
make desktop-run     # the app on a mesh of its own, in ~/.cache/agentyard-desktop-dev
make desktop-down    # stops that mesh's daemon and agents
```

The app (`desktop/`) is its own Go module, so MyGo stays out of the command line. It uses no cgo, so it builds for every platform from any of them. A development build doesn't update itself. See `desktop/README.md`, and `desktop/ui/GUIDE.md` for writing UI. The old app (`gui/`, on Wails) is still in the repository and goes with the release that ships the new one; `make gui` builds it.

To try a build without touching your own setup, give it a home of its own: `AGENTYARD_HOME` replaces `~/.agentyard` (`mesh.yaml`, templates, state, sockets, logs), and a home of its own runs a Rex server of its own, under `$AGENTYARD_HOME/rex`. `AGENTYARD_REX_SERVER` (or `-S`) names another Rex server, for tests.

```sh
export AGENTYARD_HOME=$(mktemp -d)
bin/agentyard add ~/code/backend
bin/agentyard add ~/code/frontend --peer backend
bin/agentyard open frontend
```

## Test

```sh
go vet ./... && go test -race ./...
go test ./internal/cli -update      # rewrite the golden files after an intended output change
AGENTYARD_IT=1 AGENTYARD_CLAUDE_TOKEN_FILE=… go test -count=1 -run IT ./...   # real smolvm, throwaway Rex servers, real Claude
```

`make desktop-check` vets, tests and builds the app, and `make canvas-check` runs the canvas in this system's web view. The app's tests run it whole, without a screen, on a fake daemon; `desktop/uitest/monkey` presses everything at random to break it.

CI runs the unit tests on macOS, Linux and Windows. The integration tests never touch your own Rex server or `~/.claude`, and never read the Keychain: they need `AGENTYARD_CLAUDE_TOKEN_FILE`, a file holding an access token. The guest test builds its VM template first with `internal/guest/testdata/vm/build-template.sh`.

### End to end

`e2e/` runs the main scenario through the real binary: frontend's agent asks backend's for an API change, backend makes it and replies, and frontend carries on. `agentyard up` starts backend, `agentyard open frontend` starts frontend, and a script types the one prompt into frontend's window. Everything is throwaway: its own home (`/tmp/e2e-sm`), copies of the fixture projects, and a Rex server of its own.

```sh
make
export AGENTYARD_CLAUDE_TOKEN_FILE=~/path/to/access-token
e2e/setup.sh                       # Rex server, home, mesh.yaml, fixtures
AGENTYARD_HOME=/tmp/e2e-sm bin/agentyard build
e2e/series.sh run 3                # three runs in a row: down, reset, up, open, the prompt, watch until it passes
e2e/run.sh slow1 base-slow         # a delegation of over 2 minutes
e2e/run.sh kill1 base --action kill-exec --after 15         # kill backend's agent mid-task: it's re-delivered
e2e/run.sh close1 base --action close-window --after 15     # close backend's window mid-task: fails back as stopped
e2e/run.sh restart1 base-slow --action restart-daemon --after 15   # restart the daemon mid-task: the task survives
e2e/down.sh                        # stop everything and delete the e2e VMs
```

`e2e/watch.py` decides pass or fail from `agentyard status --json`, `list` and `log`, and `e2e/collect.sh` keeps the evidence of each run in `e2e/logs/<run>/`.

| Run | What | Delegation | Result |
|---|---|---|---|
| run1–3 | the scenario, three times in a row | 43 s, 42 s, 30 s | pass ×3 |
| slow1 | a delegation of over 2 minutes: Claude moved the call to the background, and the reply started a turn by itself | 142 s | pass |
| kill2 | backend's agent killed 15 s into the task: relaunched with its conversation and the task in 0.2 s | 43 s | pass |
| close1 | backend's window closed 15 s into the task: the task failed back as "stopped by user", and nothing respawned | — | pass |
| restart1 | the daemon killed 15 s into the task and started again: the task reloaded, and both agents were adopted | 137 s | pass |

## Notes for contributors

### Starting a process

Every child process starts through `internal/proc` (`proc.Command`, `proc.CommandContext`, `proc.Hide`). A guard test, `internal/proc/guard_test.go`, fails on any other `exec.Command`, `exec.CommandContext`, `exec.Cmd{}`, `os.StartProcess`, `syscall.StartProcess` or `syscall.ForkExec` outside `internal/proc/proc.go`.

The rule, on Windows: a child gets `CREATE_NO_WINDOW` only when the process starting it has no console (`GetConsoleCP` fails: the app, a detached daemon). A process with a console (a terminal, a ConPTY pane, the daemon's hidden console) passes it down, so `agentyard attach`, a guest launch in an agent's window and a harness's login stay interactive. Flags a call site already set are kept. The daemon starts with `CREATE_NO_WINDOW`, not `DETACHED_PROCESS`, so it has a hidden console its children share; a detached daemon had none, and each console program it ran opened a window of its own.

PowerShell host installs set `$ProgressPreference = 'SilentlyContinue'`. Never pass `-WindowStyle Hidden`: when PowerShell shares your console, it hides your terminal.

### Download progress

A progress event can carry `bytes: {done, total}` (a total of 0: the size isn't known, and the bar is indeterminate). Ticks are `info` events, at most 10 a second and on each whole percent; the event hub keeps none in its history, and the field is left out when there's no count, so older readers and writers work unchanged. The machine link passes it on.

Real numbers come from the download's Content-Length (smolvm, Rex, gVisor, the devcontainer CLI, Node), the layers' sizes through the registry transport (gVisor image pulls), the release asset (app updates), and a HEAD of the package URL a harness's adapter gives (`HostInstall.Package`; `HostInstall.Download` is a glob of where its install script downloads, and setup measures that file as it grows). VM image pulls, template builds, devcontainer and docker builds, Claude's own installer and layer fills inside a VM have no numbers.

### Host logins

Each harness adapter's `HostLogin.Find` reads the host's login through `harness.HostEnv` (`internal/creds/hostenv.go`): files, the OS credential store (`security` on macOS, `secret-tool` on Linux, `CredReadW` on Windows), the user's login-shell environment (read anew at a start; on Windows, the variables as Windows stores them for new programs), and the harness's helper commands. Find follows the harness's own order and says what it found (`LoginMeta.Kind`, `From`), never a value. No adapter reads another harness's files. Not yet checked live on Windows: the Credential Manager blobs and target names per harness, `cmd /c` helpers, and Claude Code's managed-settings path.

### The app's MyGo

The app is on [MyGo](https://github.com/egoist/mygo), v1.0.0-beta.15, kept in `desktop/third_party/mygo` with our patches. `PATCHES.md` there lists each one, why it's there, and when it can go. `import.sh` brings in a new version.

- **The terminal's library**, libghostty-vt, is built by `desktop/term/natives` from a pinned Ghostty commit, and published as a pre-release of this repository. The app comes with it and refuses one whose hash isn't in its manifest.
- **The canvas** (`desktop/ui/canvas/page`, Excalidraw) is the only page in a web view. `desktop/web` shuts it in: its own scheme and content policy, no calls into Go, no permissions, downloads or navigation. Keep it that way: agents write what it shows.

## Release

Push a tag `v<semver>`. `.github/workflows/release.yml` builds every platform with `desktop/packaging`, which uses MyGo's `mygo build` (`desktop/mygo.json`), checks the files, and publishes the release, a draft until all of it is up:

- `agentyard-darwin-arm64.dmg`, `agentyard-darwin-amd64.dmg`;
- `agentyard-windows-amd64-setup.exe`. It closes the app's window and leaves agents running. The uninstaller runs `agentyard guest uninstall`: hidden plumbing that stops agentyard as `down` does, then ends what's left of this install's own processes. `--purge` ("Also remove agentyard's data") removes the home, only if it is one;
- `agentyard-linux-amd64.AppImage`, `agentyard-linux-arm64.AppImage`;
- `update-<platform>.json` with the update files, signed with the `AGENTYARD_SIGNING_KEY` secret (an ed25519 key), and `SHA256SUMS`.

Every download also carries agentyard's builds for the machines and VMs it sets up. Notes written by hand go in `.github/release-notes/v<version>.md`. Running the workflow by hand only builds: nothing is signed or published.

- **The app reads `update-<platform>.json` of the repository's latest release** and installs only what the release key signed. So every other release there, such as the terminal's libraries, must be a pre-release.
- **There's no `latest.json` any more**, so 0.8.5 and earlier don't find new releases: they need one install by hand.
- **The macOS signature is ad hoc**, new with each version, so macOS asks again for Screen Recording and Accessibility after an update. `AGENTYARD_CODESIGN_IDENTITY` signs with a certificate instead.
- To try packaging: `cd desktop && go run ./packaging build -version 0.9.0 -platform linux/amd64` leaves the installers in `desktop/dist/release` (macOS needs a Mac, Windows `makensis`).

## Layout

| Path | What |
|---|---|
| `cmd/agentyard` | The one binary: the CLI, the daemon, and the `guest` half that runs inside sandboxes |
| `internal/cli` | The commands. Tests run them with no terminal, home or daemon; golden files in `testdata/`. `uninstall.go` holds the one stop that `down`, the app's Stop agentyard… and the Windows uninstaller share |
| `internal/proc` | Starting child processes (hidden on Windows when there's no console) |
| `internal/config`, `internal/spec`, `internal/detect` | The two config files (positioned errors, comment-preserving edits), each agent's resolved spec, template and spawn plan, and toolchain detection |
| `internal/daemon`, `internal/broker` | The daemon: drivers wired into the broker, which holds tasks, delivery, spawn and recovery, stops and persistence. `internal/broker/savedtabs.go` records an agent's tabs and reopens them |
| `internal/driver/…` | The sandboxes (smolvm, gVisor, containers, the host) and Rex, with scripted fakes for tests. `internal/driver/rex/own.go` supervises agentyard's own Rex server, and `outage.go` holds the one shared wait while it's down |
| `internal/rexhome` | Names agentyard's own Rex server: its address, folder, socket or pipe name, settings, and the `server.json` the daemon writes |
| `internal/state` | An agent's state from its hooks, its own status (OSC 7501 or its title), Rex events and your keys; never its screen |
| `internal/harness`, `internal/layer`, `internal/template` | The harness adapters (Claude Code, agy, Codex, Copilot CLI, OpenCode, pi), the shared tool layers, and template builds |
| `internal/creds`, `internal/swapproxy`, `internal/relay` | Logins: the host login's token, the credential swap, and the relay into sandboxes with no network |
| `internal/link`, `internal/a2a`, `internal/control` | The links between machines over ssh, the A2A endpoint, and the control socket the CLI and app use |
| `internal/audit`, `internal/checkpoint`, `internal/clean`, `internal/disk` | The audit log and persisted state (SQLite), checkpoints, `clean`, and disk checks |
| `internal/rexattach`, `internal/attachui` | Attaching a terminal to a Rex session, for `agentyard attach` and the app |
| `internal/setup`, `internal/update` | First-run setup (pinned smolvm, Rex and gVisor, installed as you) and the release key |
| `internal/signin` | What to say and do when an agent has no login to start with |
| `internal/vcs`, `internal/gitsafe`, `internal/projectfs` | The app's git and files in a project's folder, where nothing the repo names is run |
| `desktop/` | The desktop app, on MyGo: `core/` (the app without a screen), `native/` (the system), `ui/` (a package per feature), `term/` (the terminal on Ghostty's library), `web/` (the canvas's web view), `packaging/` |
| `gui/` | The old app, on Wails v3 and React |
| `e2e/`, `skeleton/` | The end-to-end harness, and the walking skeleton it grew from |
| `site/` | The landing page. A push to `main` that changes it publishes it |
| `scripts/`, `tools/release` | The old app's release build and manifest |
