The desktop app was rewritten after 0.8.5. The old one was a web page in a window. The new one draws its interface itself, natively, on the graphics card. Only the [[Canvas]] is still a web page. The old app's code was removed from the repository with 0.9.0.

Your agents, `mesh.yaml`, logins and conversations are the same, and so are most of the pages and shortcuts. This page lists what you may notice. To get the new version from 0.8.5 or earlier, [install it once by hand](Install#from-085-or-earlier).

## The first start

- **The app starts with its defaults.** It doesn't take over the old app's theme, the sidebar's state, or which canvas and editor tabs were open. Set them once more: the theme is in **Settings** (⌘,).
- **Your agents keep running.** The new app replaces the background daemon at its first start, and the agents carry on.
- **After that it opens on the agent you left it on.**
- **A project's `.agentyard.yaml` may be asked about.** What it asks for beyond what you've allowed waits for your yes, also when you start the agent yourself. See [[What an agent can change]].

## The window

- **On a Mac, closing the window keeps the app running**, as Mac apps do: its icon stays in the Dock, and a click on it brings the window back. **⌘Q** quits. On Linux and Windows, closing the window quits the app. Agents keep running either way.
- **Quitting asks about unsaved files** in the editor. After a crash, the app offers your unsaved text back.
- **On Linux and Windows the menu bar is hidden** until you press **Alt** or **F10**.
- **A key for the keyboard alone** is new: **⌘⇧S** (Ctrl+Shift+S) takes the keyboard from a terminal or the editor to the sidebar and the header, and back.
- **Settings** (⌘, or Ctrl+Shift+,) is new: appearance, keeping the computer awake while agents work, updates and the launcher.
- **The launcher** is new: **⌥⇧Space** (Alt+Shift+Space) opens a small panel over any app, to go to an agent. Change its keys or turn it off in Settings.
- **In Messages, the box for a new task is at the bottom**, and the newest tasks are next to it.
- **Times** are on the 24-hour clock, and dates are in English, whatever your computer's settings.

## Agents

- **Adding a project** needs only its folder: **Add and start** does the rest. Everything else is under **More options**, and can be changed later.
- **"Resident" is called "Always on".** In `mesh.yaml` it's still `lifecycle: resident`.
- **Go to a file** with ⌘P (Ctrl+Shift+G on Linux and Windows).
- **Removing an agent** says which terminals close, and can delete its sandbox and history too.
- **A coding agent that asks something as it starts** shows as blocked, not as a failed start.
- **Claude Code without isolation no longer takes over `claude-cli://` links.** They stay with the Claude Code you start yourself.

## Other machines

- **A machine you add gets a folder of your own** on it, apart from its owner's agentyard, and **Remove** deletes that folder with your agents there. Machines you added before keep `~/.agentyard`, and removing one only unlinks it.
- **Agents there use this computer's logins**, for every harness, unless you turn it off. A machine you added before keeps what it had. See [[Other machines]].

## Links

- **An e-mail link (`mailto:`) isn't opened.** The app opens only `http` and `https` links, and says so for others. Copy the address instead.

## The editor

- It's the app's own editor now. The keys are nearly the same: the **⋯** menu beside the file tabs lists them.
- It has a Markdown preview, marks for the lines you've changed since the last commit, and line wrapping.
- It has colours of its own, brackets coloured by how deep they nest, an icon for each kind of file, and a line above the text that says which folder and function you're in. A minimap can be turned on in its **⋯** menu.
- **Tab indents as the file does**, with tabs or spaces as its own lines use. The status bar says which, and how the lines end.

## The git pane

The [[Editor]]'s **Changes** refuses more than before, since an agent can write its project's git settings and files. It says why each time, and you can do the same in a terminal. It won't:

- **stage or restore a file with a filter only the repo's own git config defines**, or switch or pull where any file uses one;
- **show or do anything in a repo whose git config names programs it can't turn off**, such as its own command for Git LFS, or whose `.git` points at another repo;
- **fetch, pull or push when the repo's own config sets how git connects** (a proxy, a rewritten address, a credential helper, an ssh command);
- **pull or switch over files git doesn't know**, ignored ones such as `.env` too: it names them;
- **push commits with Git LFS files**: run `git push` in a terminal, which uploads them;
- **push anything but the branch you were asked about.**

## macOS permissions

macOS may ask for Screen Recording and Accessibility again after this update, and after later ones. The app isn't signed with a Developer ID, so macOS takes each version for another app. Remove the old entry from each list and add agentyard again. Only agents without isolation need them (see [[Isolation]]).

## Windows

- The setup puts the `agentyard` command on your PATH by itself, when it installs agentyard for the first time. There's no box to tick. If you already had 0.8.5, your PATH stays as it was.
- Installing over an older version no longer stops your agents. Uninstalling does, after asking.

## Downloads

- There are no zips any more, only installers. See [[Install]].
- Linux needs GTK 4.14 or later. macOS needs version 13 or later.
