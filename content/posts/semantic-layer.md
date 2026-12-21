+++
author = "Mark Barta"
title = "What Is the Semantic Layer For Now?"
date = "2026-12-21"
description = "I tested whether a semantic layer makes a data agent better. The first answer was awkward for the layer, so I ran a second experiment."
tags = [
    "AI Engineering",
    "Data",
    "Semantic Layer",
]
categories = []
draft = true
+++

**[PLACEHOLDER, Mark: what did you expect going in, and why? Two or three sentences. For example: "I thought the semantic layer would win easily, because..."]**

If you haven't met one, a semantic layer sits between your data and whoever is asking about it. Someone defines "net revenue" once, and everyone queries that metric instead of writing their own SQL for it. That was a good idea when the people asking were analysts with dashboards. I wanted to know if it still is when the one asking is an agent that writes SQL in seconds.

So I tested it.

## The first experiment

I had Claude build a made-up coffee retailer: 11 tables of orders, refunds, subscriptions, support tickets and web sessions. It has the usual house rules. Test orders don't count. Staff accounts don't count. An annual plan is worth a twelfth of its price each month.

Then an agent got 36 business questions, like "What was net revenue for each month of Q2?" One version wrote raw SQL. The other could only query a semantic layer, built with MetricFlow. Code graded every answer against a reference, so no model marked its own homework.

There was a catch. A semantic layer does two jobs at once: it tells the agent what "net revenue" means, and it does the calculation. If the layer won, I wouldn't know which job mattered. So a third version wrote raw SQL but also got the layer's definitions, pasted into the prompt as one page of text.

| Correct (wrong) | Haiku 5.5 | GPT-6 Luna | Sonnet 5.6 |
|---|---|---|---|
| Raw SQL | 41% (59%) | 33% (67%) | 47% (53%) |
| Semantic layer | 85% (0%) | 82% (1%) | 89% (0%) |
| Raw SQL + one page of definitions | **99%** (1%) | **100%** (0%) | **100%** (0%) |

The first two rows are the pitch for a semantic layer. The third row is the problem with it. A page of text did better than the layer.

The models could write the SQL all along. When a question spelled out the rule, raw SQL got 41 of 42 right. When it didn't, the agent made up a reasonable definition and answered anyway. It never once said "I don't know what you mean by MRR". Ask three times and you'd often get different numbers.

## Why the layer lost

The layer was almost never wrong. It lost because it declined.

Six of my questions weren't directly covered by its metrics, and the agent turned down 38 of those 42 runs. The reasons were specific. There was no median, only an average. There was no landing page dimension. There was no way to see which customers came back.

That's the honest failure, and I'd take it over a confident wrong number. But the agent also gave up early. In 29 of the 38 it read the list of metrics and quit without running a query, and 17 could have been answered. One question asked how many orders had both a grinder and whole bean coffee. Five runs said it couldn't be done. Two others added the orders for each category, subtracted the orders with either, and got it right.

So the score for the layer looked like this: great at what someone had modeled, stuck on everything else. And a text file had matched it on the first part.

## But nobody has one page of definitions

That text file was a fantasy, though. It was complete, correct and one page long. Real definitions are spread over a wiki. Finance has a page, marketing has a different one, and somebody's launch notes from 2024 still come up first in search.

That pointed at what I think is the real question about the future of the layer. If agents can read, do you still need to define metrics in a layer, or can you point the agent at your knowledge base?

## The second experiment

This time the definitions went into a 25-page wiki. The rules were scattered across pages, some pages were out of date, and a few were about holidays and brand voice. The agent had to search it.

One version got SQL and the wiki. The other got the semantic layer, SQL and the wiki together.

| Correct (wrong) | Haiku 5.5 | GPT-6 Luna |
|---|---|---|
| Raw SQL + wiki | 93% (7%) | 90% (10%) |
| Semantic layer + SQL + wiki | **100%** (0%) | **96%** (4%) |

Luna's last 4% had the right numbers with a header row stuck on top, which the grader doesn't accept.

The wiki alone did well. 90% sounds fine, until you see which 10% it missed.

It wasn't the outdated pages. The agents opened the old revenue page 46 times and still got 43 of those right. It was one rule: leave out staff accounts. That rule had its own page, and the pages about MRR, refunds and support tickets didn't mention it. **16 of the 19 wrong answers** missed it. Usually the agent had read the right page about MRR, followed it carefully, and never learned there was another page it needed.

You can't search for a rule you don't know exists. The layer never missed it, because the filter was built into the metric.

And with SQL and the wiki next to it, the layer's own weakness went away. On the six questions it had been declining, the agent went from 4 right out of 42 to 35 out of 36. When the layer covered a question, the agent used it every time.

## So what is the layer for?

I came out of this thinking the semantic layer gets smaller and more important.

**It isn't how the agent learns what things mean.** Text does that fine. If your layer is mostly a dictionary, a well-kept page will do the same job.

**It's where you put the rules nobody should be able to forget.** Staff accounts, test orders, how refunds are dated. Those rules touch every number, and they're the ones no single page reminds you about.

**The knowledge base covers everything else.** You'll never model every question. The wiki and SQL handle the ones nobody saw coming, as long as the answer says that's where it came from. A governed metric and a query improvised from a wiki page don't deserve the same trust.

**Refusals are a to-do list.** Every time the layer-only agent declined, it named what was missing. That's a backlog for your data team, and it writes itself.

## What I wouldn't claim

This is a small test on fake data. Claude wrote the data, the rules, the wiki and the questions, and how many rules hide on their own page was a choice. The second experiment ran on the two cheaper models only. The layer's lead over the wiki was 6 to 7 points, and for Luna that could be chance. The combined version also got SQL along with the wiki, so I can't say how much each one helped. And my layer had no mistakes in it. A wrong metric in a real one gets repeated in every answer.

I'm also not the first to look at this. [Fivetran](https://www.fivetran.com/blog/what-a-dbt-project-is-worth-to-an-agent) and [dbt Labs](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026) have both run their own versions of the first experiment, and both sell tools in this space.

All 1,188 runs cost about $3.50, so this is cheap to try on your own data. Take twenty questions your team actually gets asked, give one agent your wiki and another your metrics, and see which rule goes missing. I'd like to know what yours is.
