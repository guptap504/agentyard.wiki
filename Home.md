![The agentyard app: agents on this computer and on another machine](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/home.webp)

**agentyard** gives each of your projects its own coding agent: Claude Code, agy, Codex, Copilot CLI, OpenCode or pi ([[Harnesses]]). Each agent:

- runs in **its own sandbox**: a microVM, a gVisor sandbox, a dev container, or none, whichever the machine can run;
- works in **its own persistent terminal session** (a session in Rex, Superlogical's terminal multiplexer), which keeps running when you close the app;
- can **hand work to the other agents**, on the same computer or on other machines over ssh, and you can follow every exchange.

It's a desktop app for macOS, Linux and Windows, and a command line that does everything the app does.

## Start here

1. [[Install]]: download the app. It sets itself up the first time; no root needed.
2. [[Quick start]]: add two projects, link them, and watch one ask the other something.
3. [[The app]]: a tour of every page and dialog, with the keyboard shortcuts. If you used 0.8.5 or earlier, [[What's different from the old app|Whats-different-from-the-old-app]].

## How it works

- [[Projects and agents]]: what an agent is, its settings, when it starts and stops, and when its VM restarts.
- [[Isolation]]: the sandboxes, which one each machine gets, and what to do when one isn't available.
- [[What an agent can change]]: what waits for your yes.
- [[Logins and credentials]]: how agents reuse any login their harness already has, without ever holding it.
- [[Agents working together]]: links, tasks, replies, approvals, checkpoints and emergency stops.
- [[Orchestrators]]: an agent that plans across projects and manages agentyard for you.
- [[Other machines]]: agents on a dev box or cloud VM over ssh, set up as your user.

## Reference

- [[Command line]]: every command, and output you can pipe.
- [[Configuration]]: `mesh.yaml` and `.agentyard.yaml`, key by key.
- [[A2A endpoint]]: let outside tools and agents send tasks over HTTP.
- [[Troubleshooting]]: common problems, disk space, and where the logs are.

## The project

- [[Status]]: what works, what's tested on which machines, and what isn't built yet.
- [[Development]]: building from source, the tests, the end-to-end runs, and releases.

## A quick look

You ask one agent a question that spans two projects. It asks the other two agents, each checks its own code, and the answer comes back in **Messages**:

![Messages: a task to the lead agent and its reply](https://raw.githubusercontent.com/wiki/guptap504/agentyard/images/messages.webp)

The [landing page](https://prashgu.pt/agentyard/) has a 40-second recording of that exchange.
