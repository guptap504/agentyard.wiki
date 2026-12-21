Building agentyard from source, testing it, and releasing it. The design, and the proofs of concept behind it, are in [PLAN.md](https://github.com/guptap504/agentyard/blob/main/PLAN.md).

## Build

Go 1.27, and Node for the app.

```sh
make                 # bin/agentyard (this machine) and the Linux build that runs inside VMs
make linux           # bin/linux-{arm64,amd64}/agentyard, which Add a machine copies to Linux machines
make gui             # the app: bin/agentyard.app on macOS, bin/agentyard-gui elsewhere
```

The app (`gui/`) is its own Go module, so cgo and Wails stay out of the command line. A development build doesn't update itself. See `gui/README.md`.

To try a build without touching your own setup, give it a home of its own: `AGENTYARD_HOME` replaces `~/.agentyard` (`mesh.yaml`, templates, state, sockets, logs), and `AGENTYARD_REX_SERVER` (or `-S`) picks a Rex server other than your default one.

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

CI runs the unit tests on macOS, Linux and Windows. The integration tests never touch your default Rex server or `~/.claude`, and never read the Keychain: they need `AGENTYARD_CLAUDE_TOKEN_FILE`, a file holding an access token. The guest test builds its VM template first with `internal/guest/testdata/vm/build-template.sh`.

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

## Release

Push a tag `v<semver>`. `.github/workflows/release.yml` builds macOS (arm64, amd64), Linux (amd64, arm64) and Windows (amd64) with `scripts/release-build.sh`, then each installer with `scripts/release-installer.sh`:
- the dmg;
- the NSIS installer (`gui/build/windows/installer.nsi`);
- the AppImage (pinned appimagetool and runtime).

Every download also carries agentyard's static Linux builds, for agents' VMs and for Add a machine. The workflow then writes `latest.json` with `tools/release`, signs it with the `AGENTYARD_SIGNING_KEY` secret (an ed25519 key whose public half is in `internal/update`), and publishes the release. Running the workflow by hand only builds: nothing is signed or published.

The app installs only a `latest.json` signed by that key, and only an archive whose SHA-256 matches it. `AGENTYARD_UPDATE_URL` points the update check at a mirror; the signature must still verify.

## Layout

| Path | What |
|---|---|
| `cmd/agentyard` | The one binary: the CLI, the daemon, and the `guest` half that runs inside sandboxes |
| `internal/cli` | The commands. Tests run them with no terminal, home or daemon; golden files in `testdata/` |
| `internal/config`, `internal/spec`, `internal/detect` | The two config files (positioned errors, comment-preserving edits), each agent's resolved spec, template and spawn plan, and toolchain detection |
| `internal/daemon`, `internal/broker` | The daemon: drivers wired into the broker, which holds tasks, delivery, spawn and recovery, stops and persistence |
| `internal/driver/…` | The sandboxes (smolvm, gVisor, containers, the host) and Rex, with scripted fakes for tests |
| `internal/state`, `internal/screen` | An agent's state from hooks, Rex events and its screen |
| `internal/harness`, `internal/layer`, `internal/template` | The harness adapters (Claude Code, agy), the shared tool layers, and template builds |
| `internal/creds`, `internal/swapproxy`, `internal/relay` | Logins: the host login's token, the credential swap, and the relay into sandboxes with no network |
| `internal/link`, `internal/a2a`, `internal/control` | The links between machines over ssh, the A2A endpoint, and the control socket the CLI and app use |
| `internal/audit`, `internal/checkpoint`, `internal/clean`, `internal/disk` | The audit log and persisted state (SQLite), checkpoints, `clean`, and disk checks |
| `internal/rexattach`, `internal/attachui` | Attaching a terminal to a Rex session, for `agentyard attach` and the app |
| `internal/setup`, `internal/update` | First-run setup (pinned smolvm, Rex and gVisor, installed as you) and the app's self-updater |
| `gui/` | The desktop app: Wails v3, React, shadcn/ui on Base UI, and the terminal (wterm on Ghostty's core) |
| `e2e/`, `skeleton/` | The end-to-end harness, and the walking skeleton it grew from |
| `site/`, `scripts/`, `tools/release` | The landing page, the release build, and the release manifest |
