Download the app from the [latest release](https://github.com/guptap504/agentyard/releases/latest). There's nothing else to install: the first time it runs, it sets the computer up as you, with no root.

| Platform | File | Notes |
|---|---|---|
| macOS, Apple silicon | `agentyard-darwin-arm64.zip` | Move `agentyard.app` to Applications before you open it. It isn't notarized yet: the first time, right-click it and choose **Open**. |
| macOS, Intel | `agentyard-darwin-amd64.zip` | The app runs, but microVMs need Apple silicon. Agents use a dev container or no isolation instead. |
| Linux, x86-64 | `agentyard-linux-amd64.zip` | Needs GTK 4 and WebKitGTK 6 (`libgtk-4-1` and `libwebkitgtk-6.0-4` on Ubuntu). |
| Linux, arm64 | `agentyard-linux-arm64.zip` | The same. |
| Windows, x86-64 | `agentyard-windows-amd64.zip` | A preview: the app starts, but agents don't run on Windows yet. Windows may warn that the app isn't signed. |

A Linux machine you only reach over ssh doesn't need the app at all: the app sets it up for you (see [[Other machines]]).

## What happens the first time

Opening the app starts agentyard's **daemon**, the background program that runs the agents. The daemon starts the **Rex server** if none is running. The first daemon start also runs **setup**, as your user:

- **smolvm and Rex.** If the pinned versions are already installed (Homebrew's smolvm, Rex.app), it uses them. Otherwise it downloads them into `~/.agentyard/runtime` and checks their pinned checksums (and, on macOS, their signatures).
- **The sandbox check.** It looks for what this computer can run: microVMs need Hypervisor.framework (a Mac with Apple silicon) or a `/dev/kvm` you can open (Linux). On Linux without one it installs gVisor (about 77 MB) into `~/.agentyard/runtime/gvisor`. [[Isolation]] explains the options.
- **Claude Code.** In a sandbox, Claude Code comes as a shared, read-only layer. With no sandbox, it uses the `claude` you have, or installs one with Anthropic's installer into `~/.local/bin`.

Setup never runs anything as root. When an admin step would unlock a sandbox (joining the `kvm` group, say), the app shows the exact command with a **Copy** button, and you run it yourself.

The first time an agent starts on a computer, Claude Code may show its own first-run screens (theme, login). Answer them once in the agent's terminal.

From a terminal, `agentyard setup --check` shows what's there and changes nothing; `agentyard setup` runs setup now.

## Logging in

agentyard uses the Claude login you already have on that computer. Nothing to copy, and no API key needed. If you aren't logged in, run `claude` once in a terminal and log in. [[Logins and credentials]] has the details, including how an agent uses the login without ever holding it.

## Updates

An app installed from a release checks for a new version when it starts and every 6 hours. It downloads the update in the background, then shows **Restart to update** at the bottom of the sidebar. The daemon's menu at the bottom of the sidebar also has **Check for updates**.

- It installs an update only if the release's manifest is signed by the release key and the download's SHA-256 matches it.
- Restarting swaps in the new app, relaunches it and restarts the daemon. **Agents keep running.**
- On macOS, move the app out of Downloads first: macOS runs a downloaded app from a read-only copy, which can't be updated.

## Running the daemon at login

The app starts the daemon when it opens, and the daemon keeps running when you quit the app. To have it start when you log in, without opening the app:

```sh
agentyard service install     # launchd on macOS, systemd --user on Linux
agentyard service status
agentyard service uninstall
```

## The command line

The `agentyard` command comes with the app. To use it in a terminal, link it onto your PATH:

```sh
# macOS
ln -s /Applications/agentyard.app/Contents/MacOS/agentyard ~/.local/bin/agentyard
# Linux: it's next to the app, in the agentyard/ folder from the zip
ln -s ~/apps/agentyard/agentyard ~/.local/bin/agentyard
```

(Any folder on your PATH works in place of `~/.local/bin`; the Linux path is wherever you unzipped it.) See [[Command line]].

## Building from source

You need Go 1.27, and Node for the app.

```sh
git clone https://github.com/guptap504/agentyard && cd agentyard
make            # bin/agentyard
make gui        # bin/agentyard.app on macOS, bin/agentyard-gui elsewhere
```

A build made this way doesn't update itself.

## Uninstalling

1. In a terminal, `agentyard down` stops every agent and the daemon.
2. For each project, `agentyard remove <project> --purge` deletes its VM and its state (logins, conversation history).
3. `agentyard clean --yes --seeds` removes the templates and caches nothing uses any more.
4. Delete the app, and `~/.agentyard`. If you ran `agentyard service install`, run `agentyard service uninstall` first.

Your project folders are never touched.
