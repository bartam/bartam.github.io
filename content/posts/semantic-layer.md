+++
author = "Mark Barta"
title = "Do Agents Still Need a Semantic Layer?"
date = "2026-12-21"
description = "I tested it 2,190 times. Here's where data teams should put their effort."
tags = [
    "AI Engineering",
    "Data",
    "Semantic Layer",
]
categories = []
draft = false
+++

We expected the semantic layer to be an improvement over raw SQL, and it was. But so was pasting the same definitions into the prompt as plain text, and that agent could answer more questions. So I kept making the test messier, to find out what the layer is actually for.

What I ended up with is that agents don't need a semantic layer to explain your metrics to them. They need it for the rules they don't know to look for. And they'll trust whatever is in there, so it only helps as long as somebody keeps it current. If you're deciding what to build before you point agents at your warehouse, that changes where the effort should go. The results come first, and my advice is at the end.

Quick background if you haven't used one. With a semantic layer, somebody defines "net revenue" once, and after that everyone queries the metric instead of writing their own SQL for it. I wanted to see how much that helps when an agent is the one asking the questions, since an agent can also just read the docs.

## Round 1: a perfect page of definitions

I had Claude make up a coffee retailer with 11 tables: orders, refunds, subscriptions, support tickets, web sessions. It has the kind of rules every company has. Test orders don't count, staff accounts don't count, and an annual plan counts as a twelfth of its price each month. Then an agent got 36 business questions, like "What was MRR at the end of June 2026?", and a script checked the answers. (It was $35,468. Hold on to that one.)

I tried it three ways. One agent wrote raw SQL. One could only query a semantic layer, built with MetricFlow. The third wrote raw SQL too, but with the layer's definitions pasted into its prompt, about a page of text. That one's there because a layer does two things: it tells the agent what MRR means, and then it does the math. I wanted to know which one was helping.

| Correct (wrong) | Haiku 5.5 | GPT-6 Luna | Sonnet 5.6 |
|---|---|---|---|
| Raw SQL | 41% (59%) | 33% (67%) | 47% (53%) |
| Semantic layer | 85% (0%) | 82% (1%) | 89% (0%) |
| Raw SQL + definitions | 99% (1%) | 100% (0%) | 100% (0%) |

(Anything left over is a question it declined to answer.)

The models were fine at SQL the whole time. If the question spelled out the rule, raw SQL got 41 out of 42. If it didn't, the agent picked one that sounded reasonable and answered anyway, usually with a note about what it had assumed. Give it the definitions and the problem mostly goes away.

On questions the layer had a metric for, it tied with the page of text. They each got 181 out of 182. The whole gap in that table comes from six questions I'd asked that its metrics didn't directly cover. It turned down 38 of those 42 runs. Some of that is fair, like when I asked for a median and it only had an average. But it usually gave up without running a single query, and 17 of the 38 were answerable.

So after one round, it looked like you could skip the layer and write a good doc.

## Round 2: a real company's wiki

Except nobody has that doc. Mine was one page, it was complete, and everything in it was correct. Your definitions are probably in a wiki, where finance and marketing each have their own version and some of it is two years old. So the better question is whether you can point an agent at the knowledge base and skip defining metrics.

Claude spread the same definitions across a 25-page wiki, along with some outdated pages and some that had nothing to do with data, like the holiday calendar. The agent had to search for what it needed.

| Correct (wrong) | Haiku 5.5 | GPT-6 Luna |
|---|---|---|
| Raw SQL + definitions (round 1) | 99% (1%) | 100% (0%) |
| Raw SQL + wiki | 93% (7%) | 90% (10%) |
| Raw SQL + wiki + semantic layer | 100% (0%) | 96% (4%) |

