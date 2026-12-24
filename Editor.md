Every project's agent has an **editor** tab you open on demand: the project's folder, to open, edit and save its files, and its git changes, to stage, commit and push them, beside the agent's terminal and its [[Canvas]]. An orchestrator has no folder, so no editor.

Open it from the agent's **⋯** menu (**Open editor**; **Close editor** while open), or **⌘K** › **Editor: show/hide**. It sits after the agent's own tab and its canvas, before the shells; **⌘→** and **⌘←** step through them. The app remembers, for each agent, whether it's open.

The editor is [CodeMirror](https://codemirror.net). It loads the first time you open an editor tab, so the app stays as quick to start as before.

- **The folder** is on the left: folders first, then files, dotfiles included and `.git` left out. Folders load as you open them; the ↻ button lists them again.
- **Files** open as tabs above the editor. A dot marks one with unsaved changes, on its tab, in the tree, and on the editor's own tab in the header.
- **Editing:** syntax highlighting for Go, JavaScript, TypeScript, JSX/TSX, Python, Rust, Java, C/C++, C#, Kotlin, Scala, Dart, Swift, Ruby, PHP, Lua, Perl, R, Groovy, shell and PowerShell, and for JSON, YAML, TOML, Markdown, HTML, XML/SVG, CSS, SCSS, Less, SQL, Dockerfiles, CMake, INI/.env, protobuf and diffs (each loads when a file needs it); line numbers, folding, bracket matching, multiple cursors (⌘-click, Ctrl-click elsewhere; or ⌘D for the next match), undo, and find and replace (⌘F). ⌘/ comments a line.
- **Saving:** ⌘S (Ctrl+S on Linux and Windows). Closing a file, or the editor, with unsaved changes asks first.
- **The ⋯ menu** at the right of the file tabs has every command, with its key: save and close; undo, redo, comment and indent; find and replace, next and previous match, select every match, go to line, the matching bracket; move, copy, delete and select lines, and add cursors; fold and unfold. The keys are read from CodeMirror's own keymaps, so the menu always shows what a key does. On Linux and Windows the app has Ctrl+Shift+K and Ctrl+Shift+L (its commands and agents), so there **Delete the line** and **Select every match** are in the menu only.
- **The status bar** shows the line and column, and how much is selected or how many cursors there are; click it to go to a line.
- **⌘/** (Ctrl+Shift+/) lists every editor key with the app's other shortcuts. In the editor's text on a Mac, ⌘/ comments the line instead: the menu's **All keyboard shortcuts** opens the list from there.
- **What it won't open:** a binary file (with NUL bytes), one that isn't UTF-8 text, a symlink that leads out of the project's folder, and a file too large to send whole: about 12 MB of ordinary text, less for one full of characters that are escaped when sent (`<`, `>`, `&`, quotes, control characters). It says why. A save that has grown past that is refused, with the reason, and the file on disk stays as it was.

## When the agent changes a file you have open

The editor checks the files you have open every second or two while it's on screen.

- **You haven't changed it:** it reloads with the agent's version. Undo doesn't step back into the agent's change.
- **You've changed it too:** it shows both side by side: theirs (on disk now) on the left, yours on the right. Take any of their changes with the arrows between them, edit yours, then pick **Keep theirs**, **Keep yours**, or **Save the merge**. A save never overwrites a change made on disk since you last read the file: if that happens, you get the side-by-side view instead.
- **It was deleted:** the editor says so; saving writes it again.

## Where the files come from

The editor never reads your disk itself: the daemon does, on the machine where the project is. So an agent on another machine opens the same way, over that machine's link, and the agent needn't be running (opening the editor doesn't start it).

The daemon keeps every path inside the project's folder: no absolute paths, no `..`, and no symlink that leads out of it (a symlink inside the folder works). A save replaces the file in one step and keeps its permissions.

These calls are yours only, from the app (or the control socket). Agents can't use them: they edit files in their sandbox as they always have.

## Changes: git

**Changes**, beside the folder at the top left, is the project's git: its changes, and what you'd do with them in a terminal.

- **The branch**, at the top: click it to switch to another or make a new one from here. ↑ and ↓ count the commits to push and to pull. The buttons fetch, pull and push. A push asks first, saying where it goes.
- **Commit:** stage what you want, write a message, and press **Commit** (⌘↵, Ctrl+Enter on Linux and Windows). **Amend** replaces the last commit instead.
- **The files:** merge conflicts, then what's staged, then the changes that aren't. Each has buttons to stage (+), unstage (−), discard (↺, which asks first; an untracked file is deleted) and open it. A section's header does it for all of its files.
- **A diff:** click a file to see its change side by side, before on the left and after on the right. **Open** opens the file to edit it.

It shows what's in the project's folder: when the folder is inside a larger repo, only its own files are listed. It checks every 3 seconds while the editor is on screen.

**While the agent works, Changes only shows.** Staging, committing, switching and syncing wait until the agent is idle (or stopped), since the agent's own git could be using the repo at the same moment. The pane says so. If another git is using the repo, Changes says that too. When a git that crashed left its lock behind, Changes offers to remove it, after a warning.

**It's your git, run safely.** Git runs on the machine the project is on, with that machine's git, never in the agent's sandbox, so a project on another machine works the same way. An agent can write its project's `.git`, so nothing the repo's own config names runs from here: no hooks (pre-commit included), no filters it defines, no credential helper or ssh command of its own. What you set yourself, in your own git config, is used:

- **Commits** carry your name and email, with your signing if you sign. With no name and email in your git config, Changes asks you to set them rather than commit in the repo's.
- **Fetch, pull and push** use your git login on that machine: your credential helper, ssh keys and ssh command. When the repo's own config sets how git connects (a proxy, a rewritten URL, a credential helper), Changes doesn't sync it: do that in a terminal there.
- **Git LFS** and other filters you've set up yourself work. A filter only the repo's config defines doesn't run, so Changes won't stage or restore the files it applies to.

These calls are yours only, from the app. Agents use git in their sandbox as they always have.

**Faster git for everyone.** A sandbox sees the folder's files with other owners than your Mac or Linux user, which made each side's git recheck every file after the other's. agentyard's git and every agent's compare only size and time now (`core.checkStat minimal`). Your own git in a project folder does the same if you run `git config --global core.checkStat minimal`.

## Not yet

- Language servers: go-to-definition, hover, errors and warnings.
- Creating, renaming and deleting files from the tree, and git status in it.
- In Changes: history, stashes, tags, staging part of a file, and editing in the diff.
- A prompt when you quit the app with unsaved files.
