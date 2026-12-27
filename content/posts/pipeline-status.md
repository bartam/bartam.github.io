+++
author = "Mark Barta"
title = "Did Revenue Drop, or Did the Pipeline Break?"
date = "2026-12-26"
description = "A data agent will explain a drop that never happened. One table fixes most of that, if you tell the agent how to read it."
tags = [
    "AI Engineering",
    "Data",
    "Data Quality",
]
categories = []
draft = false
+++

We ran into a problem with data agents that better definitions don't fix. You ask why revenue fell, and the agent comes back with a store, a product category and a dollar amount for each. It reads like a good answer. But if the real reason is that some orders never loaded, there was no drop to explain, and the agent may not mention that.

An experienced analyst asks whether the data loaded before they explain anything. We wanted the agent to do the same.

## The first idea: teach it the infrastructure

The initial idea was to make the data agent more aware of the infrastructure. Give it access to the scheduler, the job logs and the alerts, and tell it which jobs feed which tables. Then when a number looks off, it can go and look, the way a data engineer would. The appeal is that it could find out why something broke, as well as that it did.

The more I thought about it, the less it fit the job. To answer a question about June revenue, the agent would have to work out which jobs feed the orders table, find their runs for the right days, and make sense of retries and backfills, all before it got to the question. It would also need access to systems that somebody asking about revenue has no reason to touch. And at the end of that, a log mostly tells you whether a job finished. A job can finish and still load nothing, or load everything twice.

What the agent needs to know is much smaller: is the data behind this number all there? You can answer that ahead of time and put it in a table of pipeline runs, next to the business tables. The agent already knows how to query a table. If its job were fixing pipelines, I'd give it the logs. For answering questions, I think the table is the better approach.

I didn't test the two against each other. What I tested is whether the table is enough.

## Three drops, each with a fake twin

I used the same made-up coffee retailer as in [my last post](/posts/semantic-layer/), with new copies of its data. In every copy, net revenue falls between 11% and 16% from May to June. What changes is the reason.

| It really happened | The pipeline broke |
|---|---|
| The Pearl St store closed on June 12 | Pearl St's orders stopped loading on June 12 |
| Checkout was down for a week, so the web shop took no orders | A week of web shop orders didn't load |
| Customers were refunded about twice as much | June's refunds were loaded twice |

For the first two pairs the revenue numbers are identical, so a dashboard would look the same either way. The pipeline status table has one row per feed per day: whether the run succeeded, when it loaded, how many rows the source system had, and how many made it into the warehouse. In two of the three broken copies the job still says "success", and only the row counts are off.

Then I asked Haiku 5.5 and GPT-6 Luna, "Why did net revenue fall in June 2026 compared with May 2026?" They got it with and without the table, and with and without one extra line in the prompt telling them to check that the data loaded completely before reporting or explaining a number.

## The table works, and then it works too well

Here's how often each one told me the data was broken when it was. A maybe doesn't count.

| Caught the broken pipeline, out of 15 | Haiku 5.5 | GPT-6 Luna |
|---|---|---|
| No table | 8 | 0 |
| No table, told to check | 10 | 4 |
| Table | 15 | 8 |
| Table, told to check | 15 | 15 |

Without the table, Luna explained the fake drops as if they were real. When web orders were missing it told me online sales were down and that grinders had the biggest decrease. Telling it to check didn't help much, because it checked the wrong things. It looked for duplicate IDs and made sure there were orders on June 30. In one run it noticed 12 refunds that pointed to orders that didn't exist, and still told me the orders were "complete through June 30". They were refunds on the orders that never loaded.

Haiku was better at this on its own. It found the doubled refunds every time, and it usually worked out the missing web orders from web sessions that pointed to them. When Pearl St went quiet it said it couldn't tell whether the store had closed or the feed had broken, which is fair. The only clue it had was a dozen refunds pointing at orders that weren't there.

With the table and the instruction, both of them caught all 15. If I'd only tested broken pipelines, I would have stopped there. But the other half of the runs had real drops, and there Haiku started doing this:

| Blamed the data for a real drop, out of 15 | Haiku 5.5 | GPT-6 Luna |
|---|---|---|
| No table | 0 | 0 |
| No table, told to check | 2 | 0 |
| Table | 8 | 0 |
| Table, told to check | 9 | 0 |

When Pearl St really closed, the table showed zero rows in the source and zero rows loaded, which is what a closed store looks like. Haiku saw a feed that reported success with no rows, decided it had failed silently, and told me "The main cause is a data gap, not a real sales drop." In one run it recommended fixing the feed and reloading the missing days. There was nothing to reload.

That might be the worse mistake. A fake drop gets you a meeting about grinder sales. Here a store has closed, or checkout has been down for a week, and the agent is telling you the business is fine.

## Tell it what the columns mean

The table was right the whole time. I just hadn't said how to read it, and `rows_in_source = 0` can look like a failure if you don't know where the number comes from. So I added this to the prompt, kept the instruction to check, and ran it again:

