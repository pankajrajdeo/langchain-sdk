---
title: "raven-1: a model for evaluating agent trajectories"
description: "raven-1 evaluates agent trajectories spanning millions of tokens at 90% of Opus 5.5&#39;s accuracy for 450x less, and points to the evidence behind each answer."
source: "https://www.langchain.com/blog/raven-1-evaluating-agent-trajectories"
category: "blog"
published: "2026-12-16T16:49:00.000Z"
author: "LangChain Accounts"
tags: [blog, raven-1-evaluating-agent-trajectories]
---

# raven-1: a model for evaluating agent trajectories

- **Built for agent trajectories.** `raven-1` is a **Trajectory Model** that helps you understand how agents behave across entire threads.
- **`raven-1` pushes the Pareto frontier for evaluating agent trajectories.** It beats the latest decision models on accuracy at roughly equal price, and delivers 90% of Opus 5.5’s accuracy at 450x lower cost. It costs $0.00075 per request plus $0.0025 per million input tokens, with tokens beyond 200K billed at 20% of the standard rate.
- **Interpretable evaluations.** `raven-1` returns evidence spans that allow you to jump directly to the messages and tool calls that support an evaluation result.
- **Evaluate every trajectory.** `raven-1` makes continuous evaluation feasible across your entire production agent traffic.
