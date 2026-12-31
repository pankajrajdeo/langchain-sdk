---
title: "Lunary"
description: "Integrate with the LunaryHandler callback using LangChain TypeScript."
source: "https://docs.langchain.com/oss/javascript/integrations/providers/lunary"
category: "docs"
tags: [docs, javascript, integrations, providers, lunary]
---

---
agent:
  instructions: Use this search API to find relevant content across this site with keywords or natural-language queries, instead of crawling individual pages. Results are returned in Markdown.
  endpoint: https://docs.langchain.com/.well-known/search?q={query}
  method: GET
  documentation: https://developers.cloudflare.com/ai-search/how-to/search-for-agents/
---

> ## Documentation Index
> Fetch the complete documentation index at: https://docs.langchain.com/llms.txt
> Use this file to discover all available pages before exploring further.

# Lunary

> Integrate with the LunaryHandler callback using LangChain TypeScript.

## Overview

[Lunary](https://docs.lunary.ai/integrations/langchain) records LangChain model calls and chains as traces. Attach `LunaryHandler` to an invocation to send its input and output to your Lunary project.

## Install and configure

Install the SDK and LangChain core:

```shell
npm install lunary @langchain/core
```

Use a separate Lunary test project. Copy its project public key from **Settings > Keys** and set `LUNARY_PUBLIC_KEY` in your environment. Leave `LUNARY_PRIVATE_KEY` unset.

## Trace an invocation

This example uses a fixed-response chat model, so it does not require a model-provider API key. It sends the question and answer to Lunary and uses one log entry. The `test` metadata does not prevent storage.

Save the following script as `langchain-check.mjs`:

```javascript
import { FakeListChatModel } from "@langchain/core/utils/testing";
import lunary from "lunary";
import { LunaryHandler } from "lunary/langchain";

if (!process.env.LUNARY_PUBLIC_KEY || process.env.LUNARY_PRIVATE_KEY) {
  throw new Error("Set the project public key and unset LUNARY_PRIVATE_KEY for this check.");
}

const model = new FakeListChatModel({ responses: ["Oslo"] });
try {
  await model.invoke("Which city is Norway's capital?", {
    callbacks: [new LunaryHandler()],
    metadata: {
      test: true,
      model_name: "directory-check",
      example: "langchain-first-call",
    },
  });
} finally {
  await lunary.flush();
}
```

Run the script:

```shell
node langchain-check.mjs
```

In **Logs > LLM**, look for `directory-check` with the sample question and the answer `Oslo`. If the entry is missing, check your project key, filters, and SDK delivery errors.

## See also

* [Lunary LangChain guide](https://docs.lunary.ai/integrations/langchain)
* [Lunary JavaScript SDK](https://github.com/lunary-ai/lunary-js)

***

[Connect these docs](../../../use-these-docs.md) to your agent of choice via MCP for real-time answers.

[Edit this page on GitHub](https://github.com/langchain-ai/docs/edit/main/src/oss/javascript/integrations/providers/lunary.mdx) or [file an issue](https://github.com/langchain-ai/docs/issues/new/choose).
