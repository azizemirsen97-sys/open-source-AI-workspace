# Open Source AI Workspace

**Your team’s AI workspace. Multiplayer. Proactive.**

Build agents with your team, share them in channels and personalize them for private work. Every person has a private Chief of Staff that catches requests, keeps track of commitments and coordinates other agents before a deadline slips.

[Website](https://open-source-ai-workspace.noblegem8192.chatgpt.site/) · [Browse agents](https://open-source-ai-workspace.noblegem8192.chatgpt.site/demo#browse) · [Try team setup](https://open-source-ai-workspace.noblegem8192.chatgpt.site/demo#teams)

![Demo showing a launch email for Maya and Slack feedback for Varun’s team prepared from one message and approved together](demo/workspace.gif)

This project was inspired by [Ramp Glass](https://glass.ramp.com/news/table-stakes-for-proactive-agents). After being unable to access the platform, I decided to build an open-source alternative that anyone could deploy, customize, and extend.

## Find the agents your team uses

[Browse agents](https://open-source-ai-workspace.noblegem8192.chatgpt.site/demo#browse) compares **What’s hot in your team** with **What’s hot in the company**. Each list ranks shared agents by successful direct runs in workspace channels over the last seven days. Private chats, drafts and background delegates stay out of the counts.

[Try team setup](https://open-source-ai-workspace.noblegem8192.chatgpt.site/demo#teams) with a fictional Slack directory. In a connected workspace, the owner can opt in to identify their team from Slack user groups and visible profile fields. The preview can show a reporting line when Slack exposes manager links. Confirm the suggested team or enter one manually. Only your chosen team name is saved from the preview.

## One team, shared agents

Mention **@LaunchBrief** in a team channel. It can ask Meeting notes and Risk review to work in parallel and bring their findings back to everyone. Teammates can also give each other permission to mention their Chiefs without opening up their private chats or task lists.

[Try a shared agent](https://open-source-ai-workspace.noblegem8192.chatgpt.site/demo#agents) in **Agents → Shared with Me**. Jules has shared **Partner notes** with you.

- **Share.** Start with a private agent. The owner can share it with the workspace and choose individual editors. Everyone with access can inspect its instructions, skill and delegates.
- **Duplicate for yourself.** Save an independent private copy under **My Created**. You own the copy. It includes the instructions, skill and private copies of custom delegates. Built-in delegates stay linked to the library. Chats, access grants and personal preferences stay with the original.
- **Build together.** Edit the shared instructions, skill and delegates. Each save records the editor and advances the version. If a teammate saves first, you can copy your changes and reopen the latest version.
- **Personalize.** Choose a response format or add private instructions. The team keeps using the shared version in channels. The demo applies formatting locally. Free-form instructions require an enabled model and apply to the selected agent in private runs.

## One message, two tasks

Select tasks from Today to tag them in chat. Give each task its own instructions in one message, then review and edit the drafts before approving them together.

## What that could look like

> **Chief** · You told Maya in Wednesday’s meeting you’d email her the launch plan by noon today. Engineering just confirmed Tuesday in #launch. I checked your sent email and couldn’t find an update to Maya. I drafted one with the new date. Want to review it before your 11:30 call?

With your permission, your Chief would follow the Slack threads, email, and meeting notes you share. It would check what you’ve already done, prepare the next step, and follow up while you still have time to act.

If you write the same update every Friday, your Chief could offer to turn it into a shared agent. Anyone with access could then mention **@LaunchBrief** in the channel and inspect how it prepared the draft.

## Current progress

The [hosted prototype](https://open-source-ai-workspace.noblegem8192.chatgpt.site/app) supports saved two-person workspaces, optional OpenRouter models, agent permissions and a diagram of each run. The [no-signup demo](https://open-source-ai-workspace.noblegem8192.chatgpt.site/demo) uses fictional examples, including the team directory and sample rankings. This repository currently contains the project overview and walkthrough. The source release is in preparation.

## Workspace roadmap

- **Personal Chiefs** can call skills, use existing agents, or create specialists for a new task.
- **Team channels** let people mention shared agents or a teammate’s Chief while keeping private conversations private.
- **Parallel execution** will use the Swarm Infrastructure SDK to let agents delegate independent tasks to subagents. Each run shows which agents and skills contributed.
- **Agent catalog** groups agents under My Created, Shared with Me, and Browse. Users can approve, edit, or dismiss suggestions.
- **Company context** comes from an optional [Hyperspell](https://hyperspell.com) plugin that respects each user’s access permissions.
- **Workspace editing** lets people request changes in plain English, like “Add a panel for launches awaiting approval and let me assign reviewers from it.”

## Discover workflows on day one

With explicit opt-in, users will be able to select ChatGPT or Claude exports and sent emails for analysis. Embeddings and clustering will group similar tasks. The key question is whether the work actually recurs. Three revisions of one email count as one task. Three weekly reports may justify an agent. Users will see the examples behind each suggestion before deciding.

## First public release

- [x] Connect a language model and persist work across sessions.
- [x] Test permissions across users and delegated agents.
- [x] Ship a resettable demo with a fictional team, no signup, and no personal data.
- [ ] Publish the source and a self-hosting guide.

Workflow discovery was inspired by [Xirui Huang’s work on workflow discovery](https://www.xiruihuang.com/writing/conversations#project-two-workflow-mining-via-embedding-clustering). This is an independent project.
