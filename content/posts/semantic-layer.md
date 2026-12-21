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

We expected the semantic layer to be an improvement over raw SQL. It was, but that turned out to be the less interesting part.

Quick background if you haven't used one. With a semantic layer, somebody defines "net revenue" once, and after that everyone queries the metric instead of writing their own SQL for it. I wanted to see how much that helps when an agent is the one asking the questions.

So I had Claude make up a coffee retailer with 11 tables: orders, refunds, subscriptions, support tickets, web sessions. It has the kind of rules every company has. Test orders don't count, staff accounts don't count, and an annual plan counts as a twelfth of its price each month. Then I gave an agent 36 business questions, like net revenue by month for Q2. In one setup it wrote raw SQL. In the other it could only query a semantic layer, built with MetricFlow. A script checked the answers.

I also ran a third setup, because the layer is really doing two things. It tells the agent what net revenue means, and then it does the math. If it won, I wouldn't know which one helped. So the third agent wrote raw SQL too, but with the layer's definitions pasted into its prompt. It's about a page of text.

Here's how each one did. Anything left over is a question it declined to answer.

| Correct (wrong) | Haiku 5.5 | GPT-6 Luna | Sonnet 5.6 |
|---|---|---|---|
| Raw SQL | 41% (59%) | 33% (67%) | 47% (53%) |
| Semantic layer | 85% (0%) | 82% (1%) | 89% (0%) |
| Raw SQL + definitions | 99% (1%) | 100% (0%) | 100% (0%) |

So we were right about raw SQL. The layer got about twice as many questions right. But look at the last row: pasting in a page of text did even better.

It turns out the models were fine at SQL the whole time. If the question spelled out the rule, raw SQL got 41 out of 42. If it didn't, the agent picked a definition that sounded reasonable and answered with that. It never stopped to say it wasn't sure what we meant by MRR.

The layer had the opposite problem. It was almost never wrong, but it refused a lot. Six of my questions weren't directly covered by its metrics, and it turned down 38 of those 42 runs. Some of that is fair. I asked for a median and the layer only had an average. But most of the time it read the list of metrics and gave up without running a single query, and 17 of the 38 were answerable. I asked how many orders had both a grinder and whole bean coffee, and five runs told me it wasn't possible. Two others added up the orders for each, subtracted the orders with either one, and got it right.

At this point it looked like you could skip the layer and write a good doc.

How does this compare to what's already out there? [dbt Labs](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026) and [Fivetran](https://www.fivetran.com/blog/what-a-dbt-project-is-worth-to-an-agent) have both run versions of this first experiment, and Fivetran's covers more models and a lot more runs than mine. They both end up in a similar place too: use the layer when it covers the question, and fall back to SQL or docs when it doesn't. But neither of them tested that combination. They tested each piece on its own, and as far as I can tell the docs were in good shape. They also both sell tools for this, and I don't.

But I'd made it too easy. My doc was one page, it was complete, and everything in it was correct. Your company's definitions probably aren't like that. They're in a wiki, finance and marketing each have their own version, and some of it is two years old. If I wanted to know where semantic layers are going, that was the thing to test: can you just point an agent at the knowledge base and skip defining metrics?

So I ran it again. Claude spread the same definitions across a 25-page wiki, along with some outdated pages and some that had nothing to do with data, like the holiday calendar. The agent had to search for what it needed. One setup had SQL and the wiki, and the other had SQL, the wiki and the semantic layer.

| Correct (wrong) | Haiku 5.5 | GPT-6 Luna |
|---|---|---|
| SQL + wiki | 93% (7%) | 90% (10%) |
| SQL + wiki + semantic layer | 100% (0%) | 96% (4%) |

