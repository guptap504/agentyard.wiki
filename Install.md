Download the app from the [latest release](https://github.com/guptap504/agentyard/releases/latest). The first time it runs, it sets the computer up as you, with no root.

**Coming from 0.8.5 or earlier?** Install this version once by hand: see [below](#from-085-or-earlier).

| Platform | File | Notes |
|---|---|---|
| macOS 13 or later, Apple silicon | `agentyard-darwin-arm64.dmg` | Open it and drag agentyard to Applications. It isn't notarized yet: the first time, right-click the app and choose **Open**. If macOS still refuses, allow it in System Settings › Privacy & Security. |
| macOS 13 or later, Intel | `agentyard-darwin-amd64.dmg` | The app runs, but microVMs need Apple silicon. Agents use a dev container or no isolation instead. |
| Linux, x86-64 | `agentyard-linux-amd64.AppImage` | Make it executable and run it. It needs GTK 4.14 or later from your system (see [below](#what-it-needs)). It copies the app to `~/.local/share/agentyard/app` and runs it from there, and adds agentyard to your app menu and app search (`~/.local/share/applications/agentyard.desktop`, with its icons in `~/.local/share/icons/hicolor`). After that you can delete the AppImage: the menu entry starts the copy, which updates itself. |
| Linux, arm64 | `agentyard-linux-arm64.AppImage` | The same. |
| Windows, x86-64 | `agentyard-windows-amd64-setup.exe` | Installs for you only, with no admin, and puts the `agentyard` command on your PATH. Windows may warn that the app isn't signed. |

The release's other files (`update-…`) are for the app's own updates, and `SHA256SUMS` has the checksums. There are no zips any more.

## What it needs

- **macOS 13 or later.** MicroVMs need Apple silicon.
- **Linux: GTK 4.14 or later**, from your distribution (Ubuntu 24.04 and later: `sudo apt install libgtk-4-1`; Fedora: `sudo dnf install gtk4`). Without it, the app says so and doesn't start.
- **Windows on x86-64.** It's tested on Windows 11. There's no version for Windows on arm64.
- **Only the [[Canvas]] needs a web view.** macOS has one. On Linux it's WebKitGTK 6.0 (`libwebkitgtk-6.0-4` on Debian and Ubuntu, `webkitgtk6.0` on Fedora, `webkitgtk-6.0` on Arch). On Windows it's Microsoft's WebView2 Runtime, which Windows 11 has. Without it the canvas's tab says what to install, and the rest of the app works.

A Linux machine or Windows PC you only reach over ssh doesn't need the app at all: the app sets it up for you (see [[Other machines]]).

## What happens the first time

Opening the app starts agentyard's **daemon**, the background program that runs the agents. The daemon starts agentyard's own **Rex server**, which holds every agent's terminal session (see [below](#agentyards-rex-server)). The first daemon start also runs **setup**, as your user:

- **Rex.** If the pinned version is already installed (the `rex` program of an installed Rex), it uses it. Otherwise it downloads it and checks its pinned checksum (and, on macOS, its signature): into `~/.agentyard/runtime`, on macOS into `~/Applications`. A download shows a progress bar in the app, and a line with its size and speed in a terminal.
- **smolvm** waits until an agent first starts in a microVM: that start uses the pinned version if it's installed (Homebrew's), or else downloads it into `~/.agentyard/runtime` the same way, as a step of the agent's start. A computer whose agents never run in a microVM never gets it. Once it's there, setup keeps it at agentyard's pinned version.
- **The sandbox check.** It looks for what this computer can run: microVMs need Hypervisor.framework (a Mac with Apple silicon), a `/dev/kvm` you can open (Linux), or the Windows Hypervisor Platform with Developer Mode on (Windows). On Linux without one it installs gVisor (about 77 MB) into `~/.agentyard/runtime/gvisor`. [[Isolation]] explains the options.

Setup never runs anything as root or as an administrator. When an admin step would unlock a sandbox (joining the `kvm` group, or turning on the Windows Hypervisor Platform and Developer Mode), the app shows the exact command with a **Copy** button, and you run it yourself.

Setup installs no coding agent. An agent gets its own harness when it first starts, and only that one: in a sandbox, as a shared, read-only layer; with no sandbox, the one you already have (`claude`, `codex`, `opencode` and so on, when it's a version agentyard supports), else agentyard installs it as you, with a progress bar: Claude Code with Anthropic's installer into `~/.local/bin`, the others into `~/.local/share/agentyard`.

The first time an agent starts on a computer, its harness may show its own first-run screens (a theme, say). Answer them once in the agent's terminal.

From a terminal, `agentyard setup --check` shows what's there and changes nothing; `agentyard setup` runs setup now.

## agentyard's Rex server

agentyard runs a Rex server of its own, one per agentyard home, and only its own sessions are on it. It never touches a Rex server of yours or its sessions, and you don't need the Rex app.

- **Where it lives:** everything is in the `rex` folder of agentyard's home (`~/.agentyard/rex`): its saved sessions (`state`), its settings (`init.lua`), and on macOS and Linux its socket, which only your account can use. On Windows it listens on a named pipe, `agentyard-rex-` followed by a code made from the home's path, so two homes never share a server.
- **The daemon keeps it running.** If it stops answering, the daemon starts it again, and the agents carry on: each harness is relaunched to continue its conversation, and the VMs keep running. A server that runs but hangs gets a grace period, then is replaced.
- **To see an agent's session,** use the app, or `agentyard attach <project>` in a terminal.
- **Restarting the daemon** (`agentyard daemon restart`), stopping it with SIGTERM, or `agentyard service uninstall` leaves the server and the agents running. The next daemon takes them back. `agentyard down`, the app's **Stop agentyard…** and the Windows uninstaller stop it, after the agents and the daemon; its sessions are saved, and each agent's tabs come back at its next start.
- `-S <server>` or `AGENTYARD_REX_SERVER` still names another server, for tests and special setups.

`agentyard status` has a `rex:` line: the server's pid, Rex version, its number of sessions and restarts, or why it isn't answering.

### Upgrading from an older agentyard

Older versions ran agents on your default Rex server. After the upgrade, those agents keep running there, and agentyard follows them: status, tabs and messages work as before, and nothing is killed or started twice. `agentyard status`, and the daemon's log once at start, list the agents still on your default server. Each one moves to agentyard's own server the next time it starts (a stop and start, or a restart).

## Logging in

Each agent reuses whatever login its harness already has on that computer: a sign-in or an API key, for any provider the harness supports. Nothing to copy or set up. If there's none, agentyard says so before the agent starts, and offers to run the harness's own sign-in (see [[Logins and credentials|Logins-and-credentials#when-theres-no-login]]). [[Logins and credentials]] has the details: what each harness reuses, where it's found, and how an agent uses it without holding it.

## Updates

An app installed from a release checks for a new version when it starts and every 6 hours, and says so at the bottom of the sidebar (**agentyard X is available**). Once it's installed, the sidebar offers **Restart the app to finish updating**. **Check for updates…** is in the app menu (Help on Linux and Windows), in the daemon's menu at the bottom of the sidebar and in **Settings › Updates**, where you can also turn the checks off, or have updates installed without asking.

- It installs an update only if the release key signed it.
- **Agents keep running** through an update. The new version replaces the daemon when it first starts, and the new daemon takes the agents back.
- **A version that doesn't start is undone.** If it ends before its window shows, the next start brings the version before back, and tells you.
- Each installer puts the app where an update can replace it: `agentyard.app` wherever you dragged it, `%LOCALAPPDATA%\Programs\agentyard\app` on Windows, and `~/.local/share/agentyard/app` from the AppImage (an older AppImage opened later doesn't undo an update).
- On macOS, move the app out of Downloads first: macOS runs a downloaded app from a read-only copy, which can't be updated.
- **macOS may ask for Screen Recording and Accessibility again after an update.** The app isn't signed with a Developer ID, so to macOS each version is another app. See [[Isolation]].

### From 0.8.5 or earlier

The app of 0.8.5 and earlier looks for updates in a file that new releases don't have, so it won't find them (it may show an error when you check). Install the new version once by hand, over the old one:

- **macOS:** download the dmg, quit agentyard, and drag the new app to the folder the old one is in (usually Applications). Choose **Replace**.
- **Linux:** quit agentyard, then make the new AppImage executable and open it. It updates the copy in `~/.local/share/agentyard/app`.
- **Windows:** run the new setup. It replaces the old app in its place, and closes its window if it's open. Your PATH stays as you had it.

You can leave your agents running. `mesh.yaml`, their logins and conversations stay. From then on the app updates itself. [[What's different from the old app|Whats-different-from-the-old-app]] says what changed.

If you used the zip as a portable copy, install the app instead, and delete the copy.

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
# Linux, from the AppImage: it's next to the app
ln -s ~/.local/share/agentyard/app/agentyard ~/.local/bin/agentyard
```

(Any folder on your PATH works in place of `~/.local/bin`.) On Windows, the setup puts the command on your PATH when it installs agentyard for the first time. Open a new terminal to use it. If you installed an older version without it, add `%LOCALAPPDATA%\Programs\agentyard\app` to your PATH yourself. See [[Command line]].

## Building from source

You need Go 1.27, and Node for the app.

```sh
git clone https://github.com/guptap504/agentyard && cd agentyard
make            # bin/agentyard
make desktop    # the app: bin/agentyard-desktop
```

A build made this way doesn't update itself.

## Uninstalling

1. If you added other machines, remove them first (**Machines** › **Remove**, or `agentyard host remove <name>`): that deletes your agents and logins there too.
2. In a terminal, `agentyard down` (or **Stop agentyard…** in the app) stops every agent, the daemon and agentyard's Rex server.
3. For each project, `agentyard remove <project> --purge` deletes its VM and its state (logins, conversation history).
4. `agentyard clean --yes --seeds` removes the templates and caches nothing uses any more.
5. Delete the app, and `~/.agentyard`. If you ran `agentyard service install`, run `agentyard service uninstall` first. On Linux, the app is `~/.local/share/agentyard/app`, plus its menu entry `~/.local/share/applications/agentyard.desktop` and its icons, `~/.local/share/icons/hicolor/*/apps/agentyard.png`.

On Windows, uninstall agentyard from Settings › Apps. It also takes the command off your PATH. The uninstaller stops agentyard first, as `agentyard down` does: it lists the agents that run and asks, then stops them, the daemon and agentyard's Rex server, and ends what's left of agentyard's own programs from that install. It never stops a Rex server agentyard didn't start. Its option **Also remove agentyard's data** (unticked by default) also deletes the agentyard home, `%USERPROFILE%\.agentyard` (agents' state, the logins it stored, and settings), once agentyard's programs have exited, and the coding agents agentyard installed for agents with no sandbox, `%USERPROFILE%\.local\share\agentyard`. It removes only a folder that really is an agentyard home. A coding agent you installed yourself (your own `claude`, say) stays. Installing a new version over an old one doesn't do any of this: your agents keep running.

Your project folders are never touched.
