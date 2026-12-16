---
layout: post
title:  "Running AI Agents Within a Secured Boundary with Podman"
summary: "A container was not enough to run AI agents safely, and neither was a VM. What I learned by building a secured boundary with Podman, where it falls short, and what to use in an enterprise."
author: anachary
date: '2026-12-16 01:00:00 -0500'
category: "AI"
thumbnail: /assets/img/posts/ai-agent-sandbox.png
keywords: logical programmer, AI agents, sandbox, Podman, krun, microVM, egress proxy, MCP, Claude Code, Codex, OpenCode, Docker Sandboxes
permalink: /blog/running-ai-agents-safely-with-podman/
---

# Running AI Agents Within a Secured Boundary with Podman

I kept asking the same question about [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/). A container is already isolated from my machine, and I can keep my secret files outside of it. So why would I need another sandbox?

To find out, I built one. `podsbx` runs Claude Code, Codex and OpenCode inside microVMs using Podman, and the [code is on GitHub](https://github.com/anachary/podsbx) under the MIT license.

This is a learning project. For enterprise use there are better options, starting with [Docker Sandboxes](https://docs.docker.com/ai/sandboxes/), and I cover them at the end. I also had help: the MCP gateway was mostly pair programming with Claude Code, and Claude Code wrote the network proxy and the unit tests.

## The risk is access, not only escape

A coding agent runs commands, and it acts on text it reads in the repository. If a README contains a hidden instruction to send the `.env` file somewhere, the agent may follow it, with my permissions and my API key.

So there are three things to protect: my machine, my credentials and my code.

## A container covers part of the first one

My first argument was that Podman has no daemon. With Docker, mounting `/var/run/docker.sock` into a container lets an agent ask the daemon for a new container with the whole host disk in it. Podman removes that particular problem.

The rest stays. A container is a process on my kernel, so a kernel bug can be a way out. The API key is still inside it. And by default, the agent can send data anywhere.

## A VM covers the machine, and nothing else

Podman can start a container with the `krun` runtime, which puts the workload in a microVM with its own kernel. An agent that breaks that kernel is still inside the VM.

I expected that to be the whole answer. But put a real API key in that VM and leave the internet open, and the agent has no reason to escape. It can send the key out over HTTPS.

That was the main lesson for me. The VM protects the host. Credentials and code need a control point outside the VM, where the agent cannot change it:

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

## One exit, and the policy lives there

**The VM has no network.** Its only exit is a relay container that forwards bytes over a unix socket to a gateway process on the host. The relay holds no secrets and makes no decisions.

**The agent never holds the real key.** It gets a random token for its sandbox. The gateway checks the token, replaces it with the real key, and forwards the request to the model API. The gateway does not listen on any TCP port, and removing the sandbox ends the token.

**MCP tools use the same path.** The credentials stay on the host, and each tool can be allowed or denied, for example read tools allowed and `delete_*` denied.

**Everything else is denied by default.** A website is blocked until I allow it. The gateway also checks the address after the DNS lookup, so an allowed name cannot point back into my private network. Every request is logged, including the refused ones.

```bash
podsbx secret set ANTHROPIC_API_KEY      # stays on the host
podsbx net allow github.com
podsbx run -w ~/my-project claude
```

## What testing showed

I tested with fake keys and a fake model API. A script inside the VM searched for the key and did not find it, and direct connections that skipped the gateway failed. The more useful results were the ones I did not expect.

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

**`podsbx` fits if you want to learn or customize.** It is small enough to read, it does not depend on Docker, and you can change the gateway for your own needs, within the limits above.

## Where it could go

Because every request passes through the gateway, it is the natural place for more policy: a token budget per agent, rules for which agent can use which model, rate limits, and human approval before a tool deletes something. None of this is built yet.

## Back to the question

Why put another sandbox around a container? Because the container was never protecting the things I was most worried about, and the VM alone was not either. The isolation matters, but the control point outside it matters more.

How do you run your agents today?
