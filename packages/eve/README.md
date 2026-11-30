# mindgraph-eve

[MindGraph](https://mindgraph.cloud) memory provider for **eve** (`defineMemory({ provider })`): recall on `turn.started`, capture on `turn.completed`, compaction recaps as Session traces, and `search` / `navigate` / `remember` / `forget` / `resume` tools.

## Install

```bash
npm install mindgraph-eve mindgraph
```

## Usage

```ts
// agent/memory.ts
import { defineMemory } from "eve/memory";
import { byPrincipal } from "eve/memory/scope";
import { mindgraphMemory } from "mindgraph-eve";

export default defineMemory({
  description: "Durable, typed memory in MindGraph",
  provider: mindgraphMemory({ agentId: "my-eve-agent" }),
  scope: byPrincipal,
});
```

Copy `node_modules/mindgraph-eve/skill/SKILL.md` to `agent/skills/mindgraph/SKILL.md` so the model knows when to use the tools.

See the [workspace README](https://github.com/shuruheel/mindgraph-tools#readme) for scope isolation (`shared` vs `agent-space`) and `recall.userMessages` guidance.

## License

MIT — see [LICENSE](./LICENSE).
