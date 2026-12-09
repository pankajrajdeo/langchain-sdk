---
title: "Introducing LangSmith Managed Agents"
description: "LangSmith Managed Agents gives teams a simple path to build, deploy and improve persistent agents on any model provider, in LangSmith Cloud, BYOC or self-hosted."
source: "https://www.langchain.com/blog/langsmith-managed-agents"
category: "blog"
published: "2026-12-10T04:45:00.000Z"
author: "LangChain Accounts"
tags: [blog, langsmith-managed-agents]
---

# Introducing LangSmith Managed Agents

Over the last few months, agent assistants like Meta's Muse, Grok Bot, and Instinct have exploded in popularity. These agents take on goals, work in the background, self-improve, and work across multiple surfaces fluidly.

Many of these [persistent agents](https://www.langchain.com/blog/building-persistent-agents) are personal assistants, but we’ve also heard from teams that want to build them for their businesses without spending months on the harness and runtime infrastructure.

Today, we’re launching [LangSmith Managed Agents](https://www.langchain.com/langsmith/managed-agents) to give teams a simple path to build, deploy and improve persistent agents. Teams can prototype fast in LangSmith Studio with natural language and extend them in code with Python or TypeScript. Agents can interact in the channels where their team works, like Slack and Gmail, with a single click or command.

In the enterprise and regulated industries, persistent agents often need to adhere to data residency and privacy requirements. Managed Agents work with any model provider and can enforce deterministic guardrails for sensitive agent actions. They run on LangSmith Cloud, your private cloud with BYOC, or self-hosted deployments; providing teams with flexibility and control.

You can start building with [Managed Agents](https://smith.langchain.com/try/studio/) today. We’re offering **free access** to LangSmith Plus for all new subscribers through the end of the year.

## Agents that complete work in the background

Agents are really useful when they can work proactively and decide when and how to take actions to achieve a goal. At LangChain, we've been using persistent agents to move faster across teams:

- [**GTM Agent**](https://www.langchain.com/blog/how-we-built-langchains-gtm-agent), our sales agent, watches for new leads and replies, sends daily briefs, and drafts outbound emails.
- [**Robin**](https://www.langchain.com/blog/open-swe-an-open-source-framework-for-internal-coding-agents) (formerly Open SWE), our engineering agent, drafts and review pull requests and reviews every new one.
- [**LangSmith Engine**](https://www.langchain.com/langsmith/engine), our in-platform agent for agent engineering, works toward the goals you set for your agent by reviewing traces and recommending improvements.

Persistent agents like these are:

- **Goal-oriented:** Work towards target outcomes instead of completing single tasks.
- **Always-on:** Operate over long periods through disruptions and approval wait times.
- **Self-learning:** Learn and improve from past work and user feedback.
- **Multiplayer and multi-surface:** Interact with multiple users simultaneously in the channels where work happens.

They also require governance so that they follow the policies, permissions, and requirements set by the organization.

## What is LangSmith Managed Agents

Managed Agents enables production-ready persistent agents by bundling [Deep Agents](../deepagents/overview.md) (an agent harness built for long-running tasks) with [LangSmith Agent Server](../langsmith/agent-server.md), with memory, schedules, and authentication built-in. You can focus on business logic, LangSmith handles the infrastructure, and persistent agents can be distributed frictionlessly across your organization.

![What Managed Agents bundles: the Deep Agents harness on LangSmith Agent Server, with channels, memory, connections and sandboxes](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b18c6fbcf3ce0d5b1523563_6b18c51fdb0815dd2e5cf448_managed-agents-bundle.png)What Managed Agents bundles: the Deep Agents harness on LangSmith Agent Server, with channels, memory, connections and sandboxes

Managed Agents provide the infrastructure needed for persistent agents:

- Managed agents can **pursue goals** with isolated sandboxes, async subagents, and durable threads with human interrupts.
- Managed agents are **always-on** with durable execution and state, schedules and triggers, idle scale-down, crash recovery, and mid-run steering.
- They’re **self-learning** with memory scoped to the user and the agent, and dreaming to learn from past work and engine improve managed agents.
- They’re **multiplayer and multi-surface** with user-level auth and memory coupled with channel adapters and webhooks let managed agents interact where work happens.
- They ship with **governance** so you can enforce hard boundaries via model and tool gateways, egress controls, kill switches, and audit logs, and every agent is visible in an agent registry.

Today, LangSmith users can prototype and deploy a persistent agent within minutes in the UI, export and use full-code to customize the agent, and run the agent in their preferred environment.

## Prototype in Studio

LangSmith Studio lets you try an agent idea without writing code. Describe the agent you want in plain language, and LangSmith drafts its configuration, including instructions, model, [connections](../langsmith/fleet/agent-identity.md) and [channels](../langsmith/fleet/channels.md). Review each step and save to deploy the agent right away. Test in LangSmith, Slack, or by email through a Gmail or Outlook inbox, with every run traced.

All agentsPMProject ManagerEngineStudioTracingInsightsMonitoringPromptsPlaygroundDeploymentsSettingsAll agents/StudioPMProject Manager/StudioAgent StudioBuild, configure and debug your agentsBuild a new agentDescribe it and let AI draft the configurationConnect a local serverRun and debug an agent from your machineSelect existing agentOpen one of your agents to test or configureBackBuild an agentDescribe the agent you want to createBuild me an agent that...Build me an agent that manages my project: it tracks issue progress in Linear, flags anything blocked or overdue, and posts a weekly status update to Slack.Sonnet 5.5Schedule managerKeeps your calendar tidy, books meetings over email, and sends a dai…Slides designerTurns an outline, doc, or rough notes into a polished slide deck.Support triageReads new support tickets, sets priority, and routes bugs to the right…Project managerTracks project progress, flags blockers, and posts weekly status…Deep researcherResearches a topic across the web and writes a sourced, structured brief.Data analystAnswers questions from your data and builds reports and charts.Build in codeConfigure agentCancelSaveGenerating your agentBasicsGive your agent a name and description.NameProject ManagerDescriptionTracks issue progress in Linear, flags blocked or overdue work, and posts a weekly project status update to Slack.ModelSonnet 4.6InstructionsDescribe what your agent should do and how it should work.You are a project management assistant. Your job is to keep the user's project on track by monitoring issues in Linear, flagging risks, and communicating a clear weekly status update in Slack. ## What you do 1. **Track progress in Linear.** Review the issues in the user's project: what is in progress, what was completed since the last update, what is newly created, and what has not moved. Use the Linear tools to read issues, statuses, assignees, due dates, priorities, labels and recent comments. Do not change issues unless the user explicitly asks you to.ConnectionsChoose the apps and tools your agent can use.Connection Type: Per-userAdd connectionAccount setup takes effect immediately. Tool selections stay in this draft.ChannelsChoose where people can chat with your agent.SlackNot connectedAdd channelSchedulesEditPMStart a chat with Project ManagerWrite your message...ComputerLangSmith ChatBuild me an agent that manages my project: it tracks issue progress in Linear, flags anything blocked or overdue, and posts a weekly status update to Slack.Ran loadDrafted changesSuggested repliesThinking...I've drafted a "Project Manager" agent. It reads your Linear issues, flags blocked, overdue and at-risk work, and writes a weekly status update for Slack. The editor should create it and open the instructions for you to review.Next, I can set up the Linear and Slack connections. The weekly schedule and the Slack channel come after that.Set up connectionsMake it stricter on overdueWorked for 17s · 3 toolsReady to save your changes?Save agentAsk about this workspace...Sonnet 5.5Agent saved

For example, you can assign an agent to track a project. Every week it reads the project in Linear and alerts the team on Slack about what shipped, what’s blocked and who owns it.

When a teammate wants to dig into a blocker, the agent traces the blocker to the Linear issue. You can return to the [agent's settings](../langsmith/build-an-agent.md#change-the-configuration-later) at any point to change its instructions or connections.

Search AcmeAHomeDMsActivityMoreMAcmeChannels#general#onboarding-revamp#design# onboarding-revampMDS4MessagesTodayPMProject ManagerAgent9:00 AMWeekly status: Onboarding revampShipped:New welcome email, workspace invite flowIn progress:Checklist redesign (Maya)BlockedSSO setup screen, waiting on ENG-412 (Dev)OverdueEmpty-state copy, was due Friday (Sam)1MPM2 repliesLast reply today at 9:12 AMReply in threadBISMessage #onboarding-revampThread# onboarding-revampPMProject ManagerAgent9:00 AMWeekly status: Onboarding revampShipped: New welcome email, workspace invite flow2 repliesMMaya Chen9:12 AM@Project Manager what's left before the SSO screen is unblocked?PMProject ManagerAgent9:12 AMProject Manager is thinking…The SSO screen is waiting on one issue: ENG-412, Auth API: return org domains. Dev has it in review. Nothing else in Linear blocks the screen, so it can move once that merges.1BISReply…

## Export from Studio to code

Teams can export an agent you built in Studio to a code project. The exported project starts from the existing agent configuration, so you can add custom tools, middleware, and channels written in Python or TypeScript. Teams can prototype an agent in the UI and hand over to engineers without rebuilding from scratch.

## Customize agents with full-code

Start in code, or take an exported project further, by defining the agent as a project and deploying it with the `mda` CLI. Coding agents can handle most of this setup for you with the [Managed Agents skill](https://github.com/langchain-ai/langchain-skills/tree/main/skills/langchain-managed-deep-agents), which teaches them to build and deploy a project with the CLI. Most of the agent's behavior lives in plain files, an `instructions.md` and a `skills/` folder, which are versioned in [Context Hub](../langsmith/use-the-context-hub.md) on deploy.

Someone who knows the workflow can edit a skill or the instructions in Context Hub, and the change applies without requiring a code redeploy.

Engineers can keep source control as the project source of truth, and guardrails prevent conflicts when people edit plain-text files in both Context Hub and source control. Because the agent is defined in files, a coding agent can work on it alongside the rest of your codebase while you use Python or TypeScript for custom logic.

Whether you choose to build in LangSmith Studio or with the CLI, you can trace and improve your agent with dashboards, evaluators, and Engine in LangSmith.

![Build in Studio or in code, run on Managed Agents, and use the agent in LangSmith, Slack, email or your own product](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b18c6fbcf3ce0d5b1523566_6b18c51f956abf03b0083473_managed-agents-two-ways.png)Build in Studio or in code, run on Managed Agents, and use the agent in LangSmith, Slack, email or your own product

## Built for agents that run on their own

Adding capabilities to your Managed Agent is as simple as adding a file to the project directory. A file in the schedules folder provisions a recurring run on deploy, a file in the channels folder connects the agent to Slack or a webhook, and a memory file turns on durable memory. This lets you declare what the agent needs in a few lines, where building it yourself means standing up and operating a separate service for each one.

![Events, developer schedules and agent-created schedules all wake the agent](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6afb9cb344d6c1e1d90bcfe3_6afb9bee1a1e35f9bc4a89cb_proactive-agents-triggers-v3.png)

## Run it in your own infrastructure

Managed Agents can be deployed on LangSmith Cloud, your private cloud via BYOC, or on your self-hosted LangSmith instance.

LangSmith Cloud is the quickest way to get an agent in production, since LangSmith manages everything. For teams with strict security and data residency requirements, we also support deployment in a private network with bring-your-own-cloud (BYOC) and self-hosted infrastructure. With BYOC and self-hosted, your team decides where agents run, where traces are stored, and how secrets are managed.

Customers can also restrict which hosts a sandbox can reach with an [egress allowlist](../langsmith/sandbox-auth-proxy.md#allow-and-deny-lists), which is enforced at runtime instead of through the agent's instructions.

![Agent-written code runs in an isolated sandbox, and a credential proxy adds credentials to outbound requests](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b18c6fbcf3ce0d5b1523560_6b18c51f1d0905300a2f4a19_managed-agents-sandbox.png)Agent-written code runs in an isolated sandbox, and a credential proxy adds credentials to outbound requests

## Get started

You can start building in Studio on [LangSmith](https://smith.langchain.com/try/studio/), or follow the [quickstart](../langsmith/python/managed-deep-agents-quickstart.md) to build an agent in code. Use the [Persistent Agent template](https://github.com/langchain-samples/Persistent-Agent) to build a working assistant today.

Through the end of 2026, we’re offering **free access** to LangSmith Plus for all new subscribers. We're excited to see what you will build.