(Luna's 4% wrong had the right numbers, but it added a header row and my script rejected it.)

The outdated pages barely mattered. What got them was staff accounts. The rule to leave them out was on its own page, and the pages for MRR, refunds and support didn't mention it. So an agent would look up MRR, find the right page, do exactly what it said, and come back with $36,493 for June. That's about $1,000 too high, which is close enough that nobody would question it. The same missing rule was behind 16 of the 19 misses. With the layer it didn't come up, because the filter is already in the metric.

It worked the other way around too. On the six questions the layer kept refusing, having the wiki and SQL took it from 4 out of 42 to 35 out of 36.

## Round 3: 320 tables

All 11 tables fit in the prompt, and nobody's warehouse looks like that either. So the next round had 320. The original 11 were still in there, along with old backups, half-finished migrations, people's sandboxes, and some prebuilt analytics tables with names like `mrr_by_month` that used the wrong rules. The layer grew too, from 17 metrics to 150.

Haiku didn't care. Its scores came out the same as before. Luna is the interesting one:

| Correct (wrong), GPT-6 Luna | 11 tables | 320 tables |
|---|---|---|
| Raw SQL + definitions | 100% (0%) | 90% (10%) |
| Raw SQL + wiki | 90% (10%) | 81% (19%) |
| Semantic layer | 82% (1%) | 81% (2%) |
| Raw SQL + wiki + semantic layer | 96% (4%) | 98% (2%) |

It saw `mrr_by_month`, figured somebody had already done the work, and reported June's MRR as $104,612. It did that on every pass, even with the correct definition of MRR right there in its prompt. The setups with a layer didn't have that problem, because the metric already knows which table to use.

## Round 4: the layer is out of date

By now the layer looked like the safe choice. But in all three rounds it had been correct, and real ones fall behind. So for the last round Claude changed three rules in the wiki and left the layer alone. Gross revenue no longer takes discounts off, the Office plan isn't part of MRR anymore, and an order that got cancelled doesn't count as a conversion. Each wiki page said what had changed, on what date, and that it applied to every period. Nothing told the agent that the layer hadn't caught up.

Then it got the 15 questions where the layer now gives the wrong answer. I also tried it with a few extra lines in the prompt, saying the layer can lag behind the wiki, so read the metric's page first and go with the newer definition.

| Correct (wrong), 15 affected questions | Haiku 5.5 | GPT-6 Luna |
|---|---|---|
| Raw SQL + wiki | 80% (20%) | 89% (11%) |
| Raw SQL + wiki + old layer | 90% (10%) | 33% (67%) |
| Same, but told the layer can be old | 97% (3%) | 76% (24%) |

(Haiku's first row is a single pass, so 15 runs. Three of Luna's wrong answers were the header row thing again.)

Haiku almost always caught it. It read the page, saw that the layer still took discounts off, wrote its own SQL and said so in its answer. Luna read the page too. In 27 of the 29 runs where it gave the old number, the new rule was right there in what it had read. It used the layer anyway, usually called it the "governed" metric, and never told me that the two disagreed. Q1 gross revenue came back as $324,890 when the new rule makes it $336,406.

Nearly all of those were revenue questions. It got every MRR question right, usually by asking the layer for MRR and leaving out the Office plan. So it was fine adjusting the layer's number, but for revenue it would've had to drop the layer and write SQL, and it mostly didn't.

Some of that is on me, because the prompt in rounds 2 through 4 says to use the layer whenever it covers the question, and that's what Luna did. The extra lines got it from 33% to 76%. But even then, a few of its answers described the new rule and gave the old number.

## How much should you trust this?

The experiment was mine and Claude did the building. I picked the question and set the budget. When the layer started refusing things I wanted to know why, and that's what led to trying it with a knowledge base, and then to asking what happens at scale. Claude wrote the code, the fake company, the wiki and the 36 questions, and ran it all.

That last part matters, because a made-up company only has the problems somebody thought to put in it. If the staff accounts rule had been on every page, the wiki would have scored better. If I'd asked more questions the layer didn't cover, the layer would have scored worse.

Rounds 2 to 4 only used the two cheaper models, and only Luna got worse with more tables or trusted the old layer. In round 2 the layer's lead was 6 or 7 points, which for Luna could just be noise. The wiki and SQL got added to the layer together, so I can't tell you which one helped more. I only added tables, not rows, so this says nothing about slow or expensive queries. And round 4 only used questions where the rule had changed, so don't compare those scores with the other tables.

## What this means for semantic layers

I think agents still need one, but not to explain what the metrics mean. A page of definitions did that just as well, as long as the page was perfect and the warehouse was small.

Where the docs fell short was anything the agent didn't think to look for. It didn't go looking for a rule about staff accounts, and it didn't check whether `mrr_by_month` followed the right rules. Nobody reading $36,493 would catch it either. In the layer, somebody already made both of those decisions, so the agent never has to.

That's also what makes an old layer dangerous. The agent trusts it because you told it to. With Luna, the wiki alone got 89%, and adding the outdated layer dropped it to 33%. The number that comes back looks as official as it did when it was right.

So the layer is a small set of decisions you've made for the agent ahead of time, and somebody has to own them.

## What data teams should do about it

Treat business definitions like production code, and put most of the effort into the few that are expensive to get wrong.

Start by cleaning up what the agent can see. If it can't see the backups, the sandboxes and the old analytics tables, it can't pick the wrong one. I didn't test this one directly, but lookalike tables were behind 21 of Luna's wrong answers in round 3, and hiding them is probably the cheapest fix here.

Then build a small layer: the main metrics, plus the rules that apply to every number, like staff accounts. Don't try to model every question someone might ask. For the rest, let the agent read the docs, write SQL, and tell you that's what it did. That's what got the six questions the layer kept refusing from 4 out of 42 to 35 out of 36. [dbt Labs](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026) and [Fivetran](https://www.fivetran.com/blog/what-a-dbt-project-is-worth-to-an-agent) both end up recommending something close to this, though they sell tools for it and only tested the pieces separately.

Keep the layer, the docs and the data models in the same repo. The best example I've seen is [how Anthropic does it](https://claude.com/blog/how-anthropic-enables-self-service-data-analytics-with-claude). Their agent has to try the semantic layer first, and falls back to SQL and a set of reference docs. The docs are just markdown, but they sit next to the data models, and if you change a reporting model without touching the docs, a code review hook flags it. They say accuracy had slid from about 95% to 65% in a month before they started working that way. That's the real argument for putting this stuff in code. A wiki page can say the right thing, but nothing happens when it stops being right. In a repo you can change the metric and the docs in one pull request, and a check can catch it when you forget one.

Before you trust any of it, write down a list of real questions with answers somebody has checked, and rerun it whenever a definition or a model changes. Haiku and Luna got the same prompt, the same wiki and the same outdated layer, and one caught the problem while the other mostly didn't. You only find that out by running it. Keep a list of the questions the agent can't answer too, because it tells you what to add next.

If a semantic layer is more than you can take on right now, there are cheaper places to start, though I haven't tested them. A data dictionary with a line on every table might have kept Luna away from `mrr_by_month`, although [Atlan](https://atlan.com/frontier/essays/a-context-bench-for-analytics-agents.md) only got from 32% to 44% with descriptions and usage notes on their own data. The other option is a wiki just for analytics, with one page per metric, the same fields on every page, and the shared rules repeated on all of them. That might get you most of what a layer does. But somebody still has to keep it up to date, and at some point you've written a semantic layer in markdown.

Whichever way you go, plan for the job to change. If agents are answering the questions, your team spends less time pulling numbers and more time deciding what the numbers mean, writing that down, and noticing when it stops being true. If nobody owns that today, fix that before you buy anything.

All of this was 2,190 runs and cost about $4.95, so it's not expensive to find out where your own setup breaks. Take 20 or 30 questions people actually ask, get the right answers, and see what your agent does with them. I'd be curious what your version of the staff accounts rule is.
