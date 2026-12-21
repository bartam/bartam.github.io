+++
author = "Mark Barta"
title = "Do Agents Still Need a Semantic Layer?"
date = "2026-12-21"
description = "1,980 runs, $4.70, and one rule about staff accounts."
tags = [
    "AI Engineering",
    "Data",
    "Semantic Layer",
]
categories = []
draft = false
+++

We expected the semantic layer to be an improvement over raw SQL, and it was. Then a page of plain text beat it. Then we made the docs as messy as real ones, and the layer started to look useful again, for a different reason.

Quick background if you haven't used one. With a semantic layer, somebody defines "net revenue" once, and after that everyone queries the metric instead of writing their own SQL for it. I wanted to see how much that helps when an agent is the one asking the questions, and what's left for the layer to do if the agent can just read the docs.

## Round 1: a perfect page of definitions

I had Claude make up a coffee retailer with 11 tables: orders, refunds, subscriptions, support tickets, web sessions. It has the kind of rules every company has. Test orders don't count, staff accounts don't count, and an annual plan counts as a twelfth of its price each month. Then an agent got 36 business questions, like net revenue by month for Q2, and a script checked the answers.

I tried it three ways. One agent wrote raw SQL. One could only query a semantic layer, built with MetricFlow. The third wrote raw SQL too, but with the layer's definitions pasted into its prompt, about a page of text. That one's there because a layer does two things: it tells the agent what net revenue means, and then it does the math. I wanted to know which one was helping.

| Correct (wrong) | Haiku 5.5 | GPT-6 Luna | Sonnet 5.6 |
|---|---|---|---|
| Raw SQL | 41% (59%) | 33% (67%) | 47% (53%) |
| Semantic layer | 85% (0%) | 82% (1%) | 89% (0%) |
| Raw SQL + definitions | 99% (1%) | 100% (0%) | 100% (0%) |

(Anything left over is a question it declined to answer.)

The models were fine at SQL the whole time. If the question spelled out the rule, raw SQL got 41 out of 42. If it didn't, the agent picked one that sounded reasonable and answered anyway, usually with a note about what it had assumed. Give it the definitions and the problem mostly goes away.

The layer was almost never wrong, but it refused a lot. Six of my questions weren't directly covered by its metrics, and it turned down 38 of those 42 runs. Some of that is fair, like when I asked for a median and it only had an average. But it usually gave up without running a single query, and 17 of the 38 were answerable.

So at this point it looked like you could skip the layer and write a good doc.

## Round 2: a real company's wiki

Except nobody has that doc. Mine was one page, it was complete, and everything in it was correct. Your definitions are probably in a wiki, where finance and marketing each have their own version and some of it is two years old. So the better question is whether you can point an agent at the knowledge base and skip defining metrics.

Claude spread the same definitions across a 25-page wiki, along with some outdated pages and some that had nothing to do with data, like the holiday calendar. The agent had to search for what it needed.

| Correct (wrong) | Haiku 5.5 | GPT-6 Luna |
|---|---|---|
| Raw SQL + definitions (round 1) | 99% (1%) | 100% (0%) |
| Raw SQL + wiki | 93% (7%) | 90% (10%) |
| Raw SQL + wiki + semantic layer | 100% (0%) | 96% (4%) |

(Luna's 4% wrong had the right numbers, but it added a header row and my script rejected it.)

The outdated pages barely mattered. What got them was staff accounts. The rule to leave them out was on its own page, and the pages for MRR, refunds and support didn't mention it. So the agent would look up MRR, find the right page, do exactly what it said, and still get the wrong number. That was 16 of the 19 misses. With the layer it didn't come up, because the filter is already in the metric.

It worked the other way around too. On the six questions the layer kept refusing, having the wiki and SQL took it from 4 out of 42 to 35 out of 36.

## Round 3: 320 tables

All 11 tables fit in the prompt, and nobody's warehouse looks like that either. So the last round had 320. The original 11 were still in there, along with old backups, half-finished migrations, people's sandboxes, and some prebuilt analytics tables with names like `mrr_by_month` that used the wrong rules. The layer grew too, from 17 metrics to 150.

Haiku didn't care. Its scores came out the same as before. Luna is the interesting one:

| Correct (wrong), GPT-6 Luna | 11 tables | 320 tables |
|---|---|---|
| Raw SQL + definitions | 100% (0%) | 90% (10%) |
| Raw SQL + wiki | 90% (10%) | 81% (19%) |
| Semantic layer | 82% (1%) | 81% (2%) |
| Raw SQL + wiki + semantic layer | 96% (4%) | 98% (2%) |

It saw `mrr_by_month`, figured somebody had already done the work, and reported an MRR about three times too high. It did that on every pass, even with the correct definition of MRR right there in its prompt. The setups with a layer didn't have that problem, because the metric already knows which table to use.

## How much should you trust this?

The experiment was mine and Claude did the building. I picked the question and set the budget. When the layer started refusing things I wanted to know why, and that's what led to trying it with a knowledge base, and then to asking what happens at scale. Claude wrote the code, the fake company, the wiki and the 36 questions, and ran it all.

That last part matters, because a made-up company only has the problems somebody thought to put in it. If the staff accounts rule had been on every page, the wiki would have scored better, and a tidier warehouse would trip Luna up less. Rounds 2 and 3 only used the two cheaper models. In round 2 the layer's lead was 6 or 7 points, which for Luna could just be noise. The wiki and SQL got added to the layer together, so I can't tell you which one helped more. And I only added tables, not rows, so this says nothing about slow or expensive queries.

## What this means for semantic layers

I think agents still need one, but for a smaller job than I'd have given it before.

If you're building a layer mainly so the agent knows what your metrics mean, you may not need it. A page of definitions did that just as well, and it's a lot less work to write. The layer helped with the things the agent didn't know to look for, like the staff accounts rule, or which MRR table is the real one. So that's what I'd put in it: the main metrics, and the rules that apply to all of them.

I wouldn't try to model every question someone might ask. Tie the layer into your knowledge base instead. The agent uses the governed metric when there is one, and otherwise it reads the wiki, writes SQL, and tells you that's what it did. [dbt Labs](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026) and [Fivetran](https://www.fivetran.com/blog/what-a-dbt-project-is-worth-to-an-agent) both end up recommending something close to that. They both sell tools for this, though, and they only tested the pieces separately. When I put them together, it beat SQL and the wiki in both rounds.

I'd also log every question the layer can't answer. The agent was specific about what was missing, like a median or a landing page dimension, so you end up with a decent list of what to add next.

All three rounds were 1,980 runs and cost about $4.70. If you have a wiki and a list of questions people actually ask, it's worth trying on your own data. I'd be curious what your version of the staff accounts rule is.
