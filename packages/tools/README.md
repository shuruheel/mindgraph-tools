# mindgraph-tools

One-line [MindGraph](https://mindgraph.cloud) memory for the **Vercel AI SDK** (`withMindGraph(model)`) and the **OpenAI SDK** (`withMindGraph(openai)`): recall before the call, capture after it, fail-open in 5 s, plus `mindgraph_navigate` tools.

## Install

```bash
# With the Vercel AI SDK
npm install mindgraph-tools mindgraph ai

# With the OpenAI SDK only (no `ai` package required)
npm install mindgraph-tools mindgraph openai
```

> **Important for OpenAI-only users:** The root `mindgraph-tools` entrypoint re-exports the Vercel AI SDK helpers, which import the optional `ai` peer dependency. When `ai` is not installed, import from `mindgraph-tools/openai`.

## Vercel AI SDK

```ts
import { generateText } from "ai";
import { openai } from "@ai-sdk/openai";
import { withMindGraph } from "mindgraph-tools";

const model = withMindGraph(openai("gpt-5.4-mini"), { agentId: "support-bot" });
const { text } = await generateText({ model, prompt: "Where do we deploy?" });
```

## OpenAI SDK

```ts
import OpenAI from "openai";
import { withMindGraph, mindGraphFunctions } from "mindgraph-tools/openai";

const openai = withMindGraph(new OpenAI(), { agentId: "support-bot" });
const r = await openai.responses.create({ model: "gpt-5.4", input: "Where do we deploy?" });
```

`MINDGRAPH_API_KEY` (and optionally `MINDGRAPH_URL`) come from the environment. See the [workspace README](https://github.com/shuruheel/mindgraph-tools#readme) for full option docs (`userMessages`, serverless `memory.flush()`, `mindGraphTools`, `mindGraphFunctions`, and Space/Project scoping).

## License

MIT — see [LICENSE](./LICENSE).
