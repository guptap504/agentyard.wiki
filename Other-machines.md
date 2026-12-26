agentyard runs agents on other machines too: a dev box, a cloud VM, a server. It reaches them over ssh and sets them up as your user there, never as root, much like VS Code Remote-SSH. Agents on different machines link and send each other tasks as if they were on one.

Other machines can be Linux (x86-64 or arm64), macOS or Windows (x86-64, over its built-in OpenSSH server). On a Windows PC, agents run in smolvm microVMs once the Windows Hypervisor Platform and Developer Mode are on; until then the machine's card in **Machines** shows the one admin command, and its agents run without isolation. A Mac can be added from Linux or Windows once agentyard is on it. A Windows PC as the other machine was tried once with this version, with Claude Code and no isolation (see [[Status]]).

## Adding a machine

In the app: **Add a machine…** at the bottom of the sidebar, or **Machines** › **Add a machine**.

![Add a machine](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/add-machine.webp)

Pick a server from your `~/.ssh/config`, or type `user@host`. ssh has to log in without a password prompt: your `~/.ssh/config` and ssh agent apply, and **Key file** adds a key. Then **Set it up**. Each step shows as it runs, and you can close the dialog meanwhile:

1. It makes a folder there that's yours alone (see [below](#your-own-folder-there)) and copies the agentyard build for that machine's OS and CPU into it.
2. It runs setup there: isolation (a microVM, else gVisor) and Rex. The first time takes a few minutes.
3. It adds each machine to the other's `mesh.yaml`, so their daemons link over ssh. Nothing listens on a port.
4. If isolation there needs an admin step (the `kvm` group, say), it shows the command, to run there yourself, and runs nothing. When the account is in the group already but logged in before it was, it says to log in again instead.
5. Its agents use this computer's logins, unless you turn that off (see [[Logins and credentials|Logins-and-credentials#agents-on-other-machines]]).

If the connection drops on the way, **Try again** carries on where it stopped.

From the command line, `agentyard host add devbox me@devbox` does the same.

**Machines** shows each machine, whether it's linked (or the ssh error when it isn't), and whose logins its agents use. A machine running an older agentyard says so: **Update** it there, or run `agentyard host add` again.

## Your own folder there

Everything of yours on a machine you add is in one folder of the account you log in with: `~/.agentyard-` and six letters or digits, such as `~/.agentyard-k3f9x2`. It has its own agentyard, daemon and Rex server, your agents' state, sandboxes and logs, and copies of the logins they use. The same computer always gets the same folder.

So several people can use one machine, also one account on it:

- Each has their own agents, and doesn't see the others'.
- Updating or stopping yours leaves theirs alone.
- If the machine's owner uses agentyard too (in `~/.agentyard`), nothing of theirs changes, and your agents don't use their logins unless you choose it.

**This keeps people apart. It doesn't protect them from each other.** Whoever can log in to the same account, or has root there, can read everything in your folder: your agents' conversations, and the logins they use. If you need protection, use an account of your own on that machine.

**Agents without isolation still share some things with the account:** its git name and email, ssh keys, shell startup files, and package caches (npm, uv, pip). Codex, OpenCode and pi also read the skills in its `~/.agents/skills`, and Copilot CLI may use the account's GitHub CLI login when it has no other. The coding agents' own settings, history and logins are kept apart.

Each folder downloads its own coding agents and toolchains, up to about 2.5 GB with all six.

### Your own other computer

If the other machine is a computer you use agentyard on yourself, tick **Use the agentyard that's already on that machine** (`host add … --its-agentyard`). No folder is made: its agents then show on both. Leave it off on a machine that's someone else's or shared.

To reach one server from two computers of yours with the same agents, add it from both. Then, on the second, open **Machines** › **Isolation and login**: under the machine's folders it lists the other computer's, with **Use this one instead…**. On the command line that's `host add devbox me@devbox --space <id>`, with the six characters of that folder.

Machines added with an earlier version keep using `~/.agentyard` there. An update doesn't move them.

## Removing a machine

**Remove** on its card, or `agentyard host remove devbox`, deletes your folder there, with everything in it. It says first what goes, and does nothing until you confirm:

![Removing a machine](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/remove-machine.webp)

- Your agents there stop, and go with their conversations, sandboxes and copies of your logins. It can't be undone.
- **The project folders stay**, and so does everything else on the machine. If a project's folder is inside your folder there, move it out first; nothing is removed until then.
- If the machine can't be reached, **Remove here only** (`--here`) takes it off this computer. What's on it stays, and you get the command to run there later.
- If another computer of yours uses the folder too, this computer only leaves it.
- On a Windows PC, a program that still runs from your folder a few seconds later is ended, so that its files can be deleted. If some are still in use, the message names the programs.
- A machine whose own `~/.agentyard` is used (`--its-agentyard`, or added with an earlier version) is only unlinked: nothing on it is deleted.

If it's cut short, remove it again: it goes on where it stopped.

## Adding a project on another machine

Once a machine is linked, **Add a project** has a **Machine** row (also **+** on a machine's group in the sidebar, and **Add a project** on its Machines card).

- The folder browser lists that machine's folders, git repositories first.
- Its toolchains come from the files there, and the isolation choices are that machine's.
- Its login is this computer's by default (see [[Logins and credentials|Logins-and-credentials#agents-on-other-machines]]).
- The project goes in that machine's `mesh.yaml`, and `name: { host: devbox }` goes in this one's, so it shows here as `name@devbox`. If another entry here already has that name, it's written `name@devbox: {}`.

Start, stop, restart, settings, remove and the terminal all work from here. The terminal is agentyard's own Rex server on that machine, reached over ssh. When the connection drops, its window says so and comes back by itself, and the agent works on meanwhile. When this computer runs Windows, its terminals to one machine share one ssh connection.

Removing a project removes it on that machine too. `agentyard remove trainer@devbox --here` only takes it off this computer's list.

From the command line, with your folder's name there (**Isolation and login** on its Machines card shows it):

```sh
ssh devbox '~/.agentyard-k3f9x2/bin/agentyard add ~/code/trainer'
```

then add `trainer: { host: devbox }` under `projects:` in this machine's `mesh.yaml`.

## Who manages a machine

Only a computer that dials a machine can manage the agents in the folder it uses there. It logs in over ssh as you, so the machine shares those agents with it, and takes start, stop and settings from no one else.

## Linking across machines

An agent on another machine has the address `name@machine`. Link it like any other agent, in Peers or with `agentyard peer frontend trainer@devbox`, and put it in an orchestrator's `coordinates`.

Both machines have to allow a link. When the other one doesn't yet, Peers says so and has a button that allows it there.

## In `mesh.yaml`

```yaml
hosts:
  devbox:
    url: ssh://me@devbox
    agentyard: ~/.agentyard-k3f9x2/bin/agentyard
    home: ~/.agentyard-k3f9x2
    forward_login: true        # its agents use this computer's logins
    # ssh_args: [-i, ~/.ssh/id_ed25519]
```

`host add` writes this for you. See [[Configuration]] for the other keys.
