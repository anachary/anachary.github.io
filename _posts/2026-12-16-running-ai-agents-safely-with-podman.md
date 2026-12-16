---
layout: post
title:  "Beyond Containers: What I Learned About Isolating AI Agents with Podman and MicroVMs"
summary: "I started with a simple question about host isolation and ended up learning why AI agents also need controlled access to credentials and the network. Here is what worked, what surprised me, and what still needs work."
author: anachary
date: '2026-12-16 01:00:00 -0500'
category: "AI"
thumbnail: /assets/img/posts/ai-agent-sandbox.png
keywords: logical programmer, AI agents, sandbox, Podman, krun, microVM, egress proxy, MCP, Claude Code, Codex, OpenCode, Docker Sandboxes
permalink: /blog/running-ai-agents-safely-with-podman/
---

# Beyond Containers: What I Learned About Isolating AI Agents with Podman and MicroVMs

I kept asking myself a question. If I am already running my AI agent inside a container, why do I need another sandbox?

When I came across [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/), I wanted to understand what problem it was solving. Instead of just reading about it, I decided to try building one myself.

That's how `podsbx` came about. It runs Claude Code, Codex and OpenCode inside microVMs using Podman, and the [code is on GitHub](https://github.com/anachary/podsbx) under the MIT license.

This is a learning project. For enterprise use there are better options, starting with [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/), and I cover them at the end. I also had help: the MCP gateway was mostly pair programming with Claude Code, and Claude Code wrote the network proxy and the unit tests.

## What am I actually trying to protect?

A coding agent runs commands, and it acts on text it reads in the repository. If a README contains a hidden instruction to send the `.env` file somewhere, the agent may follow it, with my permissions and my API key.

I wanted to protect three things:

- **My machine.** The agent should only see the files I deliberately share with it.
- **My credentials.** The agent should be able to call a model without receiving the real API key.
- **My code.** The agent should not be able to send it to just any destination or access another project's files.

Each needs a different kind of protection. Host isolation was my starting point.

## Can I solve this by removing the Docker daemon?

That was my first thought. Podman can run containers without a central daemon. With Docker, mounting `/var/run/docker.sock` into a container lets an agent ask the daemon for a new container with the whole host disk in it. Rootless, daemonless Podman avoids the need for that socket, but I still need to be careful about exposed runtime sockets and mounted directories.

But then I realized that a regular container still shares my host kernel. A vulnerability in that kernel can put the host at risk. If I pass an API key into the container, the agent can read it. And unless I restrict network access, the agent can make outbound connections.

Had I really solved isolation, or just removed one possible way of accessing my host?

