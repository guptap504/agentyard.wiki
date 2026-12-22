agentyard runs agents on other machines too: a dev box, a cloud VM, a server. It reaches them over ssh and sets them up as your user there, never as root, much like VS Code Remote-SSH. Agents on different machines link and send each other tasks as if they were on one.

Other machines can be Linux (x86-64 or arm64), macOS or Windows (x86-64, over its built-in OpenSSH server). On a Windows PC, agents run in smolvm microVMs once the Windows Hypervisor Platform and Developer Mode are on; until then the machine's card in **Machines** shows the one admin command, and its agents run without isolation.

## Adding a machine

In the app: **Add a machine…** at the bottom of the sidebar, or **Machines** › **Add a machine**.

![Add a machine](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/add-machine.webp)

Pick a host from your `~/.ssh/config`, or type `user@host`. ssh has to log in without a password prompt: your `~/.ssh/config` and ssh agent apply, and **Key file** adds a key. Then **Set it up**. Each step shows as it runs:

1. It copies the agentyard build for that machine's OS and CPU into `~/.agentyard/bin` there.
2. It runs setup there: isolation (a microVM, else gVisor) and Rex, under your home. The first time takes a few minutes.
3. It adds each machine to the other's `mesh.yaml`, so their daemons link over ssh. Nothing listens on a port.
4. If isolation there needs an admin step (the `kvm` group, say), it shows the command, to run there yourself, and runs nothing.
5. If that machine has no Claude login, it asks whether to lend it this machine's (see [[Logins and credentials]]).

From the command line, `agentyard host add devbox me@devbox` does the same.

Running it again updates the agentyard there. **Machines** shows each machine, whether it's linked (or the ssh error when it isn't), with **Update** and **Remove**. A machine running an older agentyard says so: **Update** it. **Remove** takes it out of this `mesh.yaml`, with the entries and links for its agents here, and changes nothing on the machine.

## Adding a project on another machine

Once a machine is linked, **Add a project** has a **Machine** row (also **+** on a machine's group in the sidebar, and **Add a project** on its Machines card).

- The folder browser lists that machine's folders, git repositories first.
- Its toolchains come from the files there, and the isolation and login choices are that machine's.
- The project goes in that machine's `mesh.yaml`, and `name: { host: devbox }` goes in this one's, so it shows here as `name@devbox`.

Start, stop, restart, settings, remove and the terminal all work from here. The terminal is agentyard's own Rex server on that machine, reached through an ssh tunnel.

From the command line:

```sh
ssh devbox '~/.agentyard/bin/agentyard add ~/code/trainer'
```

then add `trainer: { host: devbox }` under `projects:` in this machine's `mesh.yaml`.

## Who manages a machine

Only the computer that dials a machine can manage its agents. That side logs in over ssh as you, so the machine shares all its agents with it, and takes start, stop and settings from no one else.

## Linking across machines

An agent on another machine has the address `name@machine`. Link it like any other agent, in Peers or with `agentyard peer frontend trainer@devbox`, and put it in an orchestrator's `coordinates`.

## Several people on one machine

Each person's agentyard lives in their own home (`~/.agentyard`), runs as them, and uses their own login. Two people on one cloud VM each get their own daemon, agents and sandboxes.

## In `mesh.yaml`

```yaml
hosts:
  devbox:
    url: ssh://me@devbox
    # ssh_args: [-i, ~/.ssh/id_ed25519]
    # forward_login: true      # lend this machine's Claude login (short-lived tokens only)
```

See [[Configuration]] for the other keys.