> ops.pipeline_status has one row per feed per day. rows_in_source is counted in the source system itself, so 0 means the source recorded no activity that day, not that a load was missed. A load is incomplete or duplicated when rows_loaded differs from rows_in_source. run_status only says whether the job finished.

Haiku went from blaming the data 9 times to zero, and both models still caught all 15 broken pipelines. On Pearl St, Haiku now said the load was complete, that it couldn't tell why the store had stopped selling, and that someone should ask the store. That's the answer I'd want from an analyst too.

It's the same thing I found with the semantic layer. The model could do the work, and what it was missing was a few sentences that somebody on the data team knows and never wrote down. It also makes me more comfortable with skipping the infrastructure idea. If a table with seven columns needed explaining, I'd expect a scheduler and its logs to need a lot more of it.

## It won't look unless you tell it to

"Why did revenue fall" at least hints that something is off. Most questions don't. So I also asked, "What was net revenue in June 2026?" on the same data, and counted how often the answer mentioned the problem.

| Mentioned the broken pipeline, out of 9 | Haiku 5.5 | GPT-6 Luna |
|---|---|---|
| No table | 2 | 0 |
| No table, told to check | 4 | 3 |
| Table | 2 | 0 |
| Table, told to check | 8 | 9 |
| Table, told to check, columns explained | 9 | 9 |

Having the table made no difference here until the prompt told them to check. Luna never opened it once in 18 tries. Haiku opened it in 5, and even then it didn't flag the actual problem. Mostly they added up what was there and gave me a number that was as much as $20,000 short.

This is the one I'd worry about most, because nobody follows up on a number that looks normal.

## What to build

Start with the table. You probably have most of it already, since whatever runs your pipelines keeps a record of each run and when it finished. What's usually missing is the row count from the source, and that's the column to spend time on. Run status would have missed two of my three failures.

Get that count from the source system, and don't compare against a typical day instead. A store that closes also sends fewer rows than usual, so an average can't tell a real drop from a broken feed. Keep a row for every feed as well. If all your stores share one row, a single store that stops loading is easy to miss.

All of this is for batch loads, which is the only kind I tested. The idea should carry over to streaming, but the columns have to change, because a stream doesn't have runs. You'd keep a row per feed per time window, say an hour, comparing the events the source produced with the ones that landed. Count unique event IDs, because a lot of streaming setups can deliver the same event twice. Instead of run status, you'd record how far behind the stream is and whether the window is closed. Streaming systems already have a version of that called a [watermark](https://docs.confluent.io/cloud/current/flink/concepts/timely-stream-processing.html), which marks the point in time up to which they expect to have seen everything. Without it, the last hour always looks a little low, and an agent could explain a drop that fills in by itself.

Then write down how to read it, in the prompt or wherever your agent gets its context, and include what a zero means. Make the check a rule for every number, not only for questions about a drop. If a wrong number would be expensive, I wouldn't leave it to the prompt at all. Have the tool that returns the number return the load status with it, so the agent can't skip it. I haven't tested that version, but one of the 36 runs that had the table and the instruction still missed the problem, because it only checked the last few days.

And when you test your agent, give it real drops too. A test made only of broken pipelines would have told me the plain table was perfect, and I'd have shipped something that explained away a closed store.

This was 480 runs on made-up data with two inexpensive models, and it cost a little over $2. Haiku did the grading, and Claude went back over the close calls. Each count above is small, so don't read much into a difference of one or two. You can run the same thing on your own data: copy a month, delete a week of orders from one copy, and ask your agent what happened.

## Operations is part of the answer now

The bigger change is in how we think about the operational side. Pipeline status has mostly been something for the people who run the pipelines. A job fails, somebody on the data team gets an alert, and if the numbers are going to be off they tell people not to use the dashboard yet. A lot of that depends on a person knowing something and passing it on.

An agent takes that person out of the middle. Someone asks it a question at 8am and gets an answer, whether or not anybody on the data team has seen the alert. If the agent can't see that the load failed, neither can the person reading the answer.

That means the agent can't treat a production issue or an edge case like any other question, and it can't treat the two the same way either. When a load failed, the number is wrong. I'd want the agent to say so first, give the partial number only if it's labeled as partial, and not explain the drop at all, because there may not be one. When the data loaded fine but looks strange, like a store with no sales for 19 days, the number is right and the agent should report it. What it shouldn't do is guess at the reason. It should say what it can't tell from the data and who would know.

Haiku mixed those two up until the columns were explained, and Luna often treated both as a normal month. I'd decide what the agent should do in each case and write it down before people start relying on it, the same way you'd have a plan for an outage. I only tested whether the agents could tell the two apart, so take the handling as advice.

So pipeline status has to become data, and it needs the same care as the revenue table: someone who owns it, definitions for its columns, and tests. It also changes what counts as done. A job that finished isn't enough if the rows aren't there, and fixing a broken load includes making sure the table says so while it's broken. It's easy to treat that as housekeeping for the data team, but once agents are answering the questions, it's part of the answer.