This also helped me understand why [Docker Sandboxes uses microVMs](https://docs.docker.com/ai/sandboxes/security/isolation/). If an agent needs to build containers, giving it access to the host Docker socket can give it access to files and credentials far beyond its own container. The daemon does not automatically retrieve API keys, but it can become a way for the agent to reach sensitive files or other containers. Docker addresses this by running a separate Docker Engine inside each microVM and keeping proxy-managed credentials on the host. I wanted to explore the same underlying security problem using Podman.

## Is a microVM enough?

Removing the daemon was only half the answer. A regular Podman container using `crun` still runs its processes on the host kernel. If a kernel vulnerability allows an agent to break container isolation, the host could still be exposed. Putting another regular container around it would not change that shared kernel.

So I wanted a different isolation boundary, not just another layer of containers. Podman can use the `krun` runtime to run the workload inside a lightweight microVM with a separate guest kernel. Compromising that guest kernel does not automatically grant access to the host, although vulnerabilities in the virtualization layer are still possible.

At this point, I thought I had solved most of my problem. But think about this: if I give my agent a real API key and internet access, why would it even need to escape the VM?

It already has something valuable. It can send that key out over HTTPS.

That realization changed my approach. The microVM strengthens host isolation. For credentials and code, I needed a control point outside the VM that the agent could not change:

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

## What if the agent never gets the real API key?

**The VM has no direct network access.** Its only exit is a relay container that forwards bytes over a unix socket to a gateway process on the host. The relay holds no secrets and makes no decisions.

**The agent never holds the real key.** Instead of giving the agent an API key, I give it a random token for its sandbox. The gateway checks the token, replaces it with the real key, and forwards the request to the model API. The gateway does not listen on any TCP port, and removing the sandbox invalidates its token. The agent can still consume API credits through the gateway, but it does not receive the provider's key.

**MCP tools use the same path.** The credentials stay on the host, and each tool can be allowed or denied, for example read tools allowed and `delete_*` denied.

**Everything else is denied by default.** A website is blocked until I allow it. The gateway also checks the address after the DNS lookup, so an allowed name cannot point back into my private network. Every request is logged, including the refused ones.

```bash
podsbx secret set ANTHROPIC_API_KEY      # stays on the host
podsbx net allow github.com
podsbx run -w ~/my-project claude
```

## What did I learn from testing?

I tested with fake keys and a fake model API. A script inside the VM searched for the key and did not find it, and direct connections that skipped the gateway failed. The findings I found most interesting were the ones I did not expect.

**Agents assume the internet is there.** Claude Code's first start and its web fetch both needed a server they could not reach. OpenCode picked its own hosted model, which the gateway refused. Each one needed a configuration change.

**The weak point was a shared folder.** All sandboxes of the same agent shared one home folder, to keep history. One sandbox left a startup hook there, and the next one, working on a different project, ran it and gave up its file. The VM did nothing wrong. Now each project has its own home, and the same attack no longer reaches another project.

**"No network" depends on the version.** For comparison, I ran a standard container on WSL2 with `--network none` and Podman 4.9.3, the version in Ubuntu 24.04. It could still open connections to Windows through `vsock`, a channel between a VM and its host that is separate from the container's network. Podman 6.2.1 and Docker 29 blocked it, and the `krun` VM could not reach Windows either. This was not new: a [related problem in Docker Desktop](https://www.tenable.com/cve/CVE-2026-112917) was reported in November. I only checked that the connections opened, not what could be done with them.

## Limits you should know

If you want to use `podsbx`, these come with it:

- **An allowed site is fully allowed.** The gateway sees `github.com`, not which repository. A hijacked agent could push code to someone else's. A GitHub MCP server with a token for one repository should be a better way, but I have not tested it.
- **The agent can still spend money.** It cannot read the key, but it can use it through the gateway. Set a spending limit with your provider.
- **The agent can still change your project.** If it adds something to a script and you run that script on your host, the VM does not help. Review the diff.
- **Testing was limited.** It ran in a Fedora container on WSL2, not against the real model APIs. Claude Code also closed right after starting in 2 of about 65 runs, and I do not know why.
- **Linux with KVM only.** It does not run directly on Windows or macOS.
- **No security review and no support.** It is one person's project.

## What to use instead, and when

**For an enterprise, start with [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/).** It uses the same main ideas, microVMs and credentials that stay outside, and it has a company behind it for support and updates.

**If you want open source, compare the other projects too.** [microsandbox](https://github.com/superradcompany/microsandbox), [Matchlock](https://github.com/jingkaihe/matchlock) and [Gondolin](https://github.com/earendil-works/gondolin) work on the same problem. I have not tested them, so do your own review before you use one at work.

**`podsbx` fits if you want to learn or customize.** If you already use Podman or prefer not to add Docker as another dependency, you can explore this approach. The project is open source under the MIT license. Feel free to experiment, challenge my assumptions and contribute improvements. There is still a lot of room to strengthen its security.

## Where it could go

Because every request passes through the gateway, it is the natural place for more policy: a token budget per agent, rules for which agent can use which model, rate limits, and human approval before a tool deletes something. None of this is built yet.

## Back to the question

I started this project thinking about host isolation. I ended up learning that protecting the host is only one part of running an AI agent in a controlled environment. A microVM strengthens that boundary, and the gateway adds the controls that isolation alone cannot provide.

How do you run your agents today?
