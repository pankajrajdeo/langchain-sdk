---
title: "langsmith/python"
description: "Index of 68 pages and 0 subdirectories under langsmith/python."
category: "index"
tags: [index, langsmith, python]
---

# langsmith/python

68 pages here.

## Files

- [Define a Managed Agent](managed-agents-agent-definition.md) - Configure the model and core capabilities of a managed agent.
- [Prompt Slack users with agent-owned interrupts](managed-agents-agent-owned-interrupts.md) - Post a Slack form from a LangSmith Managed Agents tool, pause the run, and resume it when the user submits the form.
- [Browser use](managed-agents-browser-use.md) - Configure browser sharing, website logins, and human handoff for a managed agent.
- [Managed Agents changelog](managed-agents-changelog.md) - Version updates to the LangSmith Managed Agents CLI and SDKs
- [Connect a Managed Agent to a custom channel over HTTP](managed-agents-channels-http.md) - Start LangSmith Managed Agents runs from any external service that can send a webhook, and return responses through your own transport.
- [Connect a Managed Agent to Slack](managed-agents-channels-slack.md) - Start LangSmith Managed Agents runs from Slack messages and send responses to Slack conversations.
- [Connect Managed Agents to channels](managed-agents-channels.md) - Connect LangSmith Managed Agents to external messaging services that can start runs and receive responses.
- [Managed Agents CLI reference](managed-agents-cli.md) - Reference for mda commands, project files, and deploy behavior.
- [Manage connections](managed-agents-connections.md) - Store API keys and OAuth grants so LangSmith Managed Agents can authenticate with external services at runtime.
- [Manage Context Hub for Managed Agents](managed-agents-context-hub.md) - Understand how LangSmith Managed Agents stores instructions, skills, and durable memory in LangSmith Context Hub.
- [Build a custom frontend for a Managed Agent](managed-agents-custom-frontend.md) - Call a LangSmith Managed Agents deployment from your own web or Python application with the LangChain frontend SDK and the LangGraph SDK.
- [Deploy a Managed Agent](managed-agents-deploy.md) - Test and deploy a LangSmith Managed Agent with the mda CLI.
- [Deploy the open-source design agent](managed-agents-design-agent.md) - Deploy Content Studio, an open-source design agent, to Slack as a LangSmith Managed Agents project.
- [Consolidate memory with dreaming](managed-agents-dreaming.md) - Capture conversation notes quickly in a buffer file and run a nightly schedule to consolidate them into durable user memory.
- [Evaluate Managed Agents](managed-agents-evals.md) - Develop Harbor evals for LangSmith Managed Agents with a coding agent and the langchain-eval-engineering skill.
- [Export a Studio agent](managed-agents-export-from-fleet.md) - Export a no-code Studio or Fleet agent to a Python or TypeScript LangSmith Managed Agents project.
- [Work toward a goal over time](managed-agents-goal-oriented.md) - Store multi-turn goals in user memory and enforce follow-through with a shared per-user heartbeat.
- [Run a per-user heartbeat](managed-agents-heartbeats.md) - Wake up on a regular cadence for each person to check on pending work and stay silent unless action is needed.
- [Add identity to Managed Agents](managed-agents-identity.md) - Authenticate callers to a LangSmith Managed Agents deployment with a LangSmith API key, Supabase, another JWT provider, or your own backend.
- [Add instructions to Managed Agents](managed-agents-instructions.md) - Define the system prompt for a managed agent in instructions.md.
- [Develop locally with LangSmith Studio](managed-agents-local-development.md) - Run and test a LangSmith Managed Agent locally with mda dev and LangSmith Studio.
- [Connect to MCP servers](managed-agents-mcp-connectors.md) - Add tools from remote MCP servers to a managed agent.
- [Connect MCP clients to a Managed Agent](managed-agents-mcp-endpoint.md) - Expose a deployed LangSmith Managed Agent as a tool to MCP clients such as Claude Code.
- [Add memory to Managed Agents](managed-agents-memory.md) - Opt in to durable agent, assistant, and user memory layers for a managed agent.
- [Add custom middleware to Managed Agents](managed-agents-middleware.md) - Add built-in or custom middleware to a managed agent.
- [Move from Deep Agents to Managed Agents](managed-agents-migrate.md) - Convert an agent built with create_deep_agent into a LangSmith Managed Agents project.
- [Managed Agents](managed-agents-overview.md) - Build agents in Studio or in code while LangSmith runs the harness and runtime.
- [Managed Agents patterns](managed-agents-patterns.md) - Build agents for common workflows with LangSmith Managed Agents patterns.
- [Persistent Agent template](managed-agents-persistent-agent.md) - An open-source, always-on, goal-oriented agent built on LangSmith Managed Agents with memory, browser use, playbooks, and background subagents.
- [Build adoptable playbooks](managed-agents-playbooks.md) - Turn shared skills into adoptable recurring workflows with per-user preferences, state, and schedules.
- [Managed Agents project structure](managed-agents-project-structure.md) - Understand the project layout for LangSmith Managed Agents.
- [Get started locally](managed-agents-quickstart.md) - Create and deploy your first managed agent with the mda CLI: a persistent agent that sends you a daily brief from your calendar and email.
- [Managed Agents runtime](managed-agents-runtime.md) - Read run context, the verified caller, the thread, and the sandbox from the native runtime types that agent factories, tools, and middleware receive.
- [Add a sandbox to Managed Agents](managed-agents-sandboxes.md) - Configure an isolated filesystem and shell for a managed agent.
- [Add schedules to Managed Agents](managed-agents-schedules.md) - Run LangSmith Managed Agents on a schedule so agents act without a user message, with static declarations or runtime tools.
- [Web search](managed-agents-search.md) - Add web search powered by Parallel to LangSmith Managed Agents without a separate account or API key.
- [Add skills to Managed Agents](managed-agents-skills.md) - Add reusable task-specific instructions to a managed agent.
- [Subagents](managed-agents-subagents.md) - Delegate work to subagents that run inline or in the background for a managed agent.
- [Coordinate work with a swarm](managed-agents-swarm.md) - Fan out parallel work with the built-in general-purpose async subagent, specialized workers, and conversation forks.
- [Add custom tools to Managed Agents](managed-agents-tools.md) - Define authored tools for managed agents projects.
- [Build a Slack watch agent](managed-agents-watch-mode.md) - Build a Slack agent that follows threads or channels, stays quiet by default, and manages thread-scoped check-ins.
- [Managed Agents](managed-agents.md) - Build agents in Studio or in code while LangSmith runs the harness and runtime.
- [Define a Managed Agent](managed-deep-agents-agent-definition.md) - Configure the model and core capabilities of a managed agent.
- [Prompt Slack users with agent-owned interrupts](managed-deep-agents-agent-owned-interrupts.md) - Post a Slack form from a LangSmith Managed Agents tool, pause the run, and resume it when the user submits the form.
- [Browser use](managed-deep-agents-browser-use.md) - Configure browser sharing, website logins, and human handoff for a managed agent.
- [Connect a Managed Agent to a custom channel over HTTP](managed-deep-agents-channels-http.md) - Start LangSmith Managed Agents runs from any external service that can send a webhook, and return responses through your own transport.
- [Connect a Managed Agent to Slack](managed-deep-agents-channels-slack.md) - Start LangSmith Managed Agents runs from Slack messages and send responses to Slack conversations.
- [Connect Managed Agents to channels](managed-deep-agents-channels.md) - Connect LangSmith Managed Agents to external messaging services that can start runs and receive responses.
- [Manage connections](managed-deep-agents-connections.md) - Store API keys and OAuth grants so LangSmith Managed Agents can authenticate with external services at runtime.
- [Manage Context Hub for Managed Agents](managed-deep-agents-context-hub.md) - Understand how LangSmith Managed Agents stores instructions, skills, and durable memory in LangSmith Context Hub.
- [Build a custom frontend for a Managed Agent](managed-deep-agents-custom-frontend.md) - Call a LangSmith Managed Agents deployment from your own web or Python application with the LangChain frontend SDK and the LangGraph SDK.
- [Consolidate memory with dreaming](managed-deep-agents-dreaming.md) - Capture conversation notes quickly in a buffer file and run a nightly schedule to consolidate them into durable user memory.
- [Evaluate Managed Agents](managed-deep-agents-evals.md) - Develop Harbor evals for LangSmith Managed Agents with a coding agent and the langchain-eval-engineering skill.
- [Add identity to Managed Agents](managed-deep-agents-identity.md) - Authenticate callers to a LangSmith Managed Agents deployment with a LangSmith API key, Supabase, another JWT provider, or your own backend.
- [Connect MCP clients to a Managed Agent](managed-deep-agents-mcp-endpoint.md) - Expose a deployed LangSmith Managed Agent as a tool to MCP clients such as Claude Code.
- [Add memory to Managed Agents](managed-deep-agents-memory.md) - Opt in to durable agent, assistant, and user memory layers for a managed agent.
- [Move from Deep Agents to Managed Agents](managed-deep-agents-migrate.md) - Convert an agent built with create_deep_agent into a LangSmith Managed Agents project.
- [Managed Agents](managed-deep-agents-overview.md) - Build agents in Studio or in code while LangSmith runs the harness and runtime.
- [Managed Agents project structure](managed-deep-agents-project-structure.md) - Understand the project layout for LangSmith Managed Agents.
- [Get started locally](managed-deep-agents-quickstart.md) - Create and deploy your first managed agent with the mda CLI: a persistent agent that sends you a daily brief from your calendar and email.
- [Managed Agents runtime](managed-deep-agents-runtime.md) - Read run context, the verified caller, the thread, and the sandbox from the native runtime types that agent factories, tools, and middleware receive.
- [Add a sandbox to Managed Agents](managed-deep-agents-sandboxes.md) - Configure an isolated filesystem and shell for a managed agent.
- [Add schedules to Managed Agents](managed-deep-agents-schedules.md) - Run LangSmith Managed Agents on a schedule so agents act without a user message, with static declarations or runtime tools.
- [Web search](managed-deep-agents-search.md) - Add web search powered by Parallel to LangSmith Managed Agents without a separate account or API key.
- [Subagents](managed-deep-agents-subagents.md) - Delegate work to subagents that run inline or in the background for a managed agent.
- [Add custom tools to Managed Agents](managed-deep-agents-tools.md) - Define authored tools for managed agents projects.
- [Build adoptable playbooks](managed-deep-agents-tutorial.md) - Turn shared skills into adoptable recurring workflows with per-user preferences, state, and schedules.
- [Managed Agents](managed-deep-agents.md) - Build agents in Studio or in code while LangSmith runs the harness and runtime.
