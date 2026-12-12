---
title: "What It Actually Takes to Build on the Second Frontier of Intelligence"
description: "How we used LangSmith to cut our agent’s costs by 42% without sacrificing quality."
source: "https://www.langchain.com/blog/second-frontier-of-intelligence"
category: "blog"
published: "2026-12-12T18:30:00.000Z"
author: "LangChain Accounts"
tags: [blog, second-frontier-of-intelligence]
---

# What It Actually Takes to Build on the Second Frontier of Intelligence

Last week, Satya Nadella wrote about [the two frontiers of intelligence](https://x.com/satyanadella/status/2129601701812592963). The first is about building intelligence. The second is about building *with* intelligence: “what we can achieve with it and at what cost.”

We spend pretty much all our time thinking about the latter.

In his post, Satya lays out a five-step framework for advancing what he calls the cost-to-outcome frontier. We largely agree with it. But one thing we think is underappreciated is how difficult it is to put that framework into practice.

We recently went through this exact exercise with Robin, our internal general-purpose agent. Using [LangSmith](https://www.langchain.com/langsmith-platform), we cut its average cost per thread by 42% without a measurable drop in quality.

In this post, we’ll walk through Satya’s framework, what each step looks like in practice, and what we learned building on the second frontier of intelligence.

## The frontiers of intelligence

The first frontier is about “[what intelligence is capable of at the limit](https://snscratchpad.com/posts/two-frontiers-of-intelligence/),” and a small group of researchers at a handful of labs is pushing it forward.

Most teams building with AI work on the second, which Satya calls “the frontier of economic utility, or the [cost-to-outcome frontier](https://snscratchpad.com/posts/two-frontiers-of-intelligence/).” Advancing it means matching “the right level of intelligence and effort to each task,” so each outcome costs only as much as it needs to. For many tasks, that is well short of a frontier model.

Satya points to a few ways teams are already moving beyond frontier LLMs for every task:

1. **Decision models.** Satya describes these as “highly optimized classifiers.” They take an input state and a list of questions, then choose from a fixed set of answers. They’re orders of magnitude faster and cheaper than LLMs, though their capabilities are narrower. We wrote about the [advent of decision models](https://www.langchain.com/blog/building-a-harness-with-jev) a few months ago.
2. **Model routing.** Each request goes to the cheapest model that can reliably complete it. Last week, Microsoft’s [GitHub Copilot Fusion](https://docs.github.com/en/copilot/concepts/models/copilot-fusion) made headlines for [leading the Artificial Analysis coding agent index](https://x.com/ArtificialAnlys/status/2128897423720202341) at a third of the cost per task of Claude Opus 5.5 in Claude Code.
3. **Fine-tuning.** Teams can train smaller, open-weight models on their own traces to approach frontier performance on specific tasks. Last week, we reported that our [fine-tuned model for Chat LangChain](https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces) scores close to GPT-6.1 Sol on our docs benchmark at 83% lower cost.

To advance your cost-to-outcome frontier, Satya lays out five steps:

1. Start with an outcome
2. Write evals based on business outcomes
3. Find the right intelligence for your outcome
4. Route by difficulty
5. Keep this loop running

Each step depends on infrastructure the list leaves out. You need production traces before you can define outcomes, evals that score those traces before you can compare models, and both before you can decide how to route.

## Applying the framework to Robin

Robin is our internal general-purpose agent. Anyone at LangChain can message it in Slack, in a 1-on-1 chat or a busy channel. It handles thousands of requests a day, covering everything from writing code and opening pull requests to deep research and writing reports.

When we first rolled out Robin in early November, most users by default sent every request to a frontier model like Claude Opus 5.5, or worse, Fable, no matter the task complexity. That made Robin a good candidate for **model routing**. We wanted to see whether a router learned from Robin’s own traces could cut cost without hurting task completion or the user experience.

We ran every step in [LangSmith](../langsmith/observability.md), our agent engineering platform for building, improving, and governing agents. Each of the next five sections includes Satya’s guidance for that step, how we applied it to Robin with LangSmith, and what we learned.

## Start with an outcome

![Satya Nadella's guidance: start with an outcome](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b1d8f728e65edaaf1bd3738_6b1d8ed437a6ac5b200ee1ce_satya-1-outcome.png)

An outcome is the result a user cares about, like a merged PR or a clear answer to a hard question. Start by spelling out the outcomes you want your agent to deliver, then work backwards from them.

Satya keeps coming back to real data: evals built from “actual runs and user feedback,” and models tested against [“your traces and evals.”](https://snscratchpad.com/posts/two-frontiers-of-intelligence/) Cursor [built its router’s dataset from live traffic](https://cursor.com/blog/how-cursor-router-works) for the same reason: it needed to reflect what developers actually do.

We did the same with Robin. Every run is captured as a [LangSmith trace](../langsmith/observability-quickstart.md), so we could study what people were asking it to do before we built evals to measure it. Because most users were already on frontier models, those traces were the high-value kind Satya describes. The requests break down across these task types:

![Robin's requests by task type](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b1d91c3ba700721d7627adc_6b1d9090bff2662377ee1f40_fig1-tasks.png)

Regardless of what people use Robin for, we want it to do two things: get the work done, and keep the effort it takes from the user to a minimum. Neither is easy to measure. For engineering tasks, PR merge rate is a good proxy for the first. A change that lands has been through multiple rounds of security review, end-to-end CI testing, and human approval, so a merge is a strong signal that Robin finished the task at hand.

Unfortunately, most of Robin’s other work has no signal that clean. Research reports and answers to questions never get merged, so there’s nothing to count. We needed a way to approximate outcomes across every task type, which brings us to evals.

![What we learned: start with an outcome](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b1d8f728e65edaaf1bd373b_6b1d8ed4db1c6b80c25163f4_ours-1-outcome.png)

## Write evals

![Satya Nadella's guidance: write evals](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b1d91c4ba700721d7627ae6_6b1d9141563e6961fef6cd2a_satya-2-evals.png)

We wrote online evals for Robin that read each thread’s trace and score two things: **task completion** and **user friction**. Scoring every human thread this way lets us measure outcomes across all of Robin’s work, making it possible to compare models and make improvements. Neither score needs users to leave explicit feedback. Both read the implicit feedback already in the thread, like whether a user had to ask again.

For **task completion**, one definition of “done” doesn’t fit every thread. We use [Jev](https://www.langchain.com/blog/building-a-harness-with-jev), a decision model, to answer a few yes/no questions against the conversation:

1. Did Robin make meaningful progress?
2. Did it finish what the user asked for?
3. Did Robin’s tool calls back up what it claimed to do?

From those answers, we score the thread as complete, partial, or failed.

![How task completion is scored](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b1d91c4ba700721d7627ae3_6b1d9092db1c6b80c251e090_fig2-completion.png)

**User friction** measures how much users had to correct Robin. Say an engineer asks Robin to find a timeout bug and open a PR. One model finds the cause, runs the tests, and opens the PR in one pass, while another gets there only after repeated reminders to run the tests. Both PRs merge, so user friction flags those corrections and signs of frustration to show the difference.

![Completion and friction for two models on the same request](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b1d91c4ba700721d7627ae0_6b1d9093945264aecdd06687_completion-friction.png)

Because Robin runs in both 1-on-1 chats and busy Slack channels, raw threads often include side conversations that have nothing to do with Robin. Using LangSmith’s [evaluators](../langsmith/advanced-code-evaluators.md), we strip out the noise so the judge only scores messages and tool outputs related to Robin’s work.

Once scored, LangSmith attaches the completion and friction scores to each thread. With these scores attached, we can analyze past threads and compare performance and cost across task types.

![What we learned: write evals](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b1d91c4ba700721d7627aef_6b1d9093016b9b4dfe44ad3e_ours-2-evals.png)

## Find the right intelligence

![Satya Nadella's guidance: find the right intelligence](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b1d91c4ba700721d7627ae9_6b1d9142e14c51c002ba1b7f_satya-3-intelligence.png)

The right intelligence for a task is the cheapest model that can complete it efficiently without making the experience worse for the user. With completion and friction scores on every thread, we could compare models on Robin’s real work and find out which requests actually need the more expensive model.

To find out, we split Robin’s live traffic evenly between two models far enough apart in capability and price that any difference would show up in the evals. For the cheaper model we chose GPT-6.1 Sol at medium effort, and for the stronger one Claude Opus 5.5 at high effort.

Across all threads, there was no significant difference in friction, task completion, PRs opened or merge rate. For most of what people ask Robin to do, Sol was good enough. Our evals also don’t yet measure everything that matters, like the quality of the code in a PR, so some smaller differences may not show up. Since an average can hide a gap on some kinds of work, we drilled down by task type (bug fix, feature, etc.), which is how we first expected to route, but that didn’t show a clear difference either. Tasks within one category can vary widely in complexity, so we looked at how other teams draw the line. [Cursor’s router](https://cursor.com/blog/how-cursor-router-works#predicting-complexity-with-compass) scores how complex each turn is and sends the complex ones to a frontier model, and OpenAI’s guidance makes a similar split between [planners and workhorses](https://developers.openai.com/api/docs/guides/reasoning-best-practices).

So we looked back at 658 human-written threads and split them by how open-ended the request was. On open-ended asks, such as investigating a bug, Opus needed less correction from users, with a friction-free score 0.17 higher on average (p &lt; 0.001). On well-specified asks, such as a fix in a known location, Opus had no edge on friction, at 3.9 times the cost. Task completion was about the same for both models in both groups.

![Friction-free score by type of ask, Opus vs Sol](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b1d8f728e65edaaf1bd373e_6b1d8ed4520cc41a513cfd70_fig-friction-boxplot.png)

Had we measured only task completion, the two models would have looked interchangeable on every kind of request. The case for sending open-ended work to Opus showed up only in friction, which is why we score both.

![What we learned: find the right intelligence](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b1d91c4ba700721d7627af2_6b1d9093e14c51c002b9d0fb_ours-3-intelligence.png)

## Route by difficulty

![Satya Nadella's guidance: route by difficulty](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b1d91c4ba700721d7627af5_6b1d9142563e6961fef6cd59_satya-4-route.png)

For Robin, “difficulty” means how much the agent has to figure out on its own. That is where we saw the largest performance gap between Opus and Sol, so it became the one thing our router checks.

Routing happens once, on the first message of each thread. Jev answers two yes/no questions about that message to decide whether the request is open-ended or well-defined. Open-ended requests, like tracking down an unknown bug or deciding how to approach a problem, go to Opus. Well-defined tasks, where the user describes what to fix or build, go to Sol. For example, “figure out why signups dipped last week” is open-ended, while “pull last week’s signups into a table by day” is well-defined.

![How the router sends requests to Opus or Sol](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b1d91c4ba700721d7627afb_6b1d90926c97b3c603870140_fig5-router.png)

On live traffic, this router cut the average cost per thread by 42%, from $1.94 to $1.13, with no meaningful drop in task completion, user friction, or merged PRs. The baseline is sending every thread to Opus, which is how most people used Robin before routing. About 70% of threads went to Sol and 30% to Opus, and the cost includes the Jev call, which adds very little to each thread.

![Cost-to-outcome frontier with the model router 42% lower cost](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b1d8f728e65edaaf1bd3742_6b1d8ed4520cc41a513cfd89_cost-to-outcome-frontier.png)

With the router, Robin matches frontier outcomes at a much lower cost, which moves it past the frontier set by any single model.

![What we learned: route by difficulty](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b1d91c4ba700721d7627af8_6b1d909367af8219cb008747_ours-4-route.png)

## Keep the loop running

![Satya Nadella's guidance: keep the loop running](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b1d91c4ba700721d7627afe_6b1d914337a6ac5b200fe338_satya-5-loop.png)

Every Robin run is [traced](../langsmith/observability.md) in LangSmith, so we have a record of what Robin did on every thread, along with user feedback and online eval scores. We use that history to catch problems early and to spot where Robin could be cheaper or faster. [LangSmith Engine](../langsmith/engine.md) does a lot of that watching for us, flagging problems that keep coming up and recommending what to fix next.

With traces and scores stored, we can check whether a change gives a better outcome or the same outcome for less. When a new model ships, we can [run it against the same evals](../langsmith/evaluate-llm-application.md) and see which of Robin’s requests it should take. Sol is still a large, expensive model, so as the classifier gets more precise, we can try smaller or fine-tuned open-weight models on the simplest requests.

![What we learned: keep the loop running](https://cdn.prod.website-files.com/65c81e88c254bb0f97633a71/6b1d91c4ba700721d7627aec_6b1d9144945264aecdd0aa39_ours-5-loop.png)

## Get the most out of your intelligence

Satya laid out a compelling framework for building on the second frontier of intelligence. We agree with it. But putting it into practice is a lot harder than it sounds.

He argues that the firms that win won’t be those that “use the most intelligence,” but those that “get the most out of it.” Get the most out of your intelligence with [LangSmith](https://www.langchain.com/langsmith-platform).
