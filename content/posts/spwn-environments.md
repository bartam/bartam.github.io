+++
author = "Mark Barta"
title = "An Environment Is a Prefix"
date = "2026-12-13"
description = "How spwn gives every agent its own toolchain, database and ports without knowing anything about Docker, and why the same trick now runs spwn's own workers."
tags = [
    "AI Engineering",
    "Dev Environments",
    "spwn",
]
categories = []
draft = true
+++

In my [spwn post](/posts/spwn/) I mentioned in one sentence that worktrees isolate files, not services, and that spwn grew hooks to fix it. That sentence hides most of the work of running ten agents at once. This post is about it.

## Worktrees aren't enough

Every spwn session gets its own branch in its own git worktree. That keeps agents out of each other's files, and it's the idea everything else is built on.

But the files are the easy part. Ten worktrees on one laptop still share one Node, one Python, one Postgres, one set of ports and one `/tmp`. Two agents both run the dev server on port 3000 and one of them loses. One agent's test run drops the database the other one is migrating. A session that needs a different version of anything has nowhere to go.

So a session needs an environment, not just a checkout.

## spwn has no Docker code

The obvious move is to build Docker support into the tool. I did that once, in an early version. I replaced it with a few lines of shell, and it's still the change I'm happiest about.

spwn runs hook scripts when a session is created and deleted. A `session-created` hook can start whatever it likes (a container, a pod, a VM, an SSH session) and then print one line back:

```sh
echo "::spwn:set:: exec=docker exec -it -w $SPWN_WORKTREE spwn-$SPWN_TERMINAL_ID"
```

That's the whole interface. spwn puts that prefix in front of every process it starts for the session: the agent's TUI, the shells you open on it, its builds and tests, the browser editor. It never looks inside. It doesn't know it's talking to Docker, and it doesn't care.

A couple of extra keys cover the edges. `execHeadless` is the same prefix without a terminal, for scheduled runs whose output spwn parses as JSON lines (a TTY would mangle them). `execBin` names the agent's binary inside the box, and `execShell` picks the shell. If the hook doesn't report anything, the session just stays on the host.

What stays on the host matters as much as what goes in. spwn's own hooks, the per-turn commits and checkpoints, and your editor and `git` all run outside. The environment isolates the toolchain, not the files. The worktree is mounted in, so you see the agent's edits the moment it makes them.

## The one rule: same path inside and out

The part that took me longest to get right is boring: every mount has to use the same absolute path on both sides.

Two things break, silently, if it doesn't. Claude Code finds a session's transcript by a slug of its working directory, so a different path inside the container is a different conversation, and spwn's timeline, turn detection and rewind all quietly stop working. And a worktree's `.git` is a file that points at the main repository by absolute path, so that path has to exist inside the box too. The example hook asks git for the real shared git directory instead of guessing, because guessing is wrong as soon as the project is a subfolder of the repo.

No error, just a session that half works. That's the kind of bug I'd rather design out than document.

## Share the server, not the database

The recipe I use most adds Postgres, and the interesting decision is what to share. One Postgres per session is minutes of startup and gigabytes of memory for nothing. So the hook starts one database server, once, and gives each session its own database inside it (`session_<id>`), passed in as `DATABASE_URL`. The app container publishes its port on whatever free port Docker picks, and the hook writes the URL down so you can open the preview.

Teardown drops the session's database and its container and leaves the shared server alone, because other sessions are still using it.

The same shape works on Kubernetes when spwn itself runs in a cluster: a pod per session instead of a container, pinned to spwn's node and sharing its home volume so the paths line up. It's a different script reporting the same one line.

## Things I had to learn the hard way

- **Hooks are synchronous.** A hook that runs `docker pull` looks exactly like a hung session. The example checks the image is already there and stays on the host if it isn't.
- **It's a boundary, not a sandbox.** The container shares your `~/.claude` login and can write to your worktree. It keeps toolchains apart. It doesn't keep a hostile agent in.
- **Credentials don't follow you in, on purpose.** spwn hands sessions a GitHub token through files under its own data folder, and those files don't get bind-mounted into an image the project controls. If the environment needs GitHub, give it its own token.
- **Tear down with `rm`, not `stop`.** A container started with `--restart unless-stopped` that's merely stopped comes back the next time Docker restarts.

## The same trick, one level down

Here's the part I didn't plan. In the new spwn, several workers can share one branch, each holding a lease on the paths it's changing. That brings back every problem worktrees solved, because now the agents really are in the same checkout.

The fix is a private view per worker. On Linux, each worker sees the branch through an overlay: the branch's checkout underneath, read-only, and a layer of its own on top. Its unfinished edits land in its layer, and its neighbours never see them until they're committed. Every worker's view sits at the same path, each in its own mount namespace, which is the same-path rule again: build tools record absolute paths, so it's the only way workers can share one build without silently running each other's code. Each worker also gets its own `TMPDIR` and a small range of ports through its environment, and its processes run in their own pid namespace, so when its lease ends, everything it started (including the dev server it forgot about) ends with it.

macOS has no overlayfs, so there a worker gets a copy-on-write clone of the branch instead. That part is newer and less tested.

And how does spwn put a worker into its view? It hands the worker's session an `exec` prefix. The same field a hook fills with `docker exec` gets filled with a command that enters the worker's namespace. The thing I built so other people could plug in containers turned out to be the thing spwn needed for itself.

## What I took from it

The smallest interface I could get away with was a string you put in front of a command. Every time I've been tempted to make it smarter, by teaching spwn about containers or pods or images, the prefix has turned out to be enough, and the knowledge stayed in a script the project owns and can change.

It's the same lesson as the rest of spwn: build the opinionated version, use it, then look for the smaller primitive underneath. The recipes, the caveats and the exact keys are in the [dev environments docs](https://ide.spwn.gg/hooks/dev-environments/). If you've wired spwn into something I haven't thought of, a VM, a remote box, a nix shell, I'd like to hear how.
