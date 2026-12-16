---
title: "Advancing scientific discovery with Deep Agents, LangSmith and open-weight models"
description: "Deep Agents running Kimi K3 and GLM-5.3 designed protein binders for five disease targets, often matching frontier closed models on the small targets."
source: "https://www.langchain.com/blog/scientific-discovery-deep-agents-langsmith-open-weight-models"
category: "blog"
published: "2026-12-15T21:00:00.000Z"
author: "LangChain Accounts"
tags: [blog, scientific-discovery-deep-agents-langsmith-open-weight-models]
---

# Advancing scientific discovery with Deep Agents, LangSmith and open-weight models

Protein minibinders are biomolecules engineered to stick to a target protein to capture it or change its function. They have important applications in biotechnology, such as antibiotics, antivenoms, sensors to detect biomarkers in patient samples, and, potentially, treatments for cancer.

Designing and testing them is traditionally a difficult process of trial and error taking months of work by specialists and costing hundreds of thousands of dollars, which has led researchers to start experimenting with using LLM agents to coordinate campaigns to produce them.

Recently, Anthropic published [a study](https://www.anthropic.com/research/Claude-accelerates-protein-design) demonstrating that a swarm of Claude agents armed with tens of thousands of hours of GPU compute to run protein design models could successfully design binders that attached to their targets with high affinity in lab. [A follow-up](https://www.anthropic.com/research/claude-uplifts-biomolecular-modeling) showed that, when the design models were optimized, Claude could achieve a similar ipSAE score—a computational metric that suggests that a protein may successfully bind—after just 24 hours on an NVIDIA H100 GPU.

To further our mission of letting organizations [own their own intelligence](https://www.langchain.com/blog/own-your-intelligence), we tested whether our open-source [Deep Agents](../deepagents/overview.md) harness running open-weight models could also design promising binders.

## Long-horizon autonomous agents

We recently wrote about [*persistent agents*](https://www.langchain.com/blog/building-persistent-agents) that act as long-lived assistants, waking whenever they are called upon to perform a task and selectively remembering important information to improve over time. A related, but distinct class of agents are *long-horizon autonomous agents, *which work over long stretches with little to no human intervention to accomplish a specific goal, often in scientific research. Such agents have recently made headlines for discoveries in [math](https://openai.com/index/navier-stokes-solution/), [astronomy](https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data), and [cellular biology](https://www.anthropic.com/research/claude-discovers-novel-enzyme-system).

Building them presents unique challenges. Long-horizon agents fill their context window many times, requiring their inputs to be repeatedly summarized without losing critical information. The agents must be able to retain input data, intermediate results, scripts, and notes in a read-write filesystem. Agent-written code must be executed in a safely sandboxed environment. The agent’s state must be recoverable and ready to be resumed if an infrastructure failure occurs. Deep Agents, LangChain’s open-source agent harness, and [LangGraph](https://www.langchain.com/langgraph), the agent runtime it’s built on, provided us with all of these capabilities right out of the box.

![AWS architecture: a Deep Agents controller on EC2 calls open-weight models on Amazon Bedrock and submits jobs to a GPU host with a sandbox, with traces sent to LangSmith](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b21a8a5f7ce8c81a81950d1_fig_.webp)

We created a research platform architected on Amazon Web Services (AWS) infrastructure for our binder design campaigns. The Deep Agents-based controller ran on a CPU-only EC2 instance, making calls to the open-weight LLMs Kimi K3 and GLM-5.3 on [Amazon Bedrock](https://aws.amazon.com/bedrock/). A separate instance hosted an H100 GPU that the agent could submit compute jobs to, as well as a filesystem and sandbox where it could execute code.

Even with a modern agent harness, failures inevitably occur during the agent’s run, both from mistakes made by the model and from mis-configurations of the environment by the builder. Identifying these manually can be a viable option with agents that run for just a few turns; for long-horizon agents, which often run for thousands, it is a non-starter.

We traced our agent using [LangSmith](https://www.langchain.com/langsmith-platform), LangChain’s platform for agent observability, evaluation, deployment, and governance. As we tested the scientific agent, we used coding agents to regularly check in on its runs through [LangSmith’s SDK](https://reference.langchain.com/python/langsmith), autonomously fixing infrastructure issues as they were observed, and recommending prompt and harness changes to improve future runs. As a result, we were able to identify and fix failures that occurred hundreds of turns into each run without the need to find them manually.

For our protein targets, we selected five that were previously evaluated by Anthropic and are highly relevant to human diseases.

- **Small, single-subunit proteins:** TREM2 and BHRF1
- **Large protein:** EGFR
- **Multimeric proteins (several identical subunits clustered together):** VEGF-A and TNF-α

Agents based on Kimi K3 and GLM-5.3 were each run against each target three times, for a total of 30 runs. Each agent was given 24 hours to design 30 binders for its assigned target.

## Results

![ipSAE for the small targets TREM2 and BHRF1: median and max scores for Kimi K3, GLM-5.3 and three Claude models, against the median of lab-confirmed binders](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b21a8a5f7ce8c81a81950ce_fig_.webp)

We found that, against the two small, single-subunit targets, the open models often performed as well as the frontier closed ones did in Anthropic’s study. Of the three Claude models, only Opus 5 consistently achieved higher ipSAE scores than Kimi and GLM, and often by a small margin.

![ipSAE for the large targets TNF-α, EGFR and VEGF-A: median and max scores for Kimi K3, GLM-5.3 and three Claude models, against the median of lab-confirmed binders](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b21a8a5f7ce8c81a81950d4_fig_.webp)

The more complex targets proved more challenging for the open models, where they underperformed Claude. However, the agents’ scores continued to improve throughout the 24 hours of the run, suggesting that open models may simply need more time to reach the same thresholds as frontier closed ones.

Since we used the same scoring method as another Anthropic project that tested its designs in a wet lab, we were able to compare our scores against actual successful protein binders. The median ipSAE scores of the designs produced by both open models were above those of the lab-confirmed ones for the simple targets and comparable for VEGF-A and the GLM-5.3 runs of EGFR. The only target where the open models’ designs’ median ipSAE was consistently below that of the lab-confirmed binders was TNF-α—the most complex of the targets, with three subunits.

It’s important to note that our designs have not been tested in a wet lab, and a high ipSAE score does not necessarily mean that a binder will actually be successful. However, the results hint that, for many targets, an agent running open-weight models and architected in Deep Agents—a fully open system—is capable of producing highly plausible candidates. By building these agents with open source tools and monitoring them through LangSmith, scientific companies seeking to build long-horizon research agents can own their own intelligence as they continue to add to the list of breakthroughs occurring each day through agentic AI.

*The full technical report from this study can be found *[*here*](https://info.langchain.com/guide/download/open-weight-agents-protein-binder-design)* and its code *[*here*](https://github.com/mcunningham1440/open-binder-design)*. An article with more detail on our AWS architecture can be found *[*here*](https://builder.aws.com/content/3Ml3cwNlOjuiiQ5pmE84jFCyeT9/open-source-protein-binder-design-with-langchain-deep-agents-and-langsmith)*.*

*Check out our *[*Deep Agents*](https://info.langchain.com/deep-agent)* harness and *[*LangSmith platform*](https://www.langchain.com/langsmith-platform)* to build, evaluate, deploy, and monitor long-running scientific agents like these.*