(Luna's 4% wrong had the right numbers, but it added a header row and my script rejected it.)

The wiki did pretty well. The outdated pages barely mattered, since the agents almost always ended up using the newer ones.

What got them was staff accounts. The rule to leave them out was on its own page, and the pages for MRR, refunds and support didn't mention it. So the agent would look up MRR, find the right page, do exactly what it said, and still get the wrong number. That was 16 of the 19 misses. With the layer it didn't come up, because the filter is already in the metric.

The wiki and SQL helped the layer too. On the six questions it kept refusing, the agent went from 4 out of 42 to 35 out of 36. It used the layer when there was a metric for the question and wrote its own SQL when there wasn't.

The other thing that bothered me was size. All 11 tables fit in the prompt, and nobody's warehouse looks like that. So I ran it once more with 320 tables. The original 11 were still in there, along with old backups, half-finished migrations, people's sandboxes, and some prebuilt analytics tables with names like `mrr_by_month` that used the wrong rules. I grew the layer too, from 17 metrics to 150, including some that sounded a lot like the right ones.

| Correct (wrong) | Haiku 5.5, 11 tables | Haiku 5.5, 320 tables | GPT-6 Luna, 11 tables | GPT-6 Luna, 320 tables |
|---|---|---|---|---|
| Raw SQL + definitions | 99% (1%) | 99% (1%) | 100% (0%) | 90% (10%) |
| SQL + wiki | 93% (7%) | 93% (7%) | 90% (10%) | 81% (19%) |
| Semantic layer | 85% (0%) | 85% (0%) | 82% (1%) | 81% (2%) |
| SQL + wiki + semantic layer | 100% (0%) | 100% (0%) | 96% (4%) | 98% (2%) |

Haiku didn't care. It poked around in the wrong tables a fair amount, but it nearly always came back to the right ones. Luna saw `mrr_by_month`, figured somebody had already done the work, and reported an MRR about three times too high. It did that on every pass, even with the correct definition of MRR right there in its prompt. The setups with a layer didn't have that problem, because the metric already knows which table to use. The only answers they got marked wrong for had that same header row.

## What this means for semantic layers

I think agents still need one, but for a smaller job than I'd have given it before.

If you're building a layer mainly so the agent knows what your metrics mean, you may not need it. A page of definitions did that just as well, and it's a lot less work to write. Where the layer earned its keep was the staff accounts rule. The agent didn't have to know about it, or find the page, or remember to add the filter. So that's what I'd put in the layer: the main metrics, plus the rules that apply to all of them, like staff accounts, test orders and how refunds get dated. It also settles which table is the real one, which matters more as the warehouse grows.

I wouldn't try to model every question someone might ask. The layer on its own was stuck whenever a question fell outside its metrics, and there will always be more of those. A layer that's tied into your knowledge base handles them better. The agent uses the governed metric when there is one, and otherwise it reads the wiki and writes SQL. It should tell you which one it did, because I'd trust the first kind of answer more.

I'd also log every question the layer can't answer. The agent was specific about what was missing, like a median or a landing page dimension, so you end up with a decent list of what to add next.

## How much should you trust this?

The experiment was mine and Claude did the building. I picked the question and set the budget. When the layer started refusing things I wanted to know why, and that's what led to trying it with a knowledge base, and then to asking what happens at scale. Claude wrote the code, the fake company, the wiki and the 36 questions, and ran it all.

That last part matters, because a made-up company only has the problems somebody thought to put in it. If the staff accounts rule had been on every page, the wiki would have scored better. The wiki and the 320-table rounds only used the two cheaper models. With 11 tables, the gap between the wiki and the layer was 6 or 7 points, which for Luna could just be noise. The lookalike tables are made up too, so a tidier warehouse would trip Luna up less. And I only added tables, not rows. The biggest one has about 210,000, so this says nothing about slow or expensive queries. I also added the wiki and SQL to the layer at the same time, so I can't tell you which one helped more.

The whole thing was 1,980 runs and cost about $4.70. If you have a wiki and a list of questions people actually ask, it's worth trying on your own data. I'd be curious what your version of the staff accounts rule is.
