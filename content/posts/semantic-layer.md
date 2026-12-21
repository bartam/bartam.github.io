+++
author = "Mark Barta"
title = "Do Agents Still Need a Semantic Layer?"
date = "2026-12-21"
description = "2,190 runs, $4.95, and one rule about staff accounts."
tags = [
    "AI Engineering",
    "Data",
    "Semantic Layer",
]
categories = []
draft = false
+++

We expected the semantic layer to be an improvement over raw SQL, and it was. But so was pasting the same definitions into the prompt as plain text, and that agent could answer more questions. It took a messier test to see what the layer is actually good for: catching the things an agent doesn't know to look for.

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

The outdated pages barely mattered. What got them was staff accounts. The rule to leave them out was on its own page, and the pages for MRR, refunds and support didn't mention it. So an agent would look up MRR, find the right page, do exactly what it said, and come back with $36,493 for June. That's about $1,000 too high, which is close enough that nobody would question it. The same missing rule was behind 16 of the 19 misses. With the layer it didn't come up, because the filter is already in the metric.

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

It saw `mrr_by_month`, figured somebody had already done the work, and reported June's MRR as $104,612. It did that on every pass, even with the correct definition of MRR right there in its prompt. The setups with a layer didn't have that problem, because the metric already knows which table to use.

## Round 4: the layer is out of date

In the first three rounds the layer was always right. Real ones fall behind, so for the last round Claude changed three rules in the wiki and left the layer alone. Gross revenue no longer takes discounts off, the Office plan isn't part of MRR anymore, and an order that got cancelled doesn't count as a conversion. Each wiki page said what had changed, on what date, and that it applied to every period. Nothing told the agent that the layer hadn't caught up.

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

Rounds 2 to 4 only used the two cheaper models, and only one of them got worse with more tables or trusted the old layer. In round 2 the layer's lead was 6 or 7 points, which for Luna could just be noise. The wiki and SQL got added to the layer together, so I can't tell you which one helped more. And I only added tables, not rows, so this says nothing about slow or expensive queries. Round 4 is the smallest one, at 15 questions, and all of them were picked because the rule had changed, so don't compare those scores with the other tables.

## What this means for semantic layers

I think agents still need one, but not to explain what the metrics mean. A page of definitions did that just as well, as long as the page was perfect and the warehouse was small.

Where the docs fell short was anything the agent didn't think to look for. It didn't go looking for a rule about staff accounts, and it didn't check whether `mrr_by_month` followed the right rules. Nobody reading $36,493 would catch it either. In the layer, somebody already made both of those decisions. So that's what I'd put in it: the main metrics, and the rules and tables behind them that are easy to get wrong without noticing.

I wouldn't try to model every question someone might ask. Tie the layer into your knowledge base instead. The agent uses the governed metric when there is one, and otherwise it reads the wiki, writes SQL, and tells you that's what it did. [dbt Labs](https://docs.getdbt.com/blog/semantic-layer-vs-text-to-sql-2026) and [Fivetran](https://www.fivetran.com/blog/what-a-dbt-project-is-worth-to-an-agent) both end up recommending something close to that. They both sell tools for this, though, and they only tested the pieces separately. When I put them together, it beat SQL and the wiki as long as the layer was up to date.

The catch is that an agent will trust the layer because you told it to, so an old definition in there can be worse than not having one. With Luna, the wiki alone got 89% and adding the old layer dropped it to 33%. So I'd tell the agent what to do when the layer and the docs disagree, but mostly I'd try to keep them from disagreeing.

The best answer I've seen to that is [how Anthropic does it](https://claude.com/blog/how-anthropic-enables-self-service-data-analytics-with-claude). Their agent has to try the semantic layer first, and it falls back to SQL and a set of reference docs when the layer doesn't cover the question. The docs are just markdown, but they aren't in a wiki. They're in the same repo as the data models and the semantic layer, and if you change a reporting model without touching the docs, a code review hook flags it. They say accuracy had slid from about 95% to 65% in a month before they started working that way.

I think that's the real argument for putting this stuff in code. A wiki page can say the right thing, but nothing happens when it stops being right. If the metric and the docs are in the repo, the person changing the rule can change both in the same pull request, and a check can catch it when they forget one. My Round 4 is what it looks like when that doesn't happen.

I'd also log every question the layer can't answer. The agent was specific about what was missing, like a median or a landing page dimension, so you end up with a decent list of what to add next.

## Other ideas I'd like to try

A semantic layer isn't the only way to fix this, and I haven't tested any of these yet.

The cheapest one is a data dictionary: a line or two on every table and column saying what it is, whether it's still used, and what to watch out for. I think that would have helped Luna, since a note on `mrr_by_month` saying "old rules, don't use" would be right there when it went to query the table. I'm less sure it helps with staff accounts. That rule isn't about one column, it's about every number, so you'd have to repeat it on a lot of tables. [Atlan](https://atlan.com/frontier/essays/a-context-bench-for-analytics-agents.md) tried something similar on their own data, and adding descriptions and usage notes only took accuracy from 32% to 44%.

The one I'm most curious about is a wiki just for analytics, with more structure to it. My fake wiki was messy on purpose, and the agent failed because the MRR page didn't mention a rule that lived somewhere else. So give every metric one page with the same fields: the definition, the table to use, what to leave out, an example query, who owns it, and when somebody last checked it. The rules that apply everywhere get listed on every page instead of living on their own. That might get you most of what the layer does without building one. The catch is that the agent still has to read it and write the SQL correctly, and somebody has to keep it up to date. At some point you've written a semantic layer in markdown.

You could also give the agent queries people already trust. In that same Atlan test, showing it similar past queries got to 70%, a lot more than the descriptions did. That makes sense to me, because a working query already has the right table and filters in it. [Anthropic](https://claude.com/blog/how-anthropic-enables-self-service-data-analytics-with-claude) didn't see that when they let their agent search all of their old SQL, and accuracy moved by less than a point. So it probably matters whether you hand over the right query or make the agent go find it. Atlan sells in this space too, so I'd want to see it on my own data.

And some of this is just cleanup. If the agent can't see the backups, the sandboxes and the old analytics tables, it can't pick the wrong one. I'd probably do that first, whatever else I built.

All four rounds here were 2,190 runs and cost about $4.95. If you have a wiki and a list of questions people actually ask, it's worth trying on your own data. I'd be curious what your version of the staff accounts rule is.
