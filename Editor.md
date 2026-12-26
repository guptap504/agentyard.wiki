Every project's agent has an **editor** tab you open on demand: the project's folder, to open, edit and save its files, and its git changes, to stage, commit and push them, beside the agent's terminal and its [[Canvas]]. An orchestrator has no folder, so no editor.

Open it with its icon at the top right of the agent's page, from the agent's **⋯** menu, or with **⌘K** › **Editor: show**. **⌘P** (Ctrl+Shift+G on Linux and Windows) finds a file by its name and opens it, and **⌘⇧F** (Ctrl+Shift+R) [[finds a text|The-app]] in all of them. Its text follows the terminals' size: ⌘+, ⌘- and ⌘0. It sits after the agent's own tab and its canvas, before the shells; **⌘→** and **⌘←** step through them. The app remembers, for each agent, whether it's open.

The editor is the app's own, drawn natively like the rest of it. The files in the pictures are made up.

![The editor: the project's files, four open as tabs, and a Go file](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/editor.webp)

- **The folder** is on the left: folders first, then files, dotfiles included and `.git` left out. Each file has an icon for its kind. Folders load as you open them, and the tree follows the folder as it changes.
- **Files** open as tabs above the editor. A dot marks one with unsaved changes, on its tab, in the tree, and on the editor's own tab in the header. When two open files have the same name, their tabs show the folder too.
- **Where you are:** a line under the tabs names the folders the file is in, and the function, method or type the caret is in. Click a folder to show it in the tree. What the caret is in is read from the indentation and the first words of the lines above it, so it's right for code that's indented tidily, and may be missing or wrong for other code.
- **Editing:** line numbers, folding, bracket matching, several cursors (⌘D adds the next match), undo, and find and replace (⌘F). ⌘/ comments a line on a Mac, Ctrl+/ elsewhere. **Wrap long lines** is in the ⋯ menu.
- **Colours** for the common languages and file formats (Go, JavaScript, TypeScript, Python, Rust, Java, C and C++, Ruby, PHP, Swift, shell, PowerShell, JSON, YAML, TOML, Markdown, HTML, CSS, SQL, Dockerfiles and more). The editor has colours of its own, for light and for dark; terminals keep theirs. A name is bold where it's defined. In code, brackets are coloured by how deep they nest.
- **Tab indents as the file does:** with tabs or spaces, and as many, as its own lines use. The editor reads that once, when it opens the file. Tab never leaves the text: **⌘⇧S** (Ctrl+Shift+S) takes the keyboard to the sidebar and the header.
- **A minimap**, the file drawn small beside its text, is off at first. **Minimap** in the ⋯ menu, or in ⌘K, turns it on, and the app remembers it. A narrow editor leaves it out.
- **What you've changed** since the last commit is marked beside the lines.
- **Markdown** has a preview: **Preview the Markdown** in the ⋯ menu.
- **Saving:** ⌘S (Ctrl+S on Linux and Windows). Closing a file, the editor or the app with unsaved changes asks first. The app also keeps a copy of unsaved text on disk: after a crash, it offers to restore it.
- **The ⋯ menu** at the right of the file tabs has every command, with its key: save and close; undo, redo, comment and indent; find and replace, next and previous match, select every match, go to line, the matching bracket; move, copy, delete and select lines, and add cursors; fold and unfold. On Linux and Windows the app has Ctrl+Shift+K and Ctrl+Shift+L (its commands and agents), so there **Delete the line** and **Select every match** are in the menu only.
- **The status bar** shows the file's path and language, the line and column (click them to go to a line), what Tab indents with (`Spaces: 4`, `Tabs: 4`), how the lines end, and whether the file is saved. It says when the text has hidden characters, which show in red.

![The editor in light mode: a Python file, with the class and method the caret is in above the text](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/editor-light.webp)

- **⌘/** (Ctrl+Shift+/) lists every editor key with the app's other shortcuts. In the editor's text on a Mac, ⌘/ comments the line instead: the menu's **All keyboard shortcuts** opens the list from there.
- **What it won't open:** a binary file (with NUL bytes), one that isn't UTF-8 text, a symlink that leads out of the project's folder, and a named pipe, and a file too large to send whole: about 12 MB of ordinary text, less for one full of characters that are escaped when sent (`<`, `>`, `&`, quotes, control characters). It says why. A save that has grown past that is refused, with the reason, and the file on disk stays as it was.

## When the agent changes a file you have open

The editor notices a change to a file you have open: at once for a folder on this computer, within a few seconds for one on another machine.

- **You haven't changed it:** it reloads with the agent's version. Undo doesn't step back into the agent's change.
- **You've changed it too:** it shows both side by side, in place of the file: theirs (on disk now) on the left, yours on the right. Take any of their changes, edit yours, then pick **Keep theirs**, **Keep yours**, or **Save the merge**. A save never overwrites a change made on disk since you last read the file: if that happens, you get the side-by-side view instead.
- **It was deleted:** the editor says so; saving writes it again.

## Where the files come from

The editor never reads your disk itself: the daemon does, on the machine where the project is. So an agent on another machine opens the same way, over that machine's link, and the agent needn't be running (opening the editor doesn't start it).

The daemon keeps every path inside the project's folder: no absolute paths, no `..`, and no symlink that leads out of it (a symlink inside the folder works). A save replaces the file in one step and keeps its permissions.

These calls are yours only, from the app (or the control socket). Agents can't use them: they edit files in their sandbox as they always have.

## Changes: git

**Changes**, beside the folder at the top left, is the project's git: its changes, and what you'd do with them in a terminal.

- **The branch**, at the top: click it to switch to another or make a new one from here. ↑ and ↓ count the commits to push and to pull. The buttons fetch, pull and push. A push asks first, saying where it goes. It pushes that branch to that place and nothing else, and stops if either changed since it asked.
- **Commit:** stage what you want, write a message, and press **Commit** (⌘↵, Ctrl+Enter on Linux and Windows). **Amend** replaces the last commit instead.
- **The files:** merge conflicts, then what's staged, then the changes that aren't. Each has buttons to stage (+), unstage (−), discard (↺, which asks first; an untracked file is deleted) and open it. A section's header does it for all of its files.
- **A diff:** click a file to see its change, side by side (before on the left, after on the right) or in one column. **Open** opens the file to edit it.

It shows what's in the project's folder: when the folder is inside a larger repo, only its own files are listed. It follows the folder while the editor is on screen.

**While the agent works, Changes only shows.** Staging, committing, switching and syncing wait until the agent is idle (or stopped), since the agent's own git could be using the repo at the same moment. The pane says so. If another git is using the repo, Changes says that too. When a git that crashed left its lock behind, Changes offers to remove it, after a warning.

**It's your git, run safely.** Git runs on the machine the project is on, with that machine's git, never in the agent's sandbox, so a project on another machine works the same way. An agent can write its project's `.git`, so nothing the repo's own config names runs from here: no hooks (pre-commit included), no filters it defines, no credential helper or ssh command of its own. What you set yourself, in your own git config, is used:

- **Commits** carry your name and email, with your signing if you sign. With no name and email in your git config, Changes asks you to set them rather than commit in the repo's.
- **Fetch, pull and push** use your git login on that machine: your credential helper, ssh keys and ssh command. When the repo's own config sets how git connects (a proxy, a rewritten URL, a credential helper), Changes doesn't sync it: do that in a terminal there.
- **Filters you've set up yourself** work, Git LFS too.

### What it refuses

It says why each time, and changes nothing. Run git in a terminal there for these, once you know what the repo's settings do.

- **A filter only the repo's config defines** doesn't run. So Changes won't stage or discard the files it applies to, and won't switch or pull while any file uses it.
- **A repo whose config names a program git would run and Changes can't turn off** (its own Git LFS commands, for example), that includes config files it can't follow, or whose `.git` points at another repo: Changes shows no git at all there.
- **Fetch, pull and push, when the repo's own config sets how git connects**: a proxy, a rewritten URL, a credential helper, an ssh command.
- **A pull or a switch that would write over files git doesn't know**, ignored ones such as `.env` too. It names them.
- **Discarding** a submodule or another repo inside the folder, or an untracked file that changed since you looked.
- **A push with no branch checked out**, or with no remote.

### Git LFS

- Staging, discarding, switching and pulling work with your own Git LFS.
- **Commits with LFS files aren't pushed from here.** Git LFS uploads them from a hook, and Changes runs no hooks. Run `git push` in a terminal.
- **Discard and switch** need the file's contents on this machine already. When they aren't, they're refused.
- **A pull** downloads LFS files only from the server it pulls from. If the project's `.lfsconfig` names another one, the pull is refused.

These calls are yours only, from the app. Agents use git in their sandbox as they always have.

**Faster git for everyone.** A sandbox sees the folder's files with other owners than your Mac or Linux user, which made each side's git recheck every file after the other's. agentyard's git and every agent's compare only size and time now (`core.checkStat minimal`). Your own git in a project folder does the same if you run `git config --global core.checkStat minimal`.

## Not yet

- Language servers: go-to-definition, hover, errors and warnings.
- Creating, renaming and deleting files from the tree, and git status in it.
- In Changes: history, stashes, tags, staging part of a file, and editing in the diff.
