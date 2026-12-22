Every project's agent has an **editor** tab you open on demand: the project's folder, to open, edit and save its files, beside the agent's terminal and its [[Canvas]]. An orchestrator has no folder, so no editor.

Open it from the agent's **⋯** menu (**Open editor**; **Close editor** while open), or **⌘K** › **Editor: show/hide**. It sits after the agent's own tab and its canvas, before the shells; **⌘→** and **⌘←** step through them. The app remembers, for each agent, whether it's open.

The editor is [CodeMirror](https://codemirror.net). It loads the first time you open an editor tab, so the app stays as quick to start as before.

- **The folder** is on the left: folders first, then files, dotfiles included and `.git` left out. Folders load as you open them; the ↻ button lists them again.
- **Files** open as tabs above the editor. A dot marks one with unsaved changes, on its tab, in the tree, and on the editor's own tab in the header.
- **Editing:** syntax highlighting for Go, JavaScript, TypeScript, JSX/TSX, Python, Rust, JSON, YAML, Markdown, HTML, CSS, SQL, Java, C/C++ and shell; line numbers, folding, bracket matching, multiple cursors (⌘-click, Ctrl-click elsewhere; or ⌘D for the next match), undo, and find and replace (⌘F). ⌘/ comments a line.
- **Saving:** ⌘S (Ctrl+S on Linux and Windows). Closing a file, or the editor, with unsaved changes asks first.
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

## Not yet

- Language servers: go-to-definition, hover, errors and warnings.
- Creating, renaming and deleting files from the tree, and git status in it.
- A prompt when you quit the app with unsaved files.
