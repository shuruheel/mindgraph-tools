# mindgraph-agent-core

Shared recall, capture, rendering, batching, and navigation core for [MindGraph](https://mindgraph.cloud) agent-memory doors (`mindgraph-tools` and `mindgraph-eve`).

## Install

```bash
npm install mindgraph-agent-core mindgraph
```

Requires Node 20+ and peer dependency `mindgraph >=0.16.0`.

## Overview

- Bounded recall (`/retrieve/context` and optional capability-checked `memory.v1` profile recall)
- Idempotent capture (`/memory/remember` with deterministic `custom_id`)
- Bounded prompt rendering, write batching, compaction recap persistence, and session-scoped `/navigate` handles

See the [workspace README](https://github.com/shuruheel/mindgraph-tools#readme) for full usage examples and options.

## License

MIT — see [LICENSE](./LICENSE).
