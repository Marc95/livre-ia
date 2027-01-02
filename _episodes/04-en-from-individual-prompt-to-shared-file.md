---
number: 4
ref: ep04
lang: en
date: 2027-01-05
title: "From the individual prompt to the shared file"
description: "AI becomes a company tool when instructions, rules and project memory are shared and maintained like code. Provided it does not break the passing of knowledge between people."
source: "\"Pooling knowledge\", chapter 3 of the description of the method (version 0.5)"
question: "Where you work, who keeps your AI assistants' instructions up to date?"
permalink: /en/episodes/04-from-individual-prompt-to-shared-file/
---

*For team leads and executives.*

As long as each developer keeps their instructions, tricks and prompts[^prompt] to themselves, AI remains a personal tool. It becomes a company tool when that know-how is shared, versioned[^versioned] and maintained like code. That is the consensus that formed in 2025 and 2026.

## From the individual prompt to the shared file

The consultancy Thoughtworks places [curated shared instructions for software teams](https://www.thoughtworks.com/radar/techniques/curated-shared-instructions-for-software-teams)[^curated] at the highest level of its Radar, "Adopt"[^radar]. The individual prompt is described there as an anti-pattern[^antipattern] for mature teams. The examples given are AGENTS.md or CLAUDE.md files[^agentsmd] kept in the repository[^repo], shared commands, and libraries[^library] of prompts for non-technical tasks.

The AGENTS.md format has become an open standard. In December 2025 it was handed to the Linux Foundation's [Agentic AI Foundation](https://linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation), together with the MCP protocol[^mcp], and it is used by more than 60,000 open source projects.

These files are the simplest form of documentation written for AI. They tell the AI assistant how the team works, what it forbids itself and why. Every new AI assistant, like every newcomer, thus starts with the team's knowledge rather than from scratch.

## A project memory shared by humans and machines

Beyond rules, a project builds up decisions, context and known pitfalls: why a given architecture[^architecture] was chosen, which attempt failed, which module must not be touched without warning the operations team. This memory must be accessible to humans and AI alike. If it lives only in the heads of the old hands, the AI assistant will sooner or later suggest what has already been tried and dropped. Above all, it will not be able to challenge a past decision that the facts have since contradicted.

## Rules that have an owner

Development rules, conventions, the reference architecture, the various pieces of documentation and the change log form a living body of material. Release notes can be generated from commits[^commit] and pull requests[^pr]. That requires clean commit messages and pull requests, which makes automatic generation a lever for discipline as much as a time saver.

But a shared body of rules without an owner decays quickly. Rules contradict each other, obsolete instructions stay in place, and AI scrupulously applies rules that nobody defends any more. So an owner must be named and a regular review planned, as for any other company asset.

Part of this review can be entrusted to an AI agent whose only job it is. AI copes with contradictions between documents without flagging them: this AI agent spots them, like the readers in a publishing house, and the owner of the rule decides.

## Do not break the passing of knowledge between people

Sharing has a downside. [Anthropic's survey](https://www.anthropic.com/research/how-ai-is-transforming-work-at-anthropic) reports that senior engineers see juniors coming to ask them questions less often, because AI answers in their place. Knowledge then flows between people and the machine, but no longer between people.

Sharing must therefore also protect those exchanges. It organises what AI knows about the company, and it preserves the moments when a senior explains to a junior why things are the way they are. Chapter 7 comes back to this point, which bears directly on training.

---

*The full description of the method can be downloaded, in French and in English, from the [Versions of the description of the method](/en/versions/) page. Its main ideas fit in [two pages](/en/summary/).*

[^prompt]: Prompt: an instruction, question or request given to an AI.
[^versioned]: Versioned: kept with the history of all its changes, so that an earlier state can be restored.
[^radar]: Thoughtworks Radar: a regular publication by the consultancy Thoughtworks that rates techniques and tools, from "Adopt" to "Hold" (to avoid).
[^curated]: Curated: chosen, sorted and carefully maintained.
[^antipattern]: Anti-pattern: a widespread practice that is recognised as bad.
[^agentsmd]: AGENTS.md, CLAUDE.md: text files kept with the code, in which the team writes the instructions that AI assistants must follow.
[^repo]: Repository: a shared space where a team keeps its code, its documents and its AI agents' instructions, with the history of all their changes.
[^library]: Library, package: a ready-made software component, published online, that developers include in their code instead of rewriting it.
[^mcp]: MCP (Model Context Protocol): an open standard that lets AI assistants plug into the company's tools and data. An MCP server is one of those connections.
[^architecture]: Architecture: the overall organisation of a piece of software, its main parts and how they communicate.
[^commit]: Commit: a record, as one whole, of a set of changes that belong together, with a message describing them.
[^pr]: Pull request: a proposed change submitted for review, human or automatic, before it is merged into the software.
