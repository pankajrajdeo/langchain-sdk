---
title: "How to build a company coding agent"
description: "A step-by-step guide to building a company coding agent with LangSmith Managed Agents that writes code in a sandbox and opens pull requests for human approval."
source: "https://www.langchain.com/blog/how-to-build-a-company-coding-agent"
category: "blog"
published: "2026-12-22T21:00:00.000Z"
author: "LangChain Accounts"
tags: [blog, how-to-build-a-company-coding-agent]
---

# How to build a company coding agent

- A company coding agent is shared by a whole team, which means deciding whose credentials it acts under and which of its actions need a person to approve them.
- LangSmith Managed Agents can be used to build and deploy a company coding agent, with each capability in its own project file, such as the sandbox the agent writes code in or the GitHub connection it uses to open pull requests.
- The finished company coding agent takes requests in Slack and also runs on a schedule, and LangSmith records every run as a trace the team can review.
