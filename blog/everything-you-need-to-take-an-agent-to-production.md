---
title: "Everything you need to take an agent to production"
description: "A pre-build checklist for serving agents in production, with seven design questions and the infrastructure each one calls for."
source: "https://www.langchain.com/blog/everything-you-need-to-take-an-agent-to-production"
category: "blog"
published: "2026-12-23T17:00:00.000Z"
author: "LangChain Accounts"
tags: [blog, everything-you-need-to-take-an-agent-to-production]
---

# Everything you need to take an agent to production

Building a capable [persistent agent](https://www.langchain.com/blog/building-persistent-agents) that runs on a local machine has become dramatically simpler over the past few years. With more advanced coding agents and [harnesses](https://www.langchain.com/blog/the-anatomy-of-an-agent-harness), developers can build workable prototypes quicker than ever before. Deploying agents has also become more streamlined, sometimes taking [a single command](../langsmith/python/managed-agents-deploy.md#deploy-to-langsmith).

What remains challenging is **serving** the agent: keeping it working for the users who depend on it, at all times, under real (sometimes unpredictable) conditions. A production agent might have to handle situations such as:

- A user’s agent run takes 20 minutes, but the server restarts halfway through the task
- A user sends a second message while the agent is still working on the first
- Two users ask the agent for something at the same moment
- The agent pauses for a user’s approval that doesn’t come until Monday, and shouldn’t tie up a server all weekend waiting for it
- The agent needs a user’s credentials to reach a third-party service, without storing them anywhere a bug or a malicious prompt could expose them

The best time to design around situations like these is before you build. This post is a pre-build checklist. It poses seven questions to answer before you design and deploy an agent and the design decisions that follow.

LangChain built [LangSmith Managed Agents](../langsmith/python/managed-agents-overview.md) so teams don’t have to answer all these questions from scratch. Its runtime, Agent Server, handles the serving infrastructure this post describes, so you can focus on what your agent actually does. You can try LangSmith Agent Server for free with a LangSmith Plus account through December 31, 2026. Already have a free developer account? You can upgrade to Plus at no cost too. [Start with LangSmith Plus](http://smith.langchain.com) and deploy your first agent today.

## Why production agents are harder to serve

Persistent agents in production share several traits that make serving them demanding:

- **Long-running.** A single run can take minutes or hours of reading, reasoning, and calling tools.
- **Stateful.** Conversations are tracked, and agents must remember what they learned.
- **Multi-user.** Multiple people can communicate with the agent, often at the same time, while their context and tool calls remain separate.
- **Act on live systems.** They send messages, access external services, run code, and use real credentials.

![A production agent linked to five traits: runs for hours, remembers state, serves many people, acts on real systems, and never runs the same way twice](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b2bf9f6febf7c268faf947e_6b2bf857a14f4a5519ae1f00_production-agent-fig1.png)

## Question #1: How will people and systems reach your agent?

Useful agents in production are multi-surface. They don’t just live in a single chat window; they live where people already work. Users may message the agent in Slack, other services call it through an API, alerts from monitoring tools trigger it automatically, and some work runs on a schedule. Each of these sources sends messages differently, and each expects replies in its own way. For instance, a Slack mention expects a reply in the same thread, while a scheduled run has no sender, so its results have to be sent somewhere else.

One solution is to put a small API server in front of the agent that every source goes through. Each source then needs its own **adapter** that translates between the source and the agent.

To send replies back to the sender, the server must also maintain bookkeeping records of where each conversation started, such as the Slack channel or a webhook’s callback address.

Design the agent so it is agnostic of where a message came from. It should receive the same simple input every time (what was said, who said it, and which conversation it’s part of) and return a reply, leaving the adapters to deal with the rest.

![Slack, webhooks and schedules reach the agent through adapters on one API server, which sends each reply back where it came from](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b2bf9f6febf7c268faf948a_6b2bf858ed7e84afa9c6e4b9_production-agent-fig2.png)

## Question #2: What happens when a run takes a long time or fails partway through?

As agents take on more complex work, a single run can take hours or even days. Agents that need a person’s approval stop partway through to wait for it, which adds even more time. While a user’s task is running, things keep changing behind the scenes: the agent’s servers restart, new versions get deployed, and machines fail. None of these changes should cost the user their work. Their task should pick up where it left off and finish.

Teams handle this by separating *receiving a message* from *doing the work*, so a long run never holds anything up. Key features for this include:

- **Background runs:** the server queues each message, with something like Redis or SQS, and replies right away. Separate processes, called workers, pick up those jobs and run the agent, and you add workers to handle more runs at once.
- **Saved progress:** the agent saves its progress to a database as it works, so if a worker crashes, another one picks up from the last save.
- **Pausing for approval:** when a run needs a person's approval, it saves its state and frees the worker. Once the approval comes in, the run goes back in the queue.

Because the work happens in the background, give each run an ID and have the agent emit progress events as it works, like “editing file” or “reading repo”. Store those events under the run’s ID, so a client that disconnects can reconnect and pick up where it left off.

Also design the agent’s steps so they are safe to repeat. A worker that crashes after sending an email but before saving its progress will resume from the last save and send that email again.

![Messages queue on an API server while background workers run the agent and save checkpoints](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b2bf9f6febf7c268faf948d_6b2bf858367ae157228d2757_production-agent-fig3.png)

## Question #3: What happens when many people use an agent at once?

An agent in production typically serves many users. That means two people might message the agent at the same moment, or someone might send a follow-up while the agent is still working on their first request. On top of that, the agent has its own background work, like scheduled reports and long-running tasks, and all of it competes for the same capacity as the people waiting for an answer.

Much of this is handled by the job queue, which holds incoming work until a worker is free to pick it up. But each of these interruptions needs its own rule:

- **One run per conversation:** separate conversations run in parallel. Inside a single conversation, only one run works at a time, because two runs would write to the same history and overwrite each other's progress.
- **A policy for follow-ups:** when a message arrives while a run is still going, the system either queues it, restarts the run with it, or rejects it.
- **Prioritize live users:** when demand outruns capacity, runs are tagged by priority so workers pick up people who are waiting before background jobs.

In defining your agent system, decide what “being interrupted” means for your agent. If a follow-up message should change what the agent is doing, the agent needs to be able to stop cleanly mid-task, including tool calls that were already in flight. If follow-ups can simply wait their turn, then the agent *can* be simpler, but consequently, users will wait longer.

![A job queue runs chats in parallel, applies a follow-up policy and puts waiting people first](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b2bf9f6febf7c268faf9484_6b2bf8583d5d2ac601542f4a_production-agent-fig4.png)

## Question #4: What should the agent remember, and for whom?

[Agent memory](https://www.langchain.com/blog/how-to-give-your-agent-memory) allows your agent to store important knowledge during a run and utilize that information to perform better on future ones. Within a conversation, an agent needs to understand what’s happened in the session so far. But across conversations, it needs what it has learned more generally, like how a team operates, what went wrong in the past, and what each user prefers. Memory manages all of this.

Memory usually comes in two flavors, each stored separately:

- **Short-term history** lives in a database, often the same one where the checkpoints are stored. When a new message arrives, the agent loads the conversation’s history from the database before it starts.
- **Long-term memory** holds what the agent learns across conversations. Depending on what is being stored, teams can use a regular database, a set of files the agent can read and edit, or a vector database that lets the agent semantically search past notes.

Over time, an agent’s memory fills with duplicates and outdated notes, so memory needs to be maintained. Many teams implement a scheduled cleanup job, called **[dreaming](../langsmith/python/managed-agents-dreaming.md)**, that merges, updates, and prunes it. And because memory can contain personal information, it needs a level of privacy on par with the rest of your data, including what must never be stored, such as passwords or customer records.

Long-term memory also needs a clear owner. Some knowledge applies to all users, while some preferences are personal. Keep separate layers of memory:

- **Agent memory** contains shared knowledge, like “the billing API times out on requests over 100 records.”
- **User memory** contains one person’s preferences, like “keep my summaries short.”

Storing each user’s memories under their user ID keeps one person’s preferences independent of others’.

![Short-term history and long-term memory, shared and per user, with a dreaming job that cleans duplicates](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b2bf9f6febf7c268faf9481_6b2bf858e8a7f081b24c07d4_production-agent-fig5.png)

## Question #5: Whose permissions does the agent use, and where do its credentials live?

An agent that takes actions, like sending emails, opening pull requests, or querying a database, needs credentials to do so. It also needs to know whose credentials to use: its own, or those of the person who asked. And it must never act with one person’s credentials on someone else’s behalf.

Handling this safely takes three things:

- **Verified identity:** before the agent acts, it checks who is asking. API requests are checked with API keys or sign-in tokens from a provider like Okta or Auth0. Slack messages are matched to an account in your system.
- **Acting as the user or as the agent:** some actions happen as the person, so they grant access once through OAuth, and your system stores and refreshes the token. Other actions, like reading a shared dashboard, run on the agent's own service account.
- **Credentials kept out of the agent:** a bug or a malicious instruction can make an agent leak a key it holds. Keys live in a secrets manager and get attached only when the agent calls the outside service, so the agent never sees them.

In practice, all three come together in a [tool gateway](https://www.langchain.com/blog/langsmith-tool-gateway): a proxy that sits between the agent and external services. The agent sends each tool call to the gateway, which determines who the request is for, pulls the appropriate credentials, and attaches them before forwarding the tool call.

![A tool gateway checks identity and attaches keys from a secrets store before tool calls reach external services](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b2bf9f6febf7c268faf947b_6b2bf85816ab16bfe1afb40e_production-agent-fig6.png)

## Question #6: What can the agent execute, and what must a human sign off on?

As agents become increasingly autonomous, they need guardrails beyond prompt instructions.

Enforceable limits come in layers:

- **Isolated code execution:** agents that write code run it in [sandboxes](../deepagents/sandboxes.md), containers or lightweight VMs kept apart from your servers, with network access and resources capped. A hosted sandbox service saves you from building one.
- **Approval for risky actions:** [human-in-the-loop](../deepagents/human-in-the-loop.md) on sensitive tools makes the agent wait for a person's approval before it acts.
- **Rules on every request:** [middleware](../langchain/middleware/overview.md) enforces policies around the agent in code, like redacting personal information before it reaches the model or capping model calls per request.

![Middleware around the agent, approval before sending email, and code running in a sandbox](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b2bf9f6febf7c268faf9490_6b2bf859db548fe06a44f4c6_production-agent-fig7.png)

## Question #7: How will you see what it did and improve it safely?

The power of agents comes from their nondeterminism, but this also means the same request can lead to different steps and yield a different answer. You can’t fully know how your agent will perform until real users interact with it.

This is why monitoring an agent looks different from monitoring traditional software. With traditional software, you can mostly predict what the code will do, so uptime, latency, and unit tests tell you most of what is needed. An agent can have good uptime and latency, but still give the wrong answer. When this happens, you need to see exactly what the agent did. And when you change a prompt or fix a tool, you need to know if the change made the agent better overall, not just in the case you fixed.

Teams handle this as a loop:

- **Trace every run.** A trace records each step of a run, including input, model and tool calls, outputs, how long each step took, and cost. Regular logs miss the reasoning between steps, so teams use tracing built for agents, with alerts for errors, slowdowns, and cost spikes.
- **Online evals on live runs.** Nobody can read every trace. Online evals score real conversations as they happen, using rules or a model as the grader. Together with user feedback, they show where the agent fails and how often.
- **Offline evals for fixes.** A fix can break something that used to work. Offline evals turn failed conversations into test cases that run against every change before it ships, and once it's live, tracing and online evals pick it up again.

Every other question in this post is a decision you make before launch. Tracing and evals are how you find out whether those decisions actually work. These should be set up before your first user arrives, not after your first incident.

![The improvement loop of tracing, online evals, offline evals and shipping a fix](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b2bf9f6febf7c268faf9487_6b2bf859c955e62860b9d909_production-agent-fig8.png)

## Use a Runtime

To recap, an agent in production needs:

- An API server with adapters for each source
- A job queue and workers
- Databases for checkpoints and memory
- A scheduler
- Sign-in flows and a tool gateway for credentials
- Sandboxes
- Tracing and evals

This adds up to a lot of infrastructure to build and maintain. Most teams would rather spend that time making their agent better than keeping its infrastructure running.

The alternative is to build on a runtime that handles serving for you. This is where [LangSmith Managed Agents](../langsmith/python/managed-agents-overview.md) comes in. Its runtime, [Agent Server](../langsmith/agent-server.md), runs agents on a durable task queue and saves checkpoints as the agent executes, so long runs survive restarts and clients can reconnect to a run in progress. It lets you choose how to handle messages that arrive mid-run, and it prioritizes live, waiting users over background work.

On top of that, Managed Agents adds Slack and webhook channels, schedules, shared and per-user memory, credentials stored outside the agent, per-conversation sandboxes, and tracing for every run, each declared in a few lines of code.

![Building serving infrastructure yourself compared with running the agent on the Managed Agents runtime](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b2bf9f6febf7c268faf9493_6b2bf859a4ff42e9b814731a_production-agent-fig9.png)

What sets Managed Agents apart is that you don’t give up control to get there. Agents run on the open-source [Deep Agents](../deepagents/overview.md) harness, so the code you write isn’t tied to our hosting. You can deploy to LangSmith Cloud, your own cloud account, or a self-hosted LangSmith instance, so teams with strict compliance requirements don’t have to build a runtime from scratch to meet them. Because it is part of LangSmith, every run is traced and can be evaluated in the same place you debug it.

The questions posed in this post are far easier to answer before you build than after. Your runtime decides how your agent is triggered, how it saves progress, and how it handles identity. It is much easier to write an agent for a runtime than it is to move one onto a runtime later.

LangSmith Plus is free through December 31, 2026, so you can [deploy your first agent](https://smith.langchain.com/) today. Want to go deeper on Managed Agents, Agent Server, and production agents? Check out LangChain Academy's course on [Building and Deploying Managed Agents](https://academy.langchain.com/courses/managed-agents).
