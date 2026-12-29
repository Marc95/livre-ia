---
number: 3
ref: ep03
lang: en
date: 2026-12-29
title: "Let the machine do what nobody did"
description: "AI agents chain actions instead of answering a question. What they bring, what they cost, and where to put the human in the loop."
source: "\"AI agents\", chapter 2 of the description of the method (version 0.4)"
permalink: /en/episodes/03-let-the-machine-do-what-nobody-did/
---

<div class="aside" markdown="1">

**Before we move into 2027**

I started writing this method in public on 12 December. In three weeks, its description has gone through four versions. It has gained glossary notes in every chapter, an appendix that follows one case from department to department, an English version and a new name, AI True North.

In 2027, the series carries on every Tuesday, chapter by chapter, up to chapter 9 on measuring and getting started. The next versions will add my own accounts where they are still missing, then the full glossary.

Happy New Year to you all.

</div>

*For team leads and developers.*

An AI assistant answers a question. An AI agent[^agent] chains actions: it reads the code, changes it, runs the tests, checks the result and starts again if needed. This is what changed most in 2025 and 2026. AI agents have left the experimental stage, and feedback shows that they create value above all when a human keeps control of validation.

## Let the machine do what nobody did

At Anthropic, an [internal survey of 132 engineers](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic) indicates that AI is involved in about 60% of their work, against 28% a year earlier. What struck me is that 27% of the assisted work simply would not have been done without it: internal tools, clean-up, exploration. Tedious work, in short, that can finally be handed to a machine.

Dependency updates, version migrations and clearing out dead code[^dead] fall into this category. These are debts[^debt] that were never dealt with, for lack of time and appetite. An AI agent can work through them continuously, in the background.

