---
title: "What classic machine learning finds in your eval scores"
description: "Train a classic ML surrogate on your LangSmith eval scores to see what drives each evaluator, where evaluators need aligning, and which agent changes to test."
source: "https://www.langchain.com/blog/machine-learning-eval-scores"
category: "blog"
published: "2026-12-21T16:00:00.000Z"
author: "LangChain Accounts"
tags: [blog, machine-learning-eval-scores]
---

# What classic machine learning finds in your eval scores

- An ML model trained on your existing eval scores, called a surrogate, predicts each evaluator's verdict from the trace.
- This model shows which features of a trace drive each eval, and the values where each feature starts and stops changing the verdict.
- Some findings are about the evaluators, not the agent. On Chat LangChain, one evaluator passed almost every trace that ended in an error with no answer.
- Each finding is an association, so test the change it points to against a golden dataset before it ships.
