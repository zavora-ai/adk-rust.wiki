# Retry & Reflect

> **New in v0.8.2** — Automatic recovery from tool failures with structured reflection prompts.

The `adk-retry-reflect` crate provides a plugin that intercepts tool call failures, injects structured reflection guidance, and enables agents to self-correct.

## Quick Start

```rust
use adk_retry_reflect::RetryReflectPluginBuilder;
use std::time::Duration;

let plugin = RetryReflectPluginBuilder::new()
    .max_retries(3)
    .backoff_exponential(Duration::from_millis(100))
    .max_backoff(Duration::from_secs(5))
    .build()?;

let agent = LlmAgentBuilder::new("assistant")
    .model(model)
    .tool(my_flaky_tool)
    .enhanced_plugin(Arc::new(plugin))
    .build()?;
```

## How It Works

1. Agent calls a tool → tool returns an error
2. Plugin detects the error in `after_tool_call`
3. Plugin computes backoff delay and sleeps
4. Plugin constructs a reflection prompt with error details
5. Agent receives the reflection and retries with corrected arguments
6. Repeat until success or max retries exhausted

## Configuration

| Option | Default | Description |
|--------|---------|-------------|
| `max_retries(n)` | 3 | Max retry attempts per tool |
| `backoff_exponential(base)` | None | Exponential backoff |
| `backoff_fixed(delay)` | None | Fixed delay between retries |
| `max_backoff(ceiling)` | 30s | Maximum backoff duration |
| `per_tool_limit(name, n)` | — | Override limit for specific tool |
| `global_limit(n)` | — | Total retries across all tools |
| `allowlist(tools)` | All | Only retry these tools |
| `denylist(tools)` | None | Never retry these tools |
| `enable_global_tracking(n)` | — | Circuit-breaker threshold |

## Example

See `examples/retry_reflect/` for a full working demo with a flaky tool and exponential backoff.

## Related

- [Plugin System](plugin-system) — the underlying plugin architecture
- [Tool Authorization](tool-authorization) — controlling tool access
