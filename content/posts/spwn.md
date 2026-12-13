+++
author = "Mark Barta"
title = "spwn Is Not an Orchestrator Anymore"
date = "2026-12-13"
description = "A weekend context manager became an orchestrator for Claude Code, and then I took the orchestration out. What spwn is now."
tags = [
    "AI Engineering",
    "Context Engineering",
    "spwn",
]
categories = []
draft = true
+++

In June I wrote about [my context engineering workflow](/posts/context-engineering/) and a little tool I hacked together one weekend to support it. I called it spwn. I ended that post saying it was a proof of concept, built around the way *I* keep context straight, and that I wasn't sure it would survive contact with anyone else's workflow.

It survived. Then it turned into an orchestrator. Then I took the orchestration out.

This is the story of those three versions, and what spwn is now.

## Version one: branch the conversation

The first spwn was a desktop app for one problem: a Claude conversation is a straight line, and real work isn't. You chase an idea, it stalls, you back out, you try another angle. I wanted to fork a conversation, chase a side question, and pull the good part back into the parent without losing the thread.

Within a few weeks a fork branched the code too. Every session got its own git worktree on its own branch, so the child inherited the parent's whole conversation *and* had a checkout of its own to work in. That idea is still at the center of everything spwn does.

## Version two: run everything around Claude Code

Once forking was cheap, I was running five or ten sessions at a time, and spwn grew to handle everything that breaks when you do that.

Worktrees isolate files, not services, so spwn got hooks: plain shell scripts that run when a session is created or deleted, which can stand up a container and hand spwn an `exec` prefix so the whole session runs inside it. I was the bottleneck reviewing ten sessions, so spwn got the Fleet, an inbox of every session sorted by whether it needs you. Agents' branches collided at merge time, so spwn got a merge queue that hands a conflict back to the agent that wrote the code.

Then it got workflows, roles, and managers: agent sessions whose job was to own a workstream, read the todos, and decide which runs to start. By October the docs called spwn a "self-hosted orchestrator for Claude Code," and that's what it was.

It worked. It also had a problem I didn't see until I wrote it down.

## The problem with orchestrators

Every orchestrator has an opinion about how agents should work together. Mine was baked into the core: a manager sits over runs, each run answers to one lead, and work flows down a tree. The design canvas I was building next had the same issue. It was built around one way of describing a system, and that way was hard-coded too.

Those opinions are exactly the kind of thing I said in June shouldn't be one-size-fits-all. I didn't want one memory system or one spec format for everyone. And here I was shipping one coordination model for everyone.

So I took them out. The [design note](https://github.com/spwn-gg/spwn/blob/main/design/038-mods-coordination-and-leases.md) that did it says it in one line: **coordination is policy.** Who hears a comment, who owns a part, when work starts, how a question climbs: none of that belongs to spwn. It belongs to whoever sets up the project.

## Version three: a workspace for people and agents

What's left is closer to an IDE than an orchestrator. The docs moved to [ide.spwn.gg](https://ide.spwn.gg) this week, which says a lot about where my head is.

**It's a native app now.** The browser UI is giving way to a desktop app built on GPUI (Zed's UI toolkit), talking to a spwn server. The server can be on your laptop or on a box you SSH into. You still type into the real `claude` TUI in a pane, and it can run Codex and pi too.

**Designs are documents people and agents share.** Before anyone builds, you can draw the system (C4 diagrams), write a spec or an RFC, and cut the change into a plan. People mark them up on a canvas. Agents read the same document as text with stable ids and edit it like a file. A design can even point at the real interface in the code, a protobuf service for example, and spwn shows you where the design and the code have drifted apart.

**Every feature is a mod.** This is the part I'm most excited about. A mod is a feature with three faces: a UI for people, commands for scripts and agents, and a skill that teaches agents how to use it. The rule that makes it work is that the UI can only act through the same commands an agent calls. When I click a button and an agent calls a tool, they go through the same door and the same permission check. Specs, plans, RFCs, C4 diagrams, code review, the team settings, even the window's frame are mods now. If you don't like how one works, you can write your own.

**Coordination happens through the work, not a boss.** Instead of a manager handing out tasks, workers take a lease on a branch and claim the paths they're going to change. Several can share one branch without stepping on each other. A collision map shows who is circling the same files, and the merge queue predicts conflicts before they happen. The one thing that stays fixed is that there's one gate to `main`.

## What I learned

Looking back at the history, the most useful thing I did over and over was delete things. I built a custom chat UI and went back to the real Claude TUI. I built a Docker integration and replaced it with a few lines of shell. I built a manager and turned it into one policy among many. Each time, I built the opinionated version first, used it, and found a smaller, more general primitive underneath.

The orchestrator was the biggest version of that. It was the right thing to build, because I wouldn't have found the primitives without it. But the thing I actually wanted in June was never a system that runs agents for me. It was a place where I and the agents can look at the same work, argue about it, and change it together, with the rules of how we do that written by me and not by the tool.

That's what I'm building now. It's early, and a lot of it is still moving. If you want to follow along, the code is at [spwn-gg/spwn](https://github.com/spwn-gg/spwn) and the docs are at [ide.spwn.gg](https://ide.spwn.gg). I'd love to hear what you'd build as a mod.
