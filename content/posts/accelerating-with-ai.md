+++
author = "Mark Barta"
title = "Why Hasn't AI Made Your Team Faster?"
date = "2027-01-01"
description = "For leaders who bought the tools and aren't seeing the speed. Before you switch models, find out whether an agent can run your app and tell that it broke something."
tags = [
    "AI Engineering",
    "Engineering Leadership",
    "Dev Environments",
    "Testing",
]
categories = []
draft = false
+++

You bought the licenses, your engineers use them every day, and if you're honest the roadmap is moving about as fast as it did before. Maybe your own boss has started asking about it. Meanwhile everything you read says other teams are shipping twice as much.

I started writing this after reading [a thread on r/cscareerquestions](https://old.reddit.com/r/cscareerquestions/comments/1yvugsg/fellow_senior_software_engineering_managers_how/) addressed to other engineering managers. What I took from it is that plenty of people and teams still haven't worked out how to get faster with AI.

You have company, and the data is less settled than it sounds. [Faros](https://www.faros.ai/research/ai-acceleration-whiplash) looked at 22,000 developers and found that with heavy AI use, teams finished 66% more epics. Incidents per pull request also more than tripled, and deployments per week went down. [LinearB](https://linearb.io/resources/ai-engineering-productivity-gap) looked at 83,000 developers and found the heaviest users roughly doubled how much they merged in a year, while people who didn't use AI stayed about flat. Both companies sell tools for this, and neither can prove AI was the cause.

I think both can be true. AI makes writing code faster, and then you find out whether the rest of your setup can keep up. So before you switch models, buy another tool or send everyone to prompt training, I'd find out one thing. Can an agent start your app, use it, and tell that it broke something?

For a lot of teams I suspect the answer is no. The agent can edit files and maybe run the unit tests, and everything after that is up to a person. Your engineers were already busy, and now they have several times as much code to check. If that's where you are, they aren't using AI wrong. They're missing something that only gets built if you make room for it.

This is the setup I have in mind, and the rest of this post goes through the pieces.

![Diagram of a team working with agents. Engineers decide what to build, instructions and skills guide the agents, each agent works in its own local environment and opens a pull request with proof. A preview environment and end-to-end tests check it, people review by risk, and it goes to production. Failures go back to the agent, and a bug that gets through becomes a new test.](/img/ai-team-setup.svg)

## Start with a local environment

An agent that can't run your app is guessing. It reads the code, writes something that looks right, and says it's done. Your engineer pulls the branch, starts everything up, clicks the button, and it doesn't work. Then they paste the error back in, and they do that all afternoon. You're paying for an agent, and a senior engineer is doing its testing.

If the agent can start the app itself, load some realistic data and click through the page it just changed, most of that loop happens without anyone watching. It also does more to steer the agent than a better prompt would, because the agent can see for itself that it's wrong.

You don't need to read any code to find out where you stand. Ask how long it takes a new hire to get the app running. If the answer is two days and some help from whoever set it up, your agents are stuck in the same place, except they won't ask for help. They'll mock the part that doesn't start and keep going. What you want is one command that installs the right versions, starts the services, fills the database with data that looks like yours, and gives you a clean slate when you run it again. Your engineers have probably been asking for this for years, and it kept losing to features. Now there's a much better reason to say yes.

It has to work in copies, too, because the next thing your engineers will want is to run several agents at once. The first time I ran ten agents at once, none of them failed because of the model. They failed because [they were all on my laptop](/posts/spwn-environments/), fighting over the same port and wiping each other's database. Separate git worktrees only keep the files apart. Each agent also needs its own ports and its own data. For the database, I run one server and give each agent its own database inside it, which takes a moment to create instead of minutes.

Your team doesn't have to build this from nothing. Three tools to look at:

- [Docker Compose](https://docs.docker.com/compose/) is the place to start for most apps. You describe the services in one file and bring them all up with one command. Give each copy its own [project name](https://docs.docker.com/compose/how-tos/project-name/) and you can run several side by side, as long as they don't claim the same ports.
- [Tilt](https://docs.tilt.dev) is worth a look if you have a lot of services or run on Kubernetes. It starts everything, watches the code, and updates what's running when something changes.
- [spwn](/posts/spwn/) is the one I build, so I'm biased. It's for running several agents at once. It runs a setup script when an agent's session starts and a cleanup script when it ends, so each one gets its own copy, and that script can call Docker Compose or whatever you already use.

Setting this up doesn't mean the agent will use it. Left alone, it'll often edit the code, decide it looks right and stop. Here's what I'd have your team do about that, in this order:

1. Put the commands in the instructions file the agent reads at the start of every session, which is `CLAUDE.md` for Claude Code and `AGENTS.md` for most others. It needs the command that starts the app, the one that runs the tests, and a line saying a change isn't done until both have been run.
2. Write the longer steps down as a [skill](https://code.claude.com/docs/en/skills.md), which is a page of instructions the agent opens when it needs them. This is where you explain how to log in with the test account, load the sample data, find the logs and reset everything.
3. Give it a browser. With something like [Playwright's tools for agents](https://playwright.dev/docs/getting-started-cli), it can click through the page it changed instead of only checking that the server started.
4. Let it run those commands without asking. If someone has to approve every restart, they'll stop watching or the agent will stop trying. It's a much easier thing to allow when the environment only has fake data in it.
5. Ask for proof. The agent should finish with the command it ran and what came back, or a screenshot of the page, and that should go in the pull request.

If it still skips the step, stop relying on the instructions. Claude Code has [hooks](https://code.claude.com/docs/en/hooks-guide.md) that can run your tests whenever the agent tries to finish, and send it back to work if they fail. Use a quick set of tests for that, and leave the full suite for the pull request.

You can check whether any of this worked without reading code. Open a few recent pull requests from agents and look for the proof. If it isn't there, the agent probably isn't running the app.

## Then give every pull request a preview

The local environment is for the agent. A preview environment is for everyone else. Every pull request gets its own running copy of the app with a link, and it goes away when the pull request closes.

Reading a diff was never a great way to find out what a change does. It's worse when the diffs are bigger and nobody on the team wrote them by hand. With a link, the reviewer can try the thing. So can the designer, or the product manager who asked for it, and they can do it before it merges.

One shared staging server won't get you there. It was fine when a few changes landed in a day. When there are twenty in flight, staging is always broken by something, and nobody can tell whose change did it. A preview has one change in it, so if it's broken you know why.

It's also the closest thing to production that you can test before merging. The local setup will always cut some corners. The preview should go through the same build and the same deploy as the real thing, with fake data and none of your production credentials.

## And a test suite that notices

Environments give you somewhere to look. You still need something that looks every time, because agents break things that used to work and don't mention it.

[One study](https://neurips.cc/virtual/2026/171452) from 2026 ran four models on 100 real bug fixes and looked for patches that broke a test that had been passing. Asking one of the models to write and run its own failing test first didn't lower that number. Running a small set of the right tests, ones the agent hadn't written, cut the share of accepted patches with a hidden regression from 18.8% to 4.8%. Those weren't end-to-end tests, but I think the lesson carries over. The check has to come from somewhere other than the agent that wrote the code.

I'd put the effort into end-to-end tests, the kind that open a browser and use the app the way a customer does. Unit tests are still worth having, but an agent can rewrite a function and its unit tests together, and everything passes while checkout is broken. An end-to-end test doesn't care how the code is organized. It only knows that someone should be able to log in and pay. That also means you can let an agent refactor something large, and the tests still mean the same thing afterward.

You don't need to cover everything, and if you try you'll end up with a slow suite that people ignore. Here's what I'd ask your team for:

- Start with what would get someone paged, like signing up, logging in and paying. Ten tests on those are worth more than two hundred on settings pages.
- Run them in both places. The agent runs them locally before it says it's done, and they run again on the preview before anything merges.
- When a regression gets through, add the test that would have caught it, in the same pull request as the fix.
- Fix flaky tests the day they show up. An agent that sees random failures will either chase a bug that isn't there or learn to rerun until it's green.
- Have a person read any change to these tests. The easiest way to make a failing test pass is to edit it.

Agents can help you write all of this, and they're good at it. Just have someone decide what each test should prove before the agent writes it.

## Tell it what it can't see

Once the agent can check its own work, steering gets easier, because you're no longer trying to get everything right up front. What's left is telling it the things it can't find out by running the app.

The usual advice is to write it all down in a big instructions file. [A study of those files](https://arxiv.org/abs/2602.11988) found they generally didn't help agents finish more tasks, and made them over 20% more expensive to run. But agents did follow the instructions they were given. So leave out the tour of the repo and write down the rules that aren't obvious. When I [tested data agents](/posts/semantic-layer/), they were fine at SQL. What they got wrong was a rule that staff accounts don't count, because it was on a page they had no reason to open.

The other habit to encourage is asking for a plan before any code, and arguing with the plan. I spend more time [doing that](/posts/context-engineering/) than writing code. From the outside it can look like nothing is happening, so make sure your engineers know it counts as work. And when someone has corrected an agent twice on the same mistake, they're better off starting a new session with what they learned than trying a third time.

## What you can do once that works

A lot of what people call advanced is just easier once the agent can run and test the app.

Review is the first thing that changes. When I was running five or ten sessions at once, every one of them was waiting on me. If the tests already cover whether login still works, a reviewer can spend the time on whether the change is a good idea. And some changes barely need one. On Django, about 3.9% of commits needed a confirmed regression fix within a year. I built [re](/posts/re/) to see whether you can tell which ones ahead of time, and in testing it could mark about half the changes as safe for a light review, with 5% of the risky ones slipping into that half. I don't know if that holds on your repo. What I do know is that I'd want a good test suite behind me before I let anything through on a light review.

After that come agents that start without you, when a bug is filed or a build breaks. It's easy to read about those and feel behind. But in LinearB's data, even in the top 10% of organizations only 4.7% of pull requests came from autonomous agents. In that top group, 79% of pull requests opened by agents got merged within 30 days, and further down the rankings it was 37%. The data doesn't say why the gap is so big. My guess is that it has less to do with which model they picked, and more to do with whether the agent could tell that its change worked before it opened the pull request.

The tools on top of this will keep changing. I built an orchestrator last year, with manager agents handing out work, and then [took most of it out](/posts/spwn/). The environments are still there.

## Where to start

Sit down with one of your engineers for an hour and pick one app. Have an agent start it from a clean checkout, log in, and tell you what's on the first page. Wherever it gets stuck is your first piece of work. While you're there, ask a few questions:

- If an agent broke login this afternoon, what would catch it, and when?
- Can I open a running copy of a change before it merges?
- How much of last week went to checking code that an agent wrote?
- Which tests do people rerun until they pass?

Then give the work an owner and real time on the roadmap. This is the part only you can do. It's scripts, seed data and CI, it won't feel like an AI project, and if you leave it to spare time it'll lose to features again. Start with one command to run the app and one end-to-end test for the thing you'd least like to break, on every pull request. Add previews after that, and then the next few tests.

Expect it to get a little slower before it gets faster. [Google's DORA group](https://infoq.com/news/2026/05/dora-roi-ai-assisted-dev-report) says most organizations see a dip first, and warns that leaders who read it as failure may pull the funding too early. So tell your boss about the dip before it happens, and agree on what you'll measure. I wouldn't use how many people have the tools, or how much code they write with them. I'd track how long a change takes from idea to production, and how often you have to go back and fix it. If the first number drops and the second one doesn't climb, it's working.

A new model will come out while you're doing all this, and somebody will ask why you aren't just switching to it. Switch if you like. It'll have the same problem the old one had if it can't run your app.

If you already have all of this and your team still isn't any faster, I'd like to hear about it.
