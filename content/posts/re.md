+++
author = "Mark Barta"
title = "Review the Risky Half: Notes on re"
date = "2026-12-13"
description = "Agents write code faster than we can review it. re is a research project asking a different question: which changes actually need a careful review?"
tags = [
    "AI Engineering",
    "Code Review",
    "spwn",
]
categories = []
draft = false
+++

In my [last post](/posts/spwn/) I wrote about running five or ten agent sessions at once, and how I became the bottleneck reviewing all of them. spwn got better at showing me what needed my attention. It didn't change the fact that every change still waited for a careful review, mine or someone else's.

So I started a second spwn project to attack that from the other side. It's called **re**, the risk evaluator, and it's [open source](https://github.com/spwn-gg/re). It's a research project first, so this post is mostly about what I tried and what the numbers say.

## The question

Most teams review every change the same way. A typo fix in the docs and a rewrite of the session handling both wait for an approval, and the reviewer gives both roughly the same attention. When people wrote all the code, that was slow but tolerable. When agents write it, the review queue becomes the whole job.

But most changes are fine. On Django, from 2021 to 2025, about **3.9%** of commits needed a confirmed regression fix within a year. The rest never came back.

That suggests a different question. Instead of "how do we review faster?", ask "which changes actually need a careful review?" If you could reliably pick out a large, boring, low-risk set, you could merge those quickly and spend your reviewers on the few changes that are likely to hurt.

## What re does

re gives a commit or pull request a probability: the chance that within a year, another change will have to fix something it broke. It puts that in a bucket (high at 15%+, medium at 5%+, low otherwise) and adds a **fast-track** flag for changes that are safe to review lightly.

It gets there from two sources.

**Your repository's history.** re labels past changes as risky when a later commit names them as the cause of a bug, like Django's `Regression in <sha>` or the kernel-style `Fixes: <sha>` trailer. Repos that don't write those get labelled with SZZ, which runs `git blame` on the lines each bug fix changed to guess who caused it. Then a plain logistic model learns from features like file age, churn, number of authors, past regressions in the touched files, author experience and how spread out the change is. Every feature is computed from a snapshot pinned to that commit, so nothing gets to peek at the future.

**An LLM reading the diff.** A decision model reads the commit message and diff and answers low, medium or high. A small stacked model combines that verdict with the history score and calibrates the result to confirmed regressions.

## What I measured

Everything is out-of-time: train on earlier years, test on later ones, the way you'd actually use it. The main metric is PR-AUC, where a random guess scores the share of risky changes.

I started on Django, then checked QEMU (C, hardware emulation, a different team and process), and two repos the general model had never seen, flask and pandas.

| repo | random | diff size | history model | history + LLM |
|---|---|---|---|---|
| Django 2021-25 | 0.039 | 0.116 | 0.179 | **0.248** (2023-25) |
| QEMU | 0.035 | 0.080 | 0.105 | **0.182** (2023-25) |
| flask (unseen) | 0.027 | 0.109 | 0.211 | **0.216** |
| pandas (unseen) | 0.092 | 0.196 | 0.302 | **0.310** |

The combined score needs two closed years of history to train, so on Django and QEMU it starts in 2023. Flask and pandas are labelled from `git blame` guesses, so their numbers are noisier.

Diff size is the baseline everyone reaches for, and it's a decent one. History beats it everywhere, and the LLM verdict on top beats that. On Django, the top 10% of changes by score hold about half of all the risky ones.

A few things surprised me along the way.

**The LLM is cheap and it's good.** I used Groundhog (`baseten/groundhog-1`) through OpenRouter. Scoring all 5,041 Django test commits cost $0.31. On its own its verdict beat my history model. I also tried Jev 1.14; it ranked about as well overall, but Groundhog put more of the risky changes at the very top, which is what a reviewer sees first. Using both cost twice as much for no clear gain.

**Better labels beat better features.** Adding SZZ's blame-traced labels to training raised PR-AUC from 0.173 to 0.195. Adding four new groups of history features (author familiarity, recent churn, co-change partners left untouched, code changed without tests) did nothing measurable. Reverts as extra labels made things slightly worse.

**Your own history matters most.** A model trained on Django and used unchanged on QEMU still matched the LLM alone, but its probabilities ran low. Retraining on QEMU's own labels is where most of the gain came from. In testing, a repo-only model starts winning at about 50 risky labelled changes, so that's when re switches from the general model to one of your own.

**I can't fully rule out memorization.** Groundhog is built on Gemma 4 and may have seen Django's history. Stripping the commit message and scoring the diff alone left its ROC-AUC unchanged, and it still beat history in 2025. But its edge is biggest in 2021 and 2022, which is suspicious. The clean test needs commits from after its training cutoff, and those labels won't be complete until late 2027.

## Flipping it around: fast-track

Ranking is nice for research. It's not something a team acts on. What a team can act on is a yes or no: does this change need a careful review?

So I turned the problem around. Instead of finding the risky changes, find the ones that are safe to fast-track, with a promise attached: **at most 5% of the risky changes slip into the fast lane.**

![Line chart of the share of changes fast-tracked against the share of risky changes let through, for Django, QEMU, flask and pandas. At 5% let through, re fast-tracks 49% of Django, 35% of QEMU, 68% of flask and 41% of pandas changes.](/img/re-fast-track.svg)

| repo | fast-tracked at 2.5% let through | at 5% | at 10% |
|---|---|---|---|
| Django | 33% | 49% | 57% |
| QEMU | 21% | 35% | 44% |
| flask | 35% | 68% | 73% |
| pandas | 34% | 41% | 51% |

The chart is the whole trade-off. Each line is a repo. Slide right and you fast-track more of your changes, at the price of letting more risky ones through. The dotted line is what you'd get picking changes at random, and every repo sits far above it.

On Django, the fast-tracked half has a risky rate of 0.37%, ten times below the 3.9% average. Half your changes, a tenth of the risk.

The cut-off has to be set per repo from its own history, because the score that gives 5% misses is different everywhere. And repos drift. When I set the cut-off on years up to 2023 and applied it to 2024 and 2025, some repos let through more than 5%. So re aims for 2.5% on past data to keep the 5% promise in the future. On Django with the LLM, that still fast-tracks 35% of changes, and 1.4% of the risky ones slipped through.

## How re compares to DRS-OSS

The closest open-source project to re is [DRS-OSS](https://arxiv.org/html/2511.21964v2), from researchers at Concordia and the University of Tennessee. Two of its authors also co-wrote [Meta's paper](https://arxiv.org/abs/2410.06351v1) on using LLMs to score diff risk, so it's a serious reference point.

The interesting part is that we picked the same two ingredients and combined them in opposite ways. Both use the classic history metrics (size, spread, file history, author experience) and an LLM reading the diff. DRS-OSS puts everything into one model: it fine-tunes Llama 3.1 8B on about 85,000 labelled commits, with the metrics turned into tokens in the prompt. re keeps a calibrated statistical model and adds an off-the-shelf LLM verdict as one more input, with no training on the LLM side.

| | DRS-OSS | re |
|---|---|---|
| LLM | Llama 3.1 8B, fine-tuned | Groundhog via API, used as-is |
| Labels | `git blame` guesses on bug fixes, no time limit | Confirmed culprits within a year, `git blame` only where a repo has none |
| Benchmark | 14 Apache Java projects, 2003-2019 | Django and QEMU, plus flask and pandas never seen in training |
| Risky share in test | about 19% | 3.9% (Django) |
| Output | risky or safe, plus confidence | calibrated probability, bucket, fast-track flag |
| Promise | none | at most 5% of risky changes fast-tracked |
| Runs on | a GPU per model service | CPU, about $0.00006 per change for the LLM call |
| ROC-AUC | 0.895 | 0.851 (Django 2023-25) |

It's tempting to line up the headline numbers, but they don't compare. DRS-OSS leads with an F1 of 0.641; re leads with a PR-AUC of 0.248. Precision-based numbers like these rise with the share of risky commits, and the paper's own table implies about 19% of its test commits are risky, five times Django's 3.9%. A model that flags everything gets precision 0.19 on their test set and 0.039 on mine.

ROC-AUC doesn't depend on that share, so it's the fairest single number: 0.895 for DRS-OSS, 0.851 for re. But that's still different data with different labels. `git blame` labels tend to follow commit size, since big commits touch more lines that later get fixed, which makes them easier to predict. DRS-OSS also trains and tests on the same 14 projects.

### Running re on DRS-OSS's own data

So I [ran re on Kafka](https://github.com/spwn-gg/re/pull/10), one of the 14 Apache projects in DRS-OSS's benchmark, with that benchmark's labels and DRS-OSS's own train, validation and test windows. The paper just says "80/10/10 chronological", so I rebuilt the split from its training code. One side finding: the rebuilt test window is 19.8% risky once you leave out Hadoop, whose test commits are all labelled clean. That matches the 19.2% implied by the paper's own table, so DRS-OSS most likely tested without Hadoop.

| model, Kafka test window (268 commits, 27% risky) | ROC-AUC | PR-AUC | F1 |
|---|---|---|---|
| diff size | 0.784 | 0.599 | 0.476 |
| logistic on the benchmark's 12 classic metrics | 0.798 | 0.597 | 0.477 |
| re history model | 0.782 | 0.567 | 0.509 |
| Groundhog verdict alone | 0.805 | 0.583 | 0.535 |
| **re history + Groundhog** | **0.811** | **0.618** | **0.543** |
| DRS-OSS (paper, 14 projects pooled) | 0.895 | not reported | 0.641 |

The honest read: on Kafka, re is level with the simple baselines in DRS-OSS's own paper (CodeReviewer 0.815, JITGNN 0.81), not with DRS-OSS. With only 73 risky test commits the range is wide (0.75 to 0.87), so one project can't pin down the size of the gap. And DRS-OSS doesn't report per-project numbers or publish its weights, so I can't score it on Kafka alone.

Some of DRS-OSS's 0.895 comes from pooling projects. A score that is nothing but each project's past risky rate gets 0.69 on its test window. Take that away by leaving out Hadoop, and a plain logistic model on the 12 metrics gets 0.82. So DRS-OSS's lift over simple models looks real, at about +0.07. That's what fine-tuning an 8B model buys you, and it's the best evidence I have that fine-tuning is its edge.

The labels matter here too. On Kafka, diff size alone gets 0.78 and every model sits within a few points of it. Groundhog lifted re's PR-AUC by 9% on Kafka, against 19% on Django, where the labels are confirmed regressions rather than blame guesses. The whole Kafka run cost $0.19 in LLM calls.

One thing still doesn't add up: the paper reports catching 31.5% of risky commits by holding back the top 5%. With about 19% of the test set risky, flagging 5% can catch at most about 26%. It may be a reporting slip or a different test set, and I'd welcome a correction.

Where re differs is everything around the score: calibrated probabilities, a stated fast-track promise, labels that mean "this actually broke something", tests on repos it never trained on, and no GPU. Next I want to run all 14 projects pooled, to compare on DRS-OSS's exact headline number, and Flink for a tighter single-project result.

## What this means for merging faster

This is the part I care about. If half your changes can be fast-tracked with a bounded miss rate, the policy writes itself:

- **Low risk, fast-tracked:** a light review, or let an agent review it, and merge.
- **Medium:** the normal review.
- **High:** a careful review by someone who knows that part of the code, maybe a second reviewer, and tests before it goes near `main`.

Your review effort stops being spread evenly and goes where the risk is. With agents writing more of the code, that's the difference between a review queue that grows forever and one that keeps up.

It also fits how I think about spwn. Coordination is policy, and this is one more input to that policy. A merge queue that knows a change is low risk can let it through with less ceremony. One that knows it's high risk can hold it for the right person.

## The one-line habit that makes it work

re only reads git, so it only knows what your commit messages say. The single most useful thing a team can do is name the culprit when fixing a regression, on its own line:

```
Fixes: a1b2c3d4e5f6 ("Validate required form fields")
```

With 100 or more of those in three years, re labels your repo from them directly instead of guessing with `git blame`. QEMU's labels are good because they've written that trailer since around 2018. Pandas has none, and blame guesses mark 11% of its commits risky, well above the ~4% confirmed rate on Django and QEMU. Better labels were the biggest lever I found, and this is how you get them.

## Try it

re is an early research release. The command line and model format may still change, and the bundled general model isn't published yet, so for now onboarding a new repo means building one yourself. You need Python 3.11+ and a full clone of your repo; re only runs read-only git commands. The [README](https://github.com/spwn-gg/re) walks through installing it, onboarding a repo and scoring a commit or pull request. Without an OpenRouter key it uses the history model alone and no code leaves your machine.

What I'd love to know is whether fast-track holds up on your repo. How much of your queue could merge with a light review, and how much risk would slip through? If you try it, tell me what you find.
