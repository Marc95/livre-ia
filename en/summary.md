---
layout: page
title: "The method in two pages"
lang: en
ref: resume
permalink: /en/summary/
---

# AI True North: Equipping the Whole Company, from Production to Leaders

*The method in two pages · Marc Messéant · December 2026*

This summary covers the main ideas of the method. The full version, with the studies it cites, the examples and the first-hand accounts, can be downloaded as a PDF from the [Versions of the description of the method](/en/versions/) page. It is also published chapter by chapter in the [weekly episodes](/en/episodes/).

## Where we stand

In 2025, according to Google's DORA report, nine out of ten software professionals were already using AI, for two hours a day on average. The question now is what we hand over to it, and what that changes from the developer all the way up to senior management.

The real gain remains hard to measure. In 2025, METR observed experienced developers who were 19% slower with AI while believing they were 20% faster; the 2026 follow-up found a gain of 4 to 18%. And only a quarter of users truly trust what AI gives them back.

## My thesis: AI works for AI

In an organisation that has really taken AI on board, teams bring the ideas and management sets the course, while production and verification work moves from machine to machine. I write documentation first for the AI assistants that other employees will query, and tests start from a specification that an AI can read.

In such a chain, a single link left without AI is enough to clog everything. Downstream, that person receives more code, releases and documents than they can review. Upstream, they produce material that no AI can pick up. The person is not to blame: what is missing is their tooling. AI must therefore reach every link in the chain, and not only the developers.

The title, AI True North, comes from sailing. True north, geographic north, is not the magnetic north shown by the compass: navigators correct the difference to know where they really are. At sea, the shortest route is not always the best one; depending on the wind and the currents, you tack. Here, AI plays the part of true north: everyone positions themselves in relation to it, without everyone heading towards it. The leader plays the skipper: it is the leader who chooses the route, and the most direct one, handing everything to AI as fast as possible, is not necessarily the one that best reaches the goal. Production is the helmsman: it holds the helm day to day and keeps the course the skipper has set.

The subtitle, “from production to leaders”, also describes a progression. Production is the easiest part to equip today: it works on concrete, measurable things, and AI plugs into the many tools it already has. Leaders deal with scattered information, trade-offs and decisions that are rarely written down; before equipping them, what is implicit has to be made explicit. So I start where AI already has a grip, and work up towards those who set the course.

I add one safeguard. Going faster is not a goal in itself: I judge the gain over the whole cycle, from the request to operations.

## What each chapter says

**1. Improving everyone's work.** AI excels at standard code and is getting better at expert code. Its real limit is disparate code with sprawling connections whose boundaries nobody can describe. Testing is the most profitable use: at one client, API tests generated entity by entity revealed role-control flaws that nobody would have found by hand. These tests must still be built from the documentation, because a test derived from the code freezes its bugs. That documentation is written for AI and also records planned improvements, known risks and what is forbidden.

**2. AI agents.** They take on the work nobody used to do: dependency updates, migrations, clean-up. A quality protocol only becomes mandatory once it is built into the tools. The level of human review can vary with the risk of each change, and an AI assistant can propose that level. Documentation is regenerated with every change and adapted to each reader. Every copy-and-paste done by a human points to a link that is not yet equipped.

**3. Pooling knowledge.** Instructions shared in the repository (AGENTS.md, CLAUDE.md) and a project memory common to humans and machines turn AI into a company tool. This body of rules needs an owner, otherwise it starts to contradict itself. AI copes with contradictions between documents without flagging them, so a dedicated AI agent checks the documentation, and the owner of the rule decides. The transfer of knowledge between seniors and juniors, which AI tends to bypass, must also be protected.

**4. Beyond development.** Sales, marketing, support and management all work from what the product does. Accurate documentation becomes their raw material: to assess the impact of a business request, to get a second opinion on estimates, to answer calls for tender, or to answer customers without interrupting a developer. The documents that sales and marketing write for people are derived from it: only the documentation for AI is kept up to date.

**5. Risks born of decisions.** For each risk, I look for the decision that makes it worse and the one that reduces it. Judging a fix by the speed of the task can trigger a cascade of minor releases. Measuring the volume of code grows technical debt (81% more duplicated blocks according to GitClear). Generated code is not secure by default, and measuring people by output erodes their skills. Open standards limit dependence on a single vendor.

**6. Governance and legal framework.** Management decides once and for all what may be sent to a vendor. A one-page usage policy is enough, and AI assistants can read it too. Every AI agent leaves a trace, says how to roll back, stays within a scope and a budget, and can be stopped at any time.

**7. Teams and roles.** Developers move towards specification and review. Juniors who ask AI for explanations, rather than answers, keep their level of understanding, and that is what they should be taught. Adoption requires an explicit right to make mistakes.

**8. Bringing AI into an established organisation.** An established company moves more slowly than a start-up because people have to be convinced. I start with the chores, rely on volunteers, and ask in-house experts to write the rules for AI. As spreadsheets once did, AI turns everyone into a developer, without versioning or tests. Banning it would be a mistake; it is better to provide the framework that is missing.

**9. Measuring and getting started.** I measure end to end, from request to production, incidents included. The roadmap goes from supervised individual use to AI agents for quality, then to opening up to other business functions. An honest business case talks about capacity and lead time, never about jobs saved.

**10. The problem of sources.** An AI cites its sources with assurance, but has often read only snippets of them. In a report on salmon farming, it cited 36 sources having opened a single page, and three errors appeared when the originals were opened. Several articles can share a single origin, and what is free is often published to persuade. In after-sales support, ten tickets that copy the same answer make only one source. The AI assistant must therefore weigh its sources, trace them back to their origin and say what it has read.

**Appendix A. From idea to code.** An imaginary case follows an idea department by department at a software publisher for conservatory installers: product management, committee, legal, marketing, sales, development, support. Each department receives documents written by the others' AI and writes in turn for the next one's AI. Humans bring the idea, decide and validate; numbered rules and prohibitions follow the project all the way to the tests and support answers.

**Appendix B. Choosing sources.** An AI's review of the sources of its own [report on salmon farming](/rapports/elevage-saumon/) (in French).

## Going further

The full description of the method develops each of these points with figures from public studies and my own experience, from the expert systems of the 1990s to today's AI agents. It is available in English and in French. [Download the latest version](/en/versions/) · [About the author](/en/cv/)
