+++
author = "Mark Barta"
title = "Ten Agents, One Laptop"
date = "2026-12-13"
description = "Running agents in parallel breaks in boring ways: port clashes, shared databases, the wrong Node version, a dev server nobody stopped. Here's how spwn keeps them out of each other's way."
tags = [
    "AI Engineering",
    "Dev Environments",
    "spwn",
]
categories = []
draft = false
+++

The first time I ran ten agents at once, none of them failed because the model got something wrong. They failed because they were all on my laptop.

Two agents started the dev server on port 3000 and one of them lost. One agent's test run dropped the database another was halfway through migrating. An agent that needed an older Node version had nowhere to get it. Something wrote to `/tmp` and something else read it. And when I deleted a session, the dev server it had started kept running, holding the port for whoever came next.

None of that is an AI problem. It's what happens whenever several people work on one machine, except agents do it faster and never stop to ask whose server that is. If you want to run agents in parallel, this is the wall you hit first. It's also the part of [spwn](/posts/spwn/) I've rebuilt the most.

## Separate files aren't enough

Most parallel-agent setups stop at git worktrees: every agent gets its own branch and its own folder. spwn does that too, and it solves the obvious problem. Agents stop editing each other's files.

But your project isn't just files. It's a toolchain, a database, some ports, a temp folder, and whatever processes are running. Worktrees share all of it. So agents that can't see each other's code still trip over each other everywhere else.

What each agent really needs is its own environment: its own versions of things, its own data, its own ports, and a clean slate when it's done.

## Give each agent a box

In spwn, when a session starts, a short setup script you write can stand up a box for it: a Docker container, a Kubernetes pod, a VM, a remote machine over SSH. Everything the agent does then runs inside that box. Its terminal, its builds, its tests, the shells you open to poke at it. When the session is deleted, a matching script tears the box down.

From the agent's side nothing changes. It edits the same files you see, and you watch its changes land in your editor as it makes them. It just can't break your machine's setup, or anyone else's.

spwn doesn't care what the box is. It runs whatever you tell it to run, so the choice of Docker or Kubernetes or nix lives in a script your project owns, not in the tool. A project that needs Node 18 and Postgres 15 pins them there, and the agents get exactly that.

## A database each, without a server each

The most common question is about databases. Giving every agent its own Postgres server works, but it's minutes of startup and gigabytes of memory per agent, mostly for nothing.

The setup I use instead starts one database server and gives each agent its own database inside it. Agents can migrate, seed and wipe their data as much as they like without touching anyone else's, and starting a new one takes a moment instead of minutes. Each agent's app gets its own port, and the setup script hands you the link so you can open what that agent is building. When a session goes, its database goes with it, and the shared server stays up for everyone else.

## When agents share a branch

There's a harder version of the problem. Sometimes the work is one feature, and several agents work on the same branch at once, each owning a different part. Now they really are in the same code, and every problem comes back, plus a new one: an agent's half-finished edit can break the build for the agent next to it.

The new spwn handles this by giving each agent its own private view of the branch. It sees the shared code plus its own changes, and nobody else sees those changes until it commits them. That keeps one agent's broken work-in-progress out of everyone else's build, while they still share the build itself, so nobody waits for a full rebuild. Each agent also gets its own temp folder and its own range of ports, so two dev servers never fight over 3000.

And when an agent's turn on the work ends, everything it started stops with it, including the dev server it forgot about. The next agent starts clean.

This works best on Linux today. On a Mac each agent gets a quick copy-on-write copy of the branch instead, which is newer and less tested.

## What it adds up to

The goal is that adding an agent costs you nothing but the agent. You shouldn't have to think about which port is free, which database is safe to wipe, or what's still running from yesterday. Spin up ten, delete eight, and your machine is exactly how you left it.

A few things it isn't. It keeps agents' setups apart, but it isn't a security sandbox: the box can still reach your files and your Claude login. And it doesn't hand your GitHub credentials into a box your project defines; if an environment needs GitHub, you give it its own token.

If you want to try it, the recipes for Docker, Kubernetes and a shared database are in the [dev environments docs](https://ide.spwn.gg/hooks/dev-environments/). And if you've solved this a different way, with VMs, nix or something I haven't thought of, I'd like to hear about it.
