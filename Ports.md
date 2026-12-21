When a program in an agent's tab starts listening on a port, such as a dev server on 5173, agentyard shows it and gets it to your browser. It works the way VS Code Remote does.

## Where you see it

- **On the tab.** A shell tab is named after the program running in it, such as `vite` or `nvim`, unless you or an agent gave the tab a name. The agent's own tab keeps its name. A tab whose program listens shows the port, like `:5173`.
- **In the agent's header.** While anything listens, a ports button appears with a count. It lists each port, the program, where it listens (on the agent's machine, or only inside its sandbox), and how to open it here.
- **In Activity.** Each port that opens or closes, and each forward, is one line, for example "port 5173 opened by vite, forwarded to localhost:5173". These lines never become a notification. Notifications are only for an agent that is blocked or failed.
- **From the command line.** `agentyard ports` prints a table on a terminal, TSV in a pipe, and JSON Lines with `--json`. You open and close forwards in the app.

## How a port reaches your browser

| Where the agent runs | What happens |
| --- | --- |
| On this computer, without isolation | The port is already on localhost. Click Open. |
| In a VM, gVisor sandbox or dev container on this computer, with the port in its **Ports** setting | The port is already published on localhost. Click Open. |
| In a sandbox on this computer, with the port not in its settings | Click **Forward**. agentyard listens on `127.0.0.1` here and passes each connection into the sandbox. Nothing about the sandbox changes, so it needs no restart. |
| On another machine you've linked | agentyard runs `ssh -L` from `127.0.0.1` here to the port on that machine. If the agent runs in a sandbox there, the forward goes through that machine's agentyard into the sandbox. |

Every forward:
- binds to `127.0.0.1` only, never to every interface.
- uses the same port number here if it's free. If not, it picks another and shows you which.
- ends when the port closes, the agent stops, or you click Stop.

The agentyard daemon owns the forwards, so they stay up when you close the app. A forward you opened is remembered: it comes back when the program listens again, even after a restart. Stopping a forward also stops it coming back by itself, until the port closes.

## Forwarding by itself

The switch at the bottom of the ports list sets `defaults.forward_ports` in `mesh.yaml`. It applies to every agent.

- **`auto` (the default).** An agent on another machine has its ports forwarded here as soon as they open, if that machine can already reach them. That means the agent runs there without isolation, or its Ports setting publishes the port.
- **`ask`.** Nothing is forwarded until you click Forward.

Even with `auto`, a port that is only inside a sandbox is never forwarded unless you click. Forwarding it opens a way into the sandbox that its settings don't include, so that is your decision. Agents can't open forwards or change their own ports: no agent, MCP tool or peer agent can.

## Making a port permanent

For a port that's only inside a sandbox, the ports list has an **Add to its ports** button (+). It opens the agent's settings on Access, with the port already added. Nothing changes until you save. Once saved, the port is published from the next restart. Restarting with it starts a new VM or container, so its shells close. Until you restart, Forward still reaches the port.

## Progress and bells

- A program that reports progress (the OSC 9;4 escape code, used by some build tools, package managers and shells) shows it as a thin bar along the bottom of its tab. The bar is red on an error and amber while paused.
- A program that rings the terminal bell puts a dot on its tab until you look at that tab.
- Neither is a notification.

## Windows

All of this works with Windows as the computer you use and as the machine an agent runs on. Forwards use TCP on both ends, and Windows' OpenSSH supports `ssh -L`.
