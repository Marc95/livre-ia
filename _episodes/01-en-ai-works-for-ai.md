---
number: 1
ref: ep01
lang: en
date: 2026-12-12
title: "AI works for AI"
description: "Nine out of ten software professionals use AI. What they hand over to it, and why a single link without AI is enough to clog the whole chain."
source: "the introduction of the description of the method (version 0.1)"
permalink: /en/episodes/01-ai-works-for-ai/
---

In 2025, according to Google's DORA 2025 report, nine out of ten software professionals were already using AI, for two hours a day on average. Nobody asks any more whether to go for it. The question now is what we hand over to it and what that changes, from the developer all the way up to senior management.

Those who use it remain divided, though. More than 80% of the users surveyed by DORA say they are more productive, and only 24% truly trust what AI gives them back. The 2025 Stack Overflow survey points the same way: 29% of developers believe the answers are accurate, down from 40% a year earlier. What annoys them most is "almost right" code, the kind you think is fine until the day it causes trouble.

Measuring the real gain is harder than it looks. In 2025, the research organisation METR observed experienced developers working on their own code: with AI, they were 19% slower, while being convinced they had gained 20%. The 2026 follow-up, run with more recent tools, found a gain of 4 to 18% this time. But some developers now refuse to do certain tasks without AI, which makes the comparison shaky.

## The thesis of the method

DORA sums up the situation with a phrase I am happy to borrow: AI is "a mirror and a multiplier". A team that tests seriously and reviews its code goes faster with it. Where those habits are missing, it makes debt and risk grow, and faster than before.

My own guiding idea goes further.

> In an organisation that has really taken AI on board, AI works for AI.

Teams bring the ideas and management sets the course, while production and verification work moves from machine to machine. So I write documentation first for the AI assistants that other employees will query. And I prefer to have it written by an AI assistant, which knows better than I do what another AI will understand.

Tests follow the same logic: they start from a specification that an AI can read, a specification that AI has often written itself.

In such a sequence of tasks, a single link left out is enough for everything to clog up at that point. Someone working without AI simply cannot keep up. When the people around them produce with AI, the volume changes scale: more code, more releases, more documentation and more tests land on their desk.

Downstream, that person becomes the bottleneck, and in the end they are asked to go faster, which means reviewing less carefully or approving what they have not had time to understand.

Upstream, the problem is reversed. They do not produce enough, nor in a form an AI can pick up: a specification written the old way, with its unstated assumptions, forces the next AI to guess, and those waiting for the work are left with nothing to go on.

In both cases, the person is not to blame. What is missing is their tooling, and that is why AI must reach every link in the chain, and not only the developers.

I also hold to one safeguard: going faster is not a goal in itself. Handing a task to AI only to save time often costs more later, in fixes and rework. I judge the gain over the whole cycle, from the request to operations, and not on a single task taken in isolation.

I have seen this film before, with the first HTML applications. We had to ship fast, so we shipped, with no serious analysis, few tests and almost no support for users. Afterwards, we spent our time chasing change requests that touched every level.

## How to read this description of the method

I write for three kinds of readers, and each chapter states at the start who it is mainly for.

- **Developers** will find in chapters 1 and 2 what changes in practice in their work: producing code, testing, documenting, delegating to agents.
- **Team or product leads** should read chapters 2, 3, 4, 7 and 8 first, on agents, pooling knowledge, opening up to other business functions, how teams evolve and bringing AI into an established organisation.
- **Executives** can go straight to chapters 5, 6, 8 and 9: the risks born of their decisions, governance, leading change in an established company, and how to measure and get started.

If these three readers nonetheless find everything in a single description of the method, that is deliberate. Each of them should feel part of one structure, know where they stand in it and understand how the others work. Developers gain from understanding management's decisions, and executives from knowing what those decisions change in their teams' work.

---

*The full description of the method can be downloaded, in French and in English, from the [Versions of the description of the method](/en/versions/) page. Its main ideas fit in [two pages](/en/summary/).*