These AI agents are not infallible. A [study of 11,048 pull requests opened by AI agents on GitHub](https://arxiv.org/pdf/2605.22534)[^pr] shows that about 61 to 63% are accepted. Among the rejections, only a third come from a genuine failure of the AI agent. The rest is down to process: duplicates, requests that have become obsolete. The organisation around the AI agent therefore matters as much as the AI agent itself, and above all keeping it up to date: every mistake an AI agent makes should enrich its instructions and the documentation, so that it learns from its mistakes instead of repeating them.

## A mandatory quality protocol, and therefore a technical one

A quality protocol that rests on an instruction is not mandatory. It becomes so when it is built into the tools: hooks[^hook] that run on every change, continuous integration[^ci] that blocks a pull request from being accepted, systematic automatic review.

The model is the one from Meta seen in chapter 1 (and in [episode 2](/en/episodes/02-the-tedious-work-goes-to-the-machine/)). The AI agent proposes, automatic checks filter, the human decides. An [industrial study of automated code review](https://arxiv.org/abs/2412.18531)[^review] on 4,335 pull requests shows that 73.8% of the AI agent's comments are acted on by developers. It also shows the price: the time to close pull requests rises from 5 h 52 to 8 h 20 on average, and useless or wrong comments appear. Quality gains, speed a little less, and the trade-off seems good to me.

## The human in the loop, to a variable degree

In my view, the points of human validation should not be fixed once and for all. An AI assistant can assess, for each change, whether human validation is needed and at what level, depending on quality, risk and the impact on other departments.

This model already exists in the tools. At the end of November 2026, Anthropic launched [Claude Ship](https://thenewstack.io/anthropic-claude-ship-approvals/) in beta. One AI agent reviews pull requests, another fixes failing tests and conflicts[^conflict] without being able to accept a pull request, and a third decides whether a pull request still needs a human reviewer. That decision follows a policy written by the team in the repository[^repo]. A documentation-only change can be approved by the AI agent, whereas a change to billing requires two humans, one of them from the payments team. To help the human decide, the AI agent can provide the old tests and the new ones written after the change, so that they can see what has changed in what is being checked.

The vendor advises starting in observation mode before making the policy blocking. It also warns that the tool ["may miss bugs or security vulnerabilities"](https://itpro.com/software-engineering/anthropics-new-claude-ship-service-hands-the-reins-to-agents-to-fix-and-review-code-changes-but-the-company-warns-it-may-miss-bugs-security-vulnerabilities-or-other-issues). At Anthropic, the number of accepted pull requests more than doubled between June and September, and the share of reverted pull requests fell by more than 40%. These are the vendor's own figures, to be read as such. The doubling of accepted pull requests may also come from the larger number of commits[^commit] generated by AI, and so does not necessarily measure more useful work.

## Start from the specification, without getting locked into it

"Spec-driven development"[^sdd] means writing what you want before having it generated. It is the natural extension of tests built from the documentation. But a specification[^spec] is never set in stone. It must be open to criticism and evaluation, and other solutions must remain open to study.

The human must not stay stuck on what they think is best. They talk with the AI to define their real objective, rather than the interpretation of that objective they put into the specification. AI is often most useful in the gap between what was written and what was really wanted.

In the case followed in appendix A of the [full description](/en/versions/), the specification takes up the salespeople's questions and the legal team's prohibitions, and the AI agent flags what it could not settle.

## Documentation that keeps itself up to date

An AI agent can regenerate the documentation on every change and adapt it to each reader. The reference framework is [Diátaxis](https://www.diataxis.fr/start-here/)[^diataxis], adopted among others by Canonical. It distinguishes four types of documentation for four needs: the tutorial to learn, the how-to guide to get something done, the reference to check, the explanation to understand.

What AI brings is the ability to derive, from a single source (the code, the specifications and the history), these four types for several audiences: developers, support, customers, management. There is not yet any solid quantified study on this point.

---

*The idea is not new. Long before generative AI, at LPA Consultants, I designed an automatic documentation generator for Unédic, the French unemployment insurance body. Using rules, it assembled blocks of text written by humans to produce and automatically maintain documents for very different audiences: jobseekers, liquidators, and finally the writers and the directors.*

---

*At Lefebvre Dalloz, I developed print-on-demand book generation, from texts that the editors kept updating continuously. I also worked there on HTML sites that assembled, on the fly and on demand, texts broken down into topics.*

---

One source for several readers: AI now makes it possible without every block being written by hand.

## Putting AI into the tools

One major lever remains: building and sharing internal MCP servers[^mcp]. This protocol gives AI agents direct, shared access to the company's tools and data. AI agents go faster and consume less, because they no longer have to rebuild that context every time.

More broadly, AI must be inside the tools, the tickets[^ticket], the CRM[^crm], the ERP[^erp], not beside them. A result copied and pasted from one tool to another speeds up one task without rationalising the flow. Every copy-paste done by a human signals a link that is not yet equipped.

---

*The full description of the method can be downloaded, in French and in English, from the [Versions of the description of the method](/en/versions/) page. Its main ideas fit in [two pages](/en/summary/).*

[^agent]: AI agent: an AI program that chains several actions on its own (read, change, check, start again) to reach a goal, instead of answering a single question.
[^dead]: Dead code: part of the code, documentation or AI agent instructions that has become useless but is still in place, where it gets in the way of understanding.
[^debt]: Technical debt: all the simplifications decided on to deliver faster (fewer tests, provisional design, duplicated code). They will have to be reworked later, and the cost of that rework grows over time.
[^pr]: Pull request: a proposed change submitted for review, human or automatic, before it is merged into the software.
[^hook]: Hook: a small program triggered automatically on every change, for example to run checks.
[^ci]: Continuous integration: an automatic chain that, on every change, builds the software and runs the tests. It can reject the change if a test fails.
[^review]: (Code) review: a colleague, or a tool, reading code before it is accepted.
[^conflict]: Conflict: two changes made in parallel that touch the same place and contradict each other. One must be chosen, or the two combined.
[^repo]: Repository: a shared space where a team keeps its code, its documents and its AI agents' instructions, with the history of all their changes.
[^commit]: Commit: a record, as one whole, of a set of changes that belong together, with a message describing them.
[^sdd]: Spec-driven development: development guided by the specification. You first write what you want, then have it produced.
[^spec]: Specification: a written description of what the software must do, drawn up before building it.
[^diataxis]: Diátaxis: a method for organising technical documentation. Canonical is the publisher of the Ubuntu operating system.
[^mcp]: MCP (Model Context Protocol): an open standard that lets AI assistants plug into the company's tools and data. An MCP server is one of those connections.
[^ticket]: Ticket: a request recorded in a tracking tool (support, incident, change), with its history and status.
[^crm]: CRM: customer relationship management software (contacts, sales, history of exchanges).
[^erp]: ERP: enterprise resource planning software, which manages orders, stock, invoicing, accounting, etc. in a single tool.
