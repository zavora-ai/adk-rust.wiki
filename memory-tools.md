# Memory Tools

> **New in v0.8.2** — Agents autonomously search their own memory during reasoning.

Memory tools enable agents to call `load_memory` as a tool during reasoning, and optionally have `preload_memory` inject relevant context at the start of each turn.

## Quick Start

```rust
use adk_tool::memory::{LoadMemoryTool, PreloadMemoryTool};
use adk_memory::InMemoryMemoryService;

let memory_service = Arc::new(InMemoryMemoryService::new());

let load_tool = LoadMemoryTool::builder()
    .memory_service(memory_service.clone())
    .max_results(5)
    .build()?;

let preload = PreloadMemoryTool::builder()
    .memory_service(memory_service)
    .max_results(3)
    .build()?;

let agent = LlmAgentBuilder::new("assistant")
    .model(model)
    .tool(Arc::new(load_tool))
    .before_model_callback(preload.into_before_model_callback())
    .build()?;
```

## Feature Flag

```toml
adk-tool = { version = "0.8.2", features = ["memory-tools"] }
```

## Tools

| Tool | Purpose | Invocation |
|------|---------|-----------|
| `LoadMemoryTool` | On-demand memory search | Agent calls during reasoning |
| `PreloadMemoryTool` | Auto-load context | Runs as `BeforeModelCallback` |

## Related

- [Sessions & State](state) — session persistence
- [RAG](rag) — retrieval-augmented generation
