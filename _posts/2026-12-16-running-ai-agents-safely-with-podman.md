---
layout: post
title:  "Running AI Agents Within a Secured Boundary with Podman"
summary: "AI coding agents run commands with your permissions and your API keys. Here is how I isolated them in microVMs behind one gateway, and what testing taught me."
author: anachary
date: '2026-12-16 01:00:00 -0500'
category: "AI"
thumbnail: /assets/img/posts/ai-agent-sandbox.png
keywords: logical programmer, AI agents, sandbox, Podman, krun, microVM, egress proxy, MCP, Claude Code, Codex, OpenCode, Docker Sandboxes
permalink: /blog/running-ai-agents-safely-with-podman/
---

# Running AI Agents Within a Secured Boundary

*AI coding agents are productive because they can act: they run commands, install packages and call APIs. That is also the risk. I wanted to run them within a secured boundary, and I had one question: a container is already isolated, so why do I need more? This post is the answer I found by building one.*

**Read this first:** if you need this for your company, use [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/). It gives you the same boundary as a supported product, and it is the right choice for enterprise use. I built my own version, `podsbx`, to learn how it works, using open source parts: Podman, `krun` and Go. The code is open source under the MIT license: [github.com/anachary/podsbx](https://github.com/anachary/podsbx).

**How it was built:** this is a learning project, and I am not a security researcher. The MCP gateway was mostly pair programming with Claude Code. Claude Code also wrote the network proxy and the unit tests.

## The Challenge

Here was my situation:
- I run coding agents like Claude Code, Codex and OpenCode
- They run commands, install packages and read whatever is in the repo
- They need an API key to work
- A malicious instruction in a README or on a web page can make the agent act against me, with **my** permissions and **my** keys

So I started from the worst case: **treat the agent as hostile**. That gives three questions for any design:

1. What can it read?
2. Where can it send my data?
3. What can it do in my name?

As in my [background job post](/blog/2024-11-22-distributed-lock/), the simple answers came first.

## Option #1: A Standard Container

The obvious answer is to run the agent in a container and not mount any secrets. But a container is just a process on the host kernel, so three gaps remain:
- **Shared kernel**: A standard container uses the host kernel. One kernel bug can be a way out.
- **Docker socket**: If the agent gets `/var/run/docker.sock` to build images, it can start a new container with the whole host disk mounted.
- **API key**: The agent needs the key, so the key is inside the container, where it can be stolen.

## Option #2: Podman, with No Daemon

Podman has no central daemon, so I expected it to solve the problem. It solves one part: there is no Docker socket to abuse. The kernel is still shared, the key is still inside, and the agent can still send data anywhere.

## Option #3: A microVM with One Exit

Podman can also use a runtime called `krun`. It starts the container as a small virtual machine with **its own kernel**. If the agent breaks that kernel, it is still inside the VM. It needs a second bug to reach my machine.

Isolation alone does not stop data from leaving. So the VM gets no network, and only one exit: a gateway that I control.

```
┌─ HOST ───────────────────────────────────────────────────────────────┐
│                                                                      │
│ ┌─ Podman container ─────────────┐                                   │
│ │ ┌─ microVM (krun) ───────────┐ │   sees only what is mounted:      │
│ │ │ own kernel                 │ │   the project folder and          │
│ │ │ AI agent, holds a TOKEN    │ │   the agent's home                │
│ │ └─────────────┬──────────────┘ │                                   │
│ └───────────────┼────────────────┘                                   │
│                 │ the only exit (no network)                         │
│                 ▼                                                    │
│         relay: copies bytes, no secrets                              │
│                 │ unix socket                                        │
│                 ▼                                                    │
│ ┌─ Gateway (a process on the host) ─┐     ┌─ Secrets ───────┐        │
│ │ checks the token                  │<────│ real API keys   │        │
│ │ applies the policy, writes a log  │     │ MCP credentials │        │
│ └───┬───────────┬───────────────┬───┘     └─────────────────┘        │
└─────┼───────────┼───────────────┼─────────────────────────────────────┘
      ▼           ▼               ▼
  Model API   MCP servers   Allowed websites
```

Read it from the top: the agent runs in a VM, the VM runs inside a Podman container, and the gateway and the secrets are outside both, on the host.

Each layer has its own job. This was the most useful thing I learned, because it is easy to give the VM credit for everything:

| Danger | What stops it |
|---|---|
| A kernel bug opens the host | The microVM |
| The agent reads `~/.ssh` | I do not mount it. The VM sees only the project folder and the agent's home |
| The agent steals the API key | The key stays on the host. The agent has only a token |
| The agent sends my code away | No network, and an allow list at the gateway |

The design has three parts.

### 1. The Relay: The Only Exit

The VM has no network, so it needs a way to reach the gateway. A small helper container, the relay, provides it. The relay has no network either, only loopback, and the VM shares that loopback. It runs one command:

```bash
socat -t 60 TCP-LISTEN:7777,bind=127.0.0.1,reuseaddr,fork \
      UNIX-CONNECT:/run/podsbx/gateway.sock
```

It copies bytes from a TCP port to a unix socket. A unix socket is a file, so no network is needed. The relay holds no secrets and makes no decisions, so there is little to attack.

### 2. The Token: No Real Keys in the VM

The agent never receives a real API key. Think of a hotel: you get a room card, and the reception keeps the master key. The card is the token.

This is what happens when the agent calls Claude:

```
 agent (VM)     sends the request + TOKEN
     │
 relay          copies the bytes, checks nothing
     │
 ────┼──────────────── outside the VM, on the host ────
 gateway        1. checks the token
     │          2. checks that this agent may use this path
     │          3. removes the token
     │          4. adds the REAL KEY
     │          5. writes a log entry
     ▼
 Claude API     sees a normal request
```

The answer comes back the same way, without the key. If the agent leaks the token, an outsider has no address to use it on, because the gateway opens no network port. When I delete the sandbox, the token stops working.

### 3. The Allow List: Blocked by Default

All other hosts are blocked. I allow only what the task needs:

```bash
podsbx net allow github.com registry.npmjs.org     # all sandboxes
podsbx run -allow-host pypi.org claude             # only this sandbox
```

Checking the host name is not enough, because an allowed name can point to `127.0.0.1` or to a private network. So the gateway checks the IP address **after** DNS, right before it connects, and refuses private addresses.

MCP tools use the same gateway, with allow and deny rules for each tool. Every request is logged, including the blocked ones. That gives one place to set policy and one place to audit it.

## How I Use It

```bash
podsbx build                             # build the agent image
podsbx secret set ANTHROPIC_API_KEY      # the key stays on the host
podsbx net allow github.com
cd my-project && podsbx run claude
```

## What Testing Taught Me

The unit tests passed before the tool had run in a real VM. The real runs then found problems that the unit tests could not. All tests used fake keys and a fake model API.

**What held**: a hostile script inside the VM did not find the key in environment variables, processes or files. Direct connections failed, and hosts that were not allowed were blocked.

**What surprised me - "no network" was not closed with an older Podman on WSL2**: For comparison, I ran the same sandbox as a standard container instead of a VM. I used Podman 4.9.3, the version in Ubuntu 24.04. The container had no network, and it could still open connections to my Windows host. The reason is `vsock`, a direct channel between a virtual machine and its host. WSL2 is a virtual machine, a standard container shares its kernel, and `--network none` does not close that channel. What closes it is the container's system call filter (seccomp), and that depends on the version:

| Setup on my WSL2 machine | `vsock` to Windows |
|---|---|
| Podman 4.9.3, standard container | **Open** on several ports |
| Podman 6.2.1, standard container | Blocked by the filter |
| Docker 29, standard container | Blocked by the filter |
| `krun` microVM | No port answered |

This is not a new discovery. Containers on WSL2 reaching Windows through `vsock` was already reported in November 2026 for Docker Desktop, as [CVE-2026-112917](https://www.tenable.com/cve/CVE-2026-112917). That report is about a way around Docker's filter. In the older Podman, the filter did not block `vsock` at all. So keep Docker, Podman and WSL up to date. I only checked that the ports accepted a connection. I do not know what an attacker could do with them.

**What I got wrong - one sandbox could attack another**: In my first version, all sandboxes of the same agent shared one home folder, to keep history. In a test, sandbox A left a startup hook in that folder. Sandbox B started later on a different project, ran the hook, and its file was copied. Now each project has its own home folder. I ran the same attack again, and the second project lost nothing. Sandboxes of the same project still share a home.

**What broke - agents expect an open network**:
- Claude Code's welcome screen contacts `api.anthropic.com` directly, so the first start failed
- Its web fetch tool checks with that same host before every fetch
- OpenCode picked its own hosted model by default, which was blocked

All three are fixed now.

**What is still open**: Claude Code closed immediately in 2 of about 65 interactive starts, with an empty log. All 80 starts of a plain shell worked. I do not know the cause yet.

## The GitHub Problem

One limit needs its own section. If I allow `github.com`, the gateway sees only the host name. It cannot see **whose** repository the agent talks to, or what roles apply to it. A hostile agent could push my code to an attacker's repository.

A better approach is not to allow `github.com` at all, and to give the agent a GitHub MCP server through the gateway:
- Allow only the tools that the task needs, for example read tools, and deny the rest
- Use a fine-grained GitHub token that is limited to one repository
- Keep that token on the host, like the API key

This makes the risk smaller, but it does not remove it. If the agent may write to a public repository, it can still publish something there. I have not tested this setup yet.

## Known Limits

- The agent can still send data to any host I allow, and to the model API
- The agent can use the model through the gateway, so it can spend money. Set a spending limit on the key
- For allowed hosts, the gateway sees the host name but not the encrypted content
- The agent can change my project files, including scripts I run later
- It has had no independent security review

It also needs Linux with KVM and `krun`. I tested it in a Fedora container on WSL2. It does not run directly on Windows or macOS.

## Which One Should You Use?

**For enterprise use: Docker Sandboxes.** You can achieve this whole design with it. It runs on macOS, Windows and Linux, and it has microVMs, keys injected from the host, an MCP gateway, and network blocked by default. Local use is free, and it has a vendor behind it.

**For learning, or if you do not depend on Docker: something like `podsbx`.** It makes sense if you:
- Already use Podman, or do not want a hard dependency on Docker or a Docker login
- Want full control, and want to customize the gateway and its policies for your own use
- Want per-tool MCP rules and a full request log without a paid plan
- Want to read the code and understand each part

It is MIT licensed, so you can fork it and change it. Keep the known limits above in mind, because you also own the security of what you run.

| | podsbx | Docker Sandboxes |
|---|---|---|
| Isolation | microVM | microVM |
| Real keys in the sandbox | No | No |
| Per-tool MCP rules | Yes, local | Paid organization feature |
| Full request log | Yes, local file | Paid organization feature |
| Separate agent home | Per project | Per sandbox |
| Vendor support | No | Yes |

*The Docker column is from its documentation in December 2026. I did not test the two against each other.*

I am also not the first one here. Projects such as [microsandbox](https://github.com/superradcompany/microsandbox), [Matchlock](https://github.com/jingkaihe/matchlock) and [Gondolin](https://github.com/earendil-works/gondolin) use similar ideas.

## What Could Come Next

Every request passes through one gateway, so it is a natural place to enforce more policy. The agent cannot change these rules, because they are outside its VM. Some ideas that I have not built yet:

- **Token spend limits**: a budget for each agent or project, and the gateway stops the calls when it is used up
- **Model rules**: which agent may use which model
- **Rate limits**: stop an agent that is stuck in a loop
- **Human approval**: ask me before a risky MCP tool runs, such as a delete or a deploy
- **Secret scanning**: block a request to the model if it contains a password or a key

## Key Takeaways

1. **A container is a good start, but it shares your kernel.** A microVM adds a second boundary.
2. **Keep the keys out of the sandbox.** Give the agent a token that works in one place only.
3. **Block by default**, and check the address after DNS, not only the name.
4. **Put the control outside the sandbox.** The agent can be root in its VM, and it still cannot change the gateway.
5. **Test the isolation yourself.** "No network" did not mean what I expected.

The VM was the easy half, because `krun` provides it. The hard half is the one exit that you leave open, and proof that there is no second one.

**Repository**: [github.com/anachary/podsbx](https://github.com/anachary/podsbx)

---

**How do you run your coding agents today - directly on your machine, in a container, or in a VM? I would like to hear what works for you.**
