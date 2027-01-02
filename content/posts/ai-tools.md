+++
author = "Mark Barta"
title = "The Tools Behind My Agent Setup"
date = "2027-01-02"
description = "How I use bb, spwn and CodeGraph to run several coding agents at once, give each one a working copy of the app, and help them find their way around the code. With the files to copy."
tags = [
    "AI Engineering",
    "Dev Environments",
    "Developer Tools",
    "spwn",
]
categories = []
draft = false
+++

In [the last post](/posts/accelerating-with-ai/) I said that before you switch models, you should find out whether an agent can start your app, use it, and tell that it broke something. That post was mostly about why. This one is about what I use to do it, with enough detail that you can set it up yourself.

There are three tools. [bb](https://getbb.app/) is where the agents run. [spwn](https://github.com/spwn-gg/envs) gives each of them its own running copy of the app. [CodeGraph](https://github.com/colbymchenry/codegraph) helps them find their way around the code. I build spwn, so I'm biased about that one. All three are open source and run on your own machine, and you can start with any one of them.

## bb runs the agents

Once you have more than two or three agents going, terminal tabs stop working. You forget which one is waiting for you and which one finished twenty minutes ago.

bb puts each piece of work in its own thread. You can watch a thread, step in and correct it, or hand it to another agent. It works with Claude Code, Codex, Cursor and a handful of others, using the subscriptions you already pay for, so you can have one model write the change and a different one review it. It also has a command line tool that the agents can use, which means an agent can start other threads and wait for them.

The part that matters most for this post is smaller. When you start a thread, you can have bb create a git worktree for it, and if your repo has a file called `.bb-env-setup.sh`, bb runs it before the agent starts. There's a matching `.bb-env-teardown.sh` that runs before the worktree is removed. Those two files are where everything else plugs in.

To try it, get the desktop app from [getbb.app](https://getbb.app/) or run `npx bb-app@latest`. It's a young project and changes quickly. It also sends anonymous usage data unless you set `BB_TELEMETRY=false`.

## spwn gives each one a copy of the app

A worktree gives an agent its own files. It doesn't give it its own database or its own port 3000, and [that's what broke](/posts/spwn-environments/) the first time I ran ten agents at once.

If you read [my earlier post on spwn](/posts/spwn/), that one was about the app. The environment part is now its own open source tool, and it works with whatever you run your agents in. You describe your stack in a `spwn.yaml`, and `spwn up` starts a separate copy of it for the worktree you're in.

Here's one for a web app with a Postgres database:

```yaml
version: 1
name: shop

services:
  web:
    run: npm run dev -- --port $HTTP_PORT
    ports: ["http"]
    environment: { DATABASE_URL: "{{ volumes.pgdata.url }}" }
    depends_on: [postgres]

  postgres:
    image: postgres:17
    ports: ["pg:5432/tcp"]
    environment: { POSTGRES_HOST_AUTH_METHOD: trust }
    volumes: ["pgdata:/var/lib/postgresql/data"]
    healthcheck: { cmd: "pg_isready -q -h 127.0.0.1 -p {{ ports.pg }}" }

hooks:
  provision:
    - name: seed
      run: psql "{{ volumes.pgdata.url }}" -q -f db/seed.sql
      depends_on: [postgres]
      inputs: ["db/**"]

volumes:
  pgdata:
    source: snapshot:seeded
    url: "postgres://postgres@127.0.0.1:{{ ports.pg }}/postgres"

snapshots:
  seeded:
    volumes: [pgdata]
    inputs: ["db/**"]
```

It should look familiar if you've used Docker Compose. If you already have a Compose file, `spwn init` will draft this from it. The seed step here runs on your machine, so this version needs `psql` installed. To get spwn itself, grab a binary from the [releases page](https://github.com/spwn-gg/envs/releases) or run `go install github.com/spwn-gg/envs/cmd/spwn@latest`.

The first time you run it, spwn seeds the database and saves a snapshot. Every environment after that starts from the snapshot, so you only wait for the seed again when something in `db/` changes. Set the `name`, because the snapshot is shared between worktrees with the same name, and the default is the folder name.

Each copy gets its own ports and its own address, something like `http://http.rvb7.localhost:8642`, so you can open what any agent is building without working out which port it landed on.

The command I'd point you to is `spwn reset`. It puts the database back to the seeded snapshot. An agent that has deleted half the orders table while testing something can get back to a clean start by itself, without asking you and without touching anyone else's data. There's also `spwn fork`, which copies the whole running environment, for when it wants to try a risky migration on something it can throw away.

`spwn install` connects this to Claude Code, so the agent can check status, read logs, reset and fork its own environment and nobody else's. spwn also writes a short file, `.spwn/AGENT.md`, with the ports, the addresses and when to reset or fork.

It's early. Version 0.1 is out, and it runs on macOS and Linux but not on Windows outside WSL. How fast a copy is depends on your disk. On a Mac it clones the data and pauses the original for a moment, about a quarter of a second in the project's own test with a 3 GB database. On a plain ext4 Linux disk it has to copy everything.

## CodeGraph helps them find things

Give an agent a question about a codebase it hasn't seen and watch what it does. It searches for a word, opens a file, searches for another word, opens four more files, and eventually works out what calls what. Then the next session starts from zero and does it again.

CodeGraph does that work once. It reads your repo and builds a local index of the functions, what calls them and what depends on them, and keeps it up to date as files change. The agent asks it one question, like "how does checkout reach the payment service", and gets back the code involved and what else a change there would affect.

The project's [own benchmark](https://github.com/colbymchenry/codegraph#benchmark-results) ran Claude Code on seven open source repos, with one question about the architecture of each. With the index it made 88% fewer tool calls and cost 44% less on average. Those are their numbers, and they're about answering questions, not finishing changes. They also publish the downside, which I appreciate. The answers are big and they stay in the context window, about 80% more of it by the end of a long session. So I'd expect the most from it on a large repo, and not much on one the agent can already read in a few steps.

This is also why I'd skip the long tour of the codebase in your `CLAUDE.md`. The agent can look up how the code fits together. Save that file for the things it can't look up, like the rule that staff accounts don't count as customers.

Setting it up is two commands, and then one per repo. It asks about anonymous usage stats when you install it, and you can say no:

```bash
npm i -g @colbymchenry/codegraph
codegraph install   # connects it to your agents
codegraph init      # run this inside a repo
```

## Putting them together

This is where those two bb files come in. Commit this as `.bb-env-setup.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

npm ci
codegraph init
spwn up
```

And this as `.bb-env-teardown.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail

spwn down
```

Add `.codegraph/` and `.spwn/` to your `.gitignore`. A new worktree doesn't come with an index, which is why `codegraph init` is in there.

Now when you start a thread, bb makes the worktree, the script installs the packages, builds the index and starts the app with seeded data, and only then does the agent begin. If the script fails, the thread doesn't start. I think that's the right behavior, because the alternative is an agent that can't run the app and doesn't tell you. When the thread is gone, so are its database and its ports.

The last piece is telling the agent to use it. In `CLAUDE.md`, or `AGENTS.md` if you use something else:

```markdown
- Your app is already running. Read .spwn/AGENT.md for its address and ports.
- If you break the data, run `spwn reset`.
- A change isn't done until you've opened the page you changed and run the
  end-to-end tests. Put the command and its output in the pull request.
```

## What these don't do

Go back to the list in the last post and you'll notice some of it is missing.

None of these gives you a preview environment. The address spwn hands out only works on your own machine, so it's no use to the designer who wants to click around before you merge. That still has to come from wherever you deploy.

They don't write your end-to-end tests either. CodeGraph has a command, `codegraph affected`, that lists the tests a change could break, and it's handy for running a quick subset while the agent works. But it follows imports. A browser test that opens `/checkout` and clicks the button doesn't import any of your code, so it won't be on the list. Run all of those before you merge.

And nothing here decides whether the change was a good idea. That's still you.

## If you only do one thing

Start with the environment, whether that's spwn or a Compose file and a shell script. Running more agents doesn't help much if none of them can run the app, and a better map of the code won't tell an agent that the page is broken. Once one agent can start the app, break it and put it back without your help, add a second one.

If you've put this together from different parts, I'd like to hear what you're using.
