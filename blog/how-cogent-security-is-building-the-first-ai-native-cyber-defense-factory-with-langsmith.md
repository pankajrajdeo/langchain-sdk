---
title: "How Cogent Security Is Building the First AI-Native Cyber Defense Factory with LangSmith"
description: "Cogent Security builds agents for enterprise cybersecurity. The platform consolidates vulnerabilities from across an organization's environment, prioritizes them, and deploys agents to remediate and..."
source: "https://www.langchain.com/blog/how-cogent-security-is-building-the-first-ai-native-cyber-defense-factory-with-langsmith"
category: "blog"
published: "2026-12-08T19:30:00.000Z"
author: "LangChain Accounts"
tags: [blog, how-cogent-security-is-building-the-first-ai-native-cyber-defense-factory-with-langsmith]
---

# How Cogent Security Is Building the First AI-Native Cyber Defense Factory with LangSmith

[Cogent Security](https://www.cogent.com/platform/cyber-defense-factory) builds agents for enterprise cybersecurity. The platform consolidates vulnerabilities from across an organization's environment, prioritizes them, and deploys agents to remediate and verify each fix, replacing a manual, multi-dashboard workflow with a single agentic interface. LangSmith sits at the center of how Cogent's AI platform team monitors, evaluates, and continuously improves those agents.

## Securing enterprise environments

Enterprise security teams deal with an overwhelming number of assets and vulnerabilities across a wide array of tools. A laptop, an on-prem server, an EC2 instance running in AWS are each recorded differently in a security scanner, with its own query language and data model sitting in a backlog of tickets that do not get addressed for months. Historically, this was okay. Teams had time to sift through vulnerabilities and leave exposures unpatched for years.

However, the rapid advancement of LLMs on coding tasks has compressed what used to take a threat actor years to exploit to a handful of minutes. Cogent is building [a platform](https://www.cogent.com/blog/introducing-defenseos-the-operating-system-that-runs-your-cyber-defense-factory) to level the playing field so defenders can respond at this new unprecedented speed.

## Observability as an agent development pre-requisite

Before shipping any agents to production, Cogent needed to test and validate that agents could reliably solve customer problems. Their first observability vendor lacked the feature set and experience they required, so they selected LangChain for its technical platform and team.

[Cogent Research](https://www.cogent.com/ai/cogent-research) regularly meets with LangChain engineers and researchers to discuss architecture and share early learnings building on the frontier. *"When we're building out new applications where there might be some similarities to what LangChain is doing, team members I've never even met before are willing to hop on a call to talk through the research and the approach I'm considering,"* said Larsen Weigle, Technical Staff Member on Cogent’s AI platform team. And that co-development goes both ways. *"When [LangSmith’s in-platform agent] Engine was first coming out, and we’d share feedback, it would be in the product the next week."*

![](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b1791e304a82b1bc01e7c33_cogent-agent-stack_2x.png)

While the team considered building their own observability platform, they decided that a homegrown solution was an opportunity cost that didn’t make sense. *“For the scale and volume of traces that we're dealing with, LangSmith is a great platform. And there are better places for our engineering team to put our energy than to build something out," *explained Larsen. Much of Cogent’s agent activity happens before a user asks a question. Its background [supply-side agents](https://www.cogent.com/blog/agents-that-only-watch-building-the-supply-side-of-context) continuously build and maintain the context that downstream security agents depend on. In a single week these agents produce more than 50,000 traces, encompassing 1.1 million model calls and 1.35 million tool calls. LangSmith observability makes that work inspectable for both humans and coding agents.

## Cogent General Agent: one interface for the entire security workflow

Cogent’s General Agent provides a conversational interface to the platform, built on Cogent’s internally developed [agent SDK and harness](https://www.cogent.com/blog/own-the-loop-integrate-the-ecosystem-why-we-built-a-custom-harness). Practitioners can investigate findings across integrated data sources, generate reports including annotated PDFs, and initiate actions such as creating remediation tickets or filing risk exceptions.

Users can investigate an issue through conversation, inspect the results in a platform view, and return to the agent to organize follow-up work. The design goal is capability parity, so that operations available through the UI are also accessible through the General Agent.

Automations let users turn these interactions into ongoing workflows and agent loops. Through the agent, users can configure workflows that run on a schedule, respond to events within Cogent, or accept external triggers through webhooks. More recently, Cogent added long-running agents that work toward an objective over time, such as [managing a campaign](https://www.cogent.com/blog/what%E2%80%99s-new-in-cogent-october-2026) to eliminate a specific vulnerability type from an environment.

## The Cogent Context Engine: building a staff security engineer

Another set of agents pushes the technical frontier of existing security platforms. The team is working on [Cogent’s Context Engine](https://www.cogent.com/blog/pre-training-and-post-training-agents), a continuously running swarm of background agents that builds and maintains a consolidated, structured understanding of a customer's entire security environment.

Rather than relying solely on large batch ETL pipelines to ingest raw data, Cogent Context Engine deploys an agent swarm against live integrations (CrowdStrike, Qualys, Jira, GitHub, Notion, and others) to synthesize the environment, representing its built understanding as an LLM wiki and graph database. The goal is to replicate the contextual knowledge of a staff-level, tenured security engineer and keep it continuously updated, without prompting.

This context layer feeds specialized downstream use cases like [attack path analysis](https://www.cogent.com/blog/what-does-it-take-to-prove-an-attack-path). Given the graph of assets, vulnerabilities, and their relationships, the attack path agent asks* how could an AI-powered attacker chain these together to do real damage? Exfiltrate sensitive data? Take down a business-critical service? *The scope spans cloud infrastructure, on-prem assets, and individual user devices simultaneously—a level of cross-environment analysis that most existing tools don't cover.

## An eval loop that runs from local sandbox to production

Cogent runs a layered evaluation process reflecting the team's foundational belief that *you should only add complexity you can measure.*

![](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b17920b3eea8975e3708e71_cogent-eval-loop_2x.png)

**Offline pre-release evals**: For the General Agent, Cogent maintains a set of 50 to 60 input queries, run against staging data in a local sandbox. The eval harness uses a cross-provider judge model, samples each question multiple times, and produces an aggregated report. The judge evaluates the execution trace, including tool usage, alongside the final response, helping distinguish a consistently reliable agent from one that occasionally gets the right answer. Any pull request that changes a system prompt must include this eval report. Larsen describes these as *“agent unit tests” *that get updated over time. When a new failure mode surfaces in production, corresponding queries are added to the set to catch it in future runs.

‍

**Production batch grader**: A grader runs hourly against production sessions and sends an aggregated performance summary to the AI platform team’s private Slack channel, scoring against four criteria. 1) hallucination, 2) groundedness, 3) tool handling, and 4) security. This helps the team monitor for anomalies, such as a sudden spike in hallucinations or an unusual shift in output quality. Additional offline batch evaluations assess generated work items for qualities such as remediation specificity and supporting source quality.

‍

**The hill-climbing update loop**: Before rolling out a major update (a new model, a significant change to agent skills, a system prompt reduction), Cogent runs the eval suite and uses a coding agent with an internal evaluation-review skill to investigate the results. The skill groups recurring failures, retrieves the corresponding traces through the LangSmith CLI, and proposes targeted updates based on what actually happened during execution. Engineers review the changes, and the cycle repeats until quality stabilizes, at which point the new version gets limited rollout before going to all customers.

## LangSmith Engine helps find and resolve issues for background agents

Long-running agents running multiple times a day are hard to evaluate manually, and prebuilt evals can’t catch every edge case. [LangSmith Engine](https://www.langchain.com/langsmith/engine)—LangSmith’s in-platform agent that proactively finds and fixes agent issues—samples traces from Cogent agents and identifies failure modes that the team’s evals haven't caught yet.

For customer-facing chat sessions, LangSmith Engine also runs on a subset of traces to surface issues the production grader might miss. For example, Engine caught a tool-discovery edge case where incomplete search results led an agent to conclude that a supported capability was unavailable.

In another case, the agent was burning tokens trying to infer what went wrong from sparse error message descriptions. LangSmith Engine identified the error message descriptions as the problem and helped develop a fix. *“These models are increasingly capable, and when an agent struggles, there’s often something we can improve in the tools, context, or feedback we give it,”* said Larsen. *“LangSmith Engine helps us pinpoint those opportunities and get more out of the models we’re already using.”*

During the first week the team implemented Engine, it independently flagged 3 production issues engineers had also identified, including the tool-discovery issue. The match helped validate the relevance of Engine’s findings.

LangSmith Engine also helps identify opportunities to improve the efficiency of background agents. In one 48-hour sample, it flagged repeated tool-argument mismatches in 99 of 494 traces. Agents often recovered, but the retries consumed additional tokens and added latency. Surfacing these patterns gives the team concrete targets for improving tool interfaces and reducing unnecessary work across recurring runs. Each time Engine catches something new, the fix flows into both the product and the agent unit test suite.

## LangSmith traces as debugging context for coding agents

Cogent’s anonymized LangSmith traces are linked to Sentry traces. When something breaks in production, AI platform engineers can bring that full linked context directly into their preferred coding agent (Claude, Devin, Codex) and investigate the problem with detailed runtime information.* “LangSmith is embedded in our internal developer tooling, so engineers naturally come across it whenever they're working on agent features,” *explained Larsen. The LangSmith CLI enables engineers to analyze patterns across thousands of executions, then inspect individual traces to understand what went wrong.

![](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b17922e87f24984394ea07a_cogent-coding-agent-context_2x.png)

Recently, an underlying library upgrade caused a latency regression reported by General Agent users. An AI platform engineer used a coding agent with the LangSmith CLI to analyze ~ 6,000 agent traces encompassing 90,000 model calls across two weeks. By comparing execution patterns and cross-referencing failures with pull requests, Sentry alerts, and Grafana logs, the engineer pinpointed the library upgrade responsible. A subtle change in timeout behavior caused connections to close prematurely while agents continued waiting for a tool result. The team shipped a compatibility fix to restore the intended behavior and added regression tests to prevent recurrence.

‍

## Post-training OSS base models with LangSmith

Cogent also uses LangSmith in its applied AI research, including post-training models for security investigation and remediation. Its [VR-1 model](https://www.cogent.com/blog/how-we-built-and-benchmarked-vr-1-our-frontier-cyber-reasoning-model) investigates controlled enterprise environments, combining evidence across cloud infrastructure, identity systems, application code, and operational context to discover and execute attack paths. Tasks have explicit objectives and execution-based verification, so success depends on completing the objective in the environment. More recently, [VR-1.1](https://www.cogent.com/blog/vr-1.1-on-livecvebench-remediating-real-vulnerabilities) extends this work to vulnerability remediation, with a workflow that reproduces flaws, develops patches, reviews them for bypasses, and checks that normal functionality still works.

The team uses LangSmith to inspect agent trajectories across training iterations and understand how behavior changes with model updates, prompts, and tooling configurations. Aggregate evaluation scores show whether performance improved; traces help explain why. Researchers can follow tool calls and their results, examine how an agent responds to failed attempts, and identify where an investigation stalls or loses useful context. This adds visibility into agent execution alongside the metrics produced by the training and evaluation harnesses.

LangSmith also supported behavioral analysis in Cogent’s[PHP2Shell research](https://www.cogent.com/blog/can-frontier-agents-turn-a-php2shell-report-into-a-poc-an-exploit-and-a-repair), which tested whether agents could turn a vulnerability report and source code into a proof of concept, an exploit, a mitigation, and a repair. Traces helped researchers follow each agent’s investigation, inspect its use of tools, and understand how it adapted as new evidence emerged.

## What's next: scaling observability alongside the product

As Cogent scales its background agent infrastructure, the volume of long-running traces will grow beyond what any team can review manually. LangSmith Engine becomes the practical answer to help triage at scale.

LangSmith traces will also become increasingly important for unit economics. Cogent already routes nearly all inference calls through LangSmith (excluding high-volume batch jobs) to attribute LLM costs by agent and by customer profile—essential for understanding the economics of agentic features in the platform.

‍
