+++
author = "Mark Barta"
title = "spwn, Six Months Later"
date = "2026-12-13"
description = "A weekend context manager turned into a self-hosted orchestrator for Claude Code. What it does now, and what I threw away to get there."
tags = [
    "AI Engineering",
    "Context Engineering",
    "spwn",
]
categories = []
draft = true
+++

In June I wrote about [my context engineering workflow](/posts/context-engineering/) and a little tool I hacked together one weekend to support it. I called it spwn. I ended that post saying it was a proof of concept, built around the way *I* keep context straight, and that I wasn't sure it would survive contact with anyone else's workflow.

It survived. It also turned into something pretty different from what I started with. The repo has about 730 commits now, and roughly 600 of them landed in October alone. Somewhere in there, spwn started building itself.

So here's what spwn is today, how it got here, and what I learned by throwing most of the first version away.

## What spwn is now

The one-line version: **spwn runs Claude Code in parallel, and gives every session its own conversation, its own git branch, and its own environment.** It runs on your laptop, a server, or a Kubernetes cluster, and you drive it from the browser. It runs the same `claude` CLI you already have. It never proxies your API traffic.

The original idea is still at the center. A Claude conversation is a straight line, and real work isn't. You chase an idea, it stalls, you back out and try another angle, and you want to bring the good parts back together. In June that meant branching the *conversation*. Now a fork branches the conversation **and the code** at the same time. The child session inherits the parent's full history and gets its own git worktree on its own `spwn/<id>` branch. The parent keeps running, untouched. The forks show up as a tree in the sidebar, so I always know which session came from where.

Everything else grew out of one question: once you have five or ten of these running at once, what breaks?

## Worktrees isolate files, not services

The first thing that breaks is the environment. A fresh git worktree has no `node_modules`, no `.env`, no database, and it shares your ports with every other session. Ten agents running `npm run dev` on port 3000 is not a good time.

My first fix was a built-in docker-compose integration. It worked, and I hated it. It was too opinionated about how *my* stack was set up, and it would never fit anyone else's.

So I ripped it out and replaced it with hooks. A hook is just a shell script that runs on a session lifecycle event (`session-created`, `session-ready`, `session-turn`, `session-deleted`), with the session's details passed in as environment variables. spwn runs the script and has no opinion about what's in it.

The trick that made this click was letting a hook talk back. If your `session-created` hook starts a container and prints an `exec` prefix, spwn runs that session inside it from then on: the agent, every shell, the builds, the tests, even the in-browser VS Code. One session can be on Node 18 and another on Node 22, and neither knows the other exists. spwn itself ships zero Docker code. When the session is deleted, the teardown hook takes the container with it.

I even moved spwn's own built-in behavior, like creating the worktree and taking checkpoints, into default hook scripts you can read, reorder, or delete. What spwn does to your session is all in view.

## Ten sessions, one reviewer

The second thing that breaks is me. With ten sessions going, I'm the bottleneck, and I can't tell which one is waiting on me.

That's what the **Fleet** is for. It's spwn's home screen: every session across every project, sorted by whether it needs you. Sessions blocked on a permission prompt or a question sit at the top as an inbox, and you can answer most of them right there without opening the session. Below that are the ones ready for review, the ones still working, and the ones landing.

It sounds like a small thing. It changed how I work more than almost anything else. Running a lot of agents stopped feeling like babysitting a wall of terminal tabs.

## Branches collide at merge time

The third thing that breaks is landing the work. Parallel is easy now. Landing is the hard part. Two agents touch the same file, and every conflict between their work lands on you.

spwn's answer has a few pieces. It warns you when two sessions are circling the same files, before they collide. When a session's branch conflicts with its base, **Sync** hands the conflict back to the agent that wrote the code instead of to me. That agent has the full context of why it made each change, so it's in a much better spot to resolve it than I am. And finished work lands through a merge queue that tests the merged result, not just the branch, and sends failures back to the agent that owns them.

## Managers and workflows

Once landing worked, the obvious next question was: who decides what to work on?

**Workflows** are scripts in `.spwn/workflows/` that start sessions, prompt them, wait for their replies, and decide what happens next. One session per GitHub issue. A board with a role per column. Whatever your process is, it's code in your repo, not a feature in spwn. The sessions a workflow starts are ordinary sessions, so you can watch one work or take it over.

On top of that there's a **manager**: an agent session whose job is to own a workstream. It reads the todos and the runs, proposes what to start next, and hears about every merge. It doesn't keep state in its own head. spwn writes it a brief from the runs and todos, so when a manager's context fills up you just delete it and start a fresh one from the same brief. That's the same lesson from my June post: don't trust a long, drifting conversation to be the source of truth.

## What I threw away

Looking back at the history, the most useful thing I did was delete things.

- **The custom chat UI.** Two days in, I replaced Claude's TUI with my own chat UI built on the SDK. A few weeks later I threw it out and went back to running the real `claude` TUI in a terminal pane. Keeping up with Claude Code's own interface was a losing game, and people already know how to use it.
- **The desktop app.** spwn started as a Tauri desktop app. In August I turned it into a CLI and a web server, which is what made it possible to run it on a server or a cluster and open it from anywhere. (Funny enough, there's a native desktop client again now. This time it's a thin client that talks to a spwn server.)
- **Worktrees, the first time.** I added per-session worktrees on day two and ripped them out the same day. They came back three weeks later once I understood the problem better, and they're now the foundation of the whole thing.
- **The compose integration**, as above. Replaced by a few lines of shell.

Every one of those followed the same pattern: I built the opinionated version, used it, and found a more general primitive underneath. The second version was always smaller.

## spwn builds spwn

The part I still find a little surreal is that most of spwn is now built in spwn. Around a hundred of the pull requests in the repo came from `spwn/` session branches. The design notes (there are 29 of them) mostly started as a session's report. A todo goes to a run, the run's agent writes the code and the PR, the merge queue lands it, and the manager hears about it.

That's not to say I'm out of the loop. I'm reviewing more than ever. But the work I do has shifted from writing code and keeping sessions straight to deciding what's worth doing and whether it's right.

## Where it's going

The near-term list is bringing the same branch-the-conversation-and-the-code model to agents beyond Claude Code, better remote sessions, and exporting a session's conversation and work out of spwn in a portable format.

In June I said the right answer probably isn't one memory system or one spec format for all of us, and that what we need is a way to branch, keep, and throw away context that bends to how you actually think. I still believe that. What I didn't expect was how much of that "bending" would turn out to be plain shell scripts and code in your own repo, with spwn just running them.

If you want to try it, the docs are at [spwn.gg](https://spwn.gg), and it's one `docker run` to get started. I'd love to hear what breaks.
