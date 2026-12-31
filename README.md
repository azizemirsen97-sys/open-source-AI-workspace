# Open Source AI Workspace

![Demo showing a launch email for Maya and Slack feedback for Varun’s team prepared from one message and approved together](demo/workspace.gif)

*Simulated workflow with fictional data. No messages are sent.*

This project was inspired by [Ramp Glass](https://glass.ramp.com/news/table-stakes-for-proactive-agents). After being unable to access the platform, I decided to build an open-source alternative that anyone could deploy, customize, and extend.

At its core is a **proactive AI Chief of Staff designed to keep each user accountable.** With permission-based access to Slack, email, and meeting notes, it will track commitments, identify outstanding responsibilities, anticipate upcoming work, and follow up before deadlines are missed.

The goal is to give every individual the operational support of a dedicated Chief of Staff.

## One message, two tasks

Select tasks from Today to tag them in chat. Give each task its own instructions in one message, then review and edit the drafts before approving them together.

## What that could look like

> **Chief** · You told Maya in Wednesday’s meeting you’d email her the launch plan by noon today. Engineering just confirmed Tuesday in #launch. I checked your sent email and couldn’t find an update to Maya. I drafted one with the new date. Want to review it before your 11:30 call?

With your permission, your Chief would follow the Slack threads, email, and meeting notes you share. It would check what you’ve already done, prepare the next step, and follow up while you still have time to act.

If you write the same update every Friday, your Chief could offer to turn it into a shared agent. Anyone with access could then mention **@LaunchBrief** in the channel and inspect how it prepared the draft.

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

Workflow discovery was inspired by [Xirui Huang’s work on workflow discovery](https://www.xiruihuang.com/writing/conversations#project-two-workflow-mining-via-embedding-clustering). This is an independent project.
