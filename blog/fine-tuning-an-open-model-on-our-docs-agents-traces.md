---
title: "Fine-tuning an open model on our docs agent&#39;s traces"
description: "We fine-tuned GLM 5.3 Flash on Chat LangChain&#39;s production traces. It nearly matches GPT-6.1 Sol on our benchmark at 83% lower cost, and now runs in production."
source: "https://www.langchain.com/blog/fine-tuning-an-open-model-on-our-docs-agents-traces"
category: "blog"
published: "2026-12-02T18:14:45.000Z"
author: "LangChain Accounts"
tags: [blog, fine-tuning-an-open-model-on-our-docs-agents-traces]
---

# Fine-tuning an open model on our docs agent&#39;s traces

- Production traces let you build a benchmark you can hill-climb to post-train a model.
- Offline evals need headroom to show whether training actually moved the model.
- The training and eval environment needs to match production.
- Online evals on the fine-tune in production build confidence before it takes all the traffic.
