# Open Source AI Workspace

A multiplayer AI workspace where every teammate has a personal Chief of Staff. Your Chief spots recurring work, prepares a draft, and asks for your input when a decision matters.

## What a Friday could look like

> **Chief** · You’ve written a launch update three Fridays in a row. I drafted this week’s from #launch and the issue tracker. Engineering says Tuesday, but Sales promised Monday. Which date should I use?

You confirm the date and review the draft. Your Chief offers to turn the routine into a shared agent. Next week, anyone with access can mention **@LaunchBrief** in the channel and inspect how it prepared the update.

## Current progress

The private, rule-based prototype supports Chief chat, agents and skills, recursive delegation, and a diagram of each run. After three similar successful requests, it recommends an agent in chat and in Browse. This repository currently contains the project overview. A runnable release is in development.

## Planned workspace

- **Personal Chiefs** can call skills, use existing agents, or create specialists for a new task.
- **Team channels** let people mention shared agents or a teammate’s Chief while keeping private conversations private.
- **Parallel execution** uses the Swarm Infrastructure SDK to let agents delegate independent tasks to subagents. Each run shows which agents and skills contributed.
- **Agent catalog** groups agents under My Created, Shared with Me, and Browse. Users can approve, edit, or dismiss suggestions.
- **Company context** comes from an optional [Hyperspell](https://hyperspell.com) plugin that respects each user’s access permissions.
- **Workspace editing** lets people request changes in plain English, like “Add a panel for launches awaiting approval and let me assign reviewers from it.”

## Discover workflows on day one

With explicit opt-in, users will be able to select ChatGPT or Claude exports and sent emails for analysis. Embeddings and clustering will group similar tasks. The key question is whether the work actually recurs. Three revisions of one email count as one task. Three weekly reports may justify an agent. Users will see the examples behind each suggestion before deciding.

## First public release

- [ ] Connect a language model and persist work across sessions.
- [ ] Test permissions across users and delegated agents.
- [ ] Ship a resettable demo with a fictional team, no signup, and no personal data.
- [ ] Publish the source and a self-hosting guide.

Inspired by [Ramp Glass](https://glass.ramp.com/news/table-stakes-for-proactive-agents) and [Xirui Huang’s work on workflow discovery](https://www.xiruihuang.com/writing/conversations#project-two-workflow-mining-via-embedding-clustering). This is an independent project.
