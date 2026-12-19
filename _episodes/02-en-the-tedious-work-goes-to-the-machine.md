---
number: 2
ref: ep02
lang: en
date: 2026-12-22
title: "The tedious work goes to the machine"
description: "Writing code, testing it, documenting it: where the gain from AI is real, where it is not, and why documentation should be written for AI first."
source: "\"Improving everyone's work\", chapter 1 of the description of the method (version 0.3)"
permalink: /en/episodes/02-the-tedious-work-goes-to-the-machine/
---

*For developers and team leads.*

The first use of AI, and by far the most widespread, is to help everyone with what they already do: writing code, testing it, documenting it. It is also where the gap between perceived gain and real gain is widest. I would like to show here where the gain is real and where it is not.

## Producing code

AI excels at standard code: format conversions, "plumbing" code between two systems, data-entry screens, prototypes (first trial versions). A [field experiment run by Microsoft and Accenture](https://www.microsoft.com/en-us/research/?p=1148213) with 4,867 developers measured 26% more completed tasks with an AI assistant, with larger gains among junior profiles.

You often hear that the limit of AI is difficult code, "expert" code. That is not what I see. Expert code is handled better and better, model after model. The real limit lies elsewhere: disparate code, with many sprawling connections, whose outline you simply cannot give to the AI. When you cannot tell the AI assistant where what it needs to understand begins and ends, it works from a partial view, and its proposals are locally right but globally wrong.

That probably explains the METR result quoted in the [first episode](/en/episodes/01-ai-works-for-ai/). Experienced developers, working on code they know intimately, carry in their heads a context the AI does not have. They then spend more time correcting the AI assistant than it saves them.

---

*At one client, a publisher of reference documents and analyses, the production chain was built up in layers over the years. It mixes several languages, some of them created for the occasion and known only in-house. Processing runs as batches[^batch] launched by hand, after validation and proofreading phases of varying length. The same text can feed several analyses, published at different rhythms. The whole thing works, but its documentation boils down to a series of technical sheets, more or less up to date, that repeat each other in places and leave functional gaps elsewhere.*

*A first attempt set out to create a single documentation, then to replace this code with a modern development architecture. It failed for two reasons: the team had a poor command of AI tools, and it tried to hand everything over to AI. Yet knowledge of this chain is spread across several people, some of whom have left the company. Those who remain are enough to keep it running day to day, but nobody has a view of the chain as a whole any more, and that outline is precisely what the AI assistant would have needed. The project was abandoned, and another rebuilding strategy was put in place.*

---

Conversely, AI is invaluable for understanding code you do not know. Taking over an old module, onboarding a newcomer, exploring a part of the application nobody has opened for years: the AI assistant reads, summarises, traces the calls[^calls], and makes approachable what was not. It also serves as a first reviewer, before the human review[^review], flagging the obvious omissions so that the human reviewer can focus on substance.

Finally, AI makes possible modernisation work that kept being postponed: merging duplicated code, updating versions and dependencies, adapting code to another environment. We will see in chapter 5 that postponing it has become a risky decision in itself.

## Testing: the tedious work goes to the machine

Tests are, in my view, the most profitable use: systematic work that nobody likes doing, where AI takes nobody's place and judgement stays human.

---

*At one client, we generated API test suites[^api] entity by entity[^entity]. This work revealed role-control flaws[^role]. Nobody would have found them by hand, quite simply because nobody would have written those hundreds of repetitive tests by hand. About 700 tests were generated this way. Around fifty showed that the code did not cover every possible case, which meant either a risk of bugs or security flaws.*

---

The condition is filtering. Meta industrialised the generation of unit tests[^unit] with [TestGen-LLM](https://arxiv.org/abs/2402.09171): 75% of the generated tests compile[^compile], 57% pass reliably, 25% increase coverage[^coverage]. Only those that clear all three steps are proposed to an engineer, and 73% of those proposals were accepted in production. The automatic filter is what makes the system valuable, far more than the generator itself.

Once this filter is in place, the number of tests stops being a limit. Every change can generate new ones, which guard against regressions and sometimes uncover other errors. The DORA report rightly notes that ensuring things work before release to production[^production] remains teams' weak point. All the more reason to put AI to work on testing, and not only on producing code.

---

*Another example concerns processing set off by triggers[^trigger] in a database. Helped by AI, the developer writes these triggers relying on indexes[^index], so as not to block reads. He thinks he has thus avoided any side effect[^side] on the rest of the code. The unit tests are created, everything goes well, and the release to production brings no negative feedback.*

*A few months later, an overall performance effort makes the code markedly faster. Large-scale tests are then run, with plenty of data, to check the results. The trigger processing, however, does not get faster; it even slows down. Digging into it, we find that, since the system runs on several processors, the triggers run in parallel on changes they have not yet had time to process, and the whole thing ends up out of sync.*

*These tests had not been run when the triggers were created, for two reasons. AI had not suggested them, because the production chain does not run tests lasting several hours on large data volumes. And the developer did not picture such a volume within scope: simulating changes by several hundred users, which never happens in real life, did not seem realistic to him and would have meant long, repetitive work. Without AI and without this optimisation work, this technical debt[^debt] would have gone unnoticed. So the triggers' synchronisation was reworked to get rid of it.*

---

## Testing against what is expected

A trap lies in wait for these generated tests, though. A test built from the code checks what the code already does, bugs included. It freezes the current behaviour instead of checking the expected behaviour.

The answer is to test from the documentation rather than from the code. An AI assistant writes functional, then technical documentation, which a human technical-writing specialist can review, and the tests are generated from it. It is a particular form of the V-model[^vmodel] or W-model, with short circuits: the machine links the specification[^spec] directly to the test. Back in 2023, Mark Ridley described this "test driven solution design"[^tdsd], where tests written at design time also document the application.

---

*The idea is not new to me. In 2000, I was working on a mechanism that generated tests from a mock-up[^mockup] of a program expressed as AI rules. This mock-up could be run, executed, tested. It was then turned into technical specifications for developers and into tests, with data generated in a database. Each test stated uniquely which part it tested, and the dependencies between tests were expressed. It worked nothing like today's AI, but the intent was the same: start from what is wanted, not from what exists.*

---

## Documenting: writing for AI first

Documenting existing systems, summarising modules, describing APIs: this is the least contested use of AI. Its limit is well known: freshness. Documentation generated once goes stale just like documentation written by hand, which leads naturally to the writer AI agents[^agent] of chapter 2.

Who are we writing for? I believe we should write for AI first. Its real readers will be the AI assistants used by other employees, in support, sales, marketing and management. It will not be humans reading it from the first page to the last. So it must be complete, structured, explicit about business rules[^rules] and edge cases[^edge], rather than pleasant to read.

This documentation must not describe only how things work. It must also contain the improvements under consideration, the known risks, whether technical debt or operations, and what is forbidden. An AI assistant that reads such documentation can weigh the whole. It can then explain to a human why it objects to a request, or why it proposes an idea nobody had thought of.

This is the first concrete case of the principle set out in the first episode: AI works for AI. Documentation that an AI assistant cannot use is a link left without AI, and that link will become the bottleneck for support, sales or management.

Appendix A of the [full description of the method](/en/versions/) shows what these documents written for AI look like, from the opportunity note down to the specification, with their sources, their prohibitions and their numbers.

---

*The full description of the method can be downloaded, in French and in English, from the [Versions of the description of the method](/en/versions/) page. Its main ideas fit in [two pages](/en/summary/).*

[^batch]: Batch: automatic processing that runs in one go over a set of data, launched at a fixed time or by hand.
[^calls]: Tracing calls: following which part of the program calls another, to understand how it fits together.
[^review]: (Code) review: a colleague, or a tool, reading code before it is accepted.
[^api]: API tests: tests that call a piece of software's entry points directly (its API, the door through which other programs use it), without going through the screens.
[^entity]: Entity: a type of data the software manages, for example a customer, an order or an invoice.
[^role]: Role control: checking that each user can only reach what their role allows.
[^unit]: Unit test: a test that checks a small part of the code, isolated from the rest.
[^compile]: Compile: translate the code written by the developer into an executable program. Code that compiles has no formal errors, which does not mean it does what is expected.
[^coverage]: (Test) coverage: the share of the code checked by at least one test.
[^production]: Release to production: the moment a new version goes into service for real users.
[^trigger]: Trigger: a small program that a database runs by itself when a piece of data is added, changed or deleted.
[^index]: Index: a structure that lets a database find information quickly, like the index of a book.
[^side]: Side effect: an unforeseen consequence of a change on another part of the system.
[^debt]: Technical debt: all the simplifications decided on to deliver faster (fewer tests, provisional design, duplicated code). They will have to be reworked later, and the cost of that rework grows over time.
[^vmodel]: V-model: a classic project method where each design step (need, specification, detailed design) has its own verification step facing it. The W-model adds, to each design step, the preparation of its tests.
[^spec]: Specification: a written description of what the software must do, drawn up before building it.
[^tdsd]: Test driven solution design: designing the solution guided by tests written at design time.
[^mockup]: Mock-up: a first, simplified version of a system, which does not do everything but can already run, to check that you are heading in the right direction and to discuss it with future users.
[^agent]: AI agent: an AI program that chains several actions on its own (read, change, check, start again) to reach a goal, instead of answering a single question.
[^rules]: Business rules: rules specific to the company's activity (how a price is calculated, the conditions for an entitlement, etc.).
[^edge]: Edge cases: rare or extreme situations, easily forgotten, where errors hide.
