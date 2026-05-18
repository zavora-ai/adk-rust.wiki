# Enhanced Plugin System

> **New in v0.8.2** — Fine-grained tool-call and model-call interception with pipeline execution.

The Enhanced Plugin System in `adk-plugin` provides a trait-based plugin architecture for intercepting and modifying tool calls and model calls at runtime.

## Overview

```rust
use adk_plugin::{EnhancedPlugin, BeforeToolCallResult, PluginContext};

struct MyPlugin;

#[async_trait]
impl EnhancedPlugin for MyPlugin {
    fn name(&self) -> &str { "my-plugin" }
    fn priority(&self) -> i32 { 50 }

    async fn before_tool_call(&self, tool, args, ctx, plugin_ctx) -> Result<BeforeToolCallResult> {
        // Modify args, short-circuit, or pass through
        Ok(BeforeToolCallResult::Continue(args))
    }
}
```

## Key Features

- **EnhancedPlugin trait** — implement only the hooks you need (default no-ops)
- **Pipeline execution** — each plugin's output feeds the next plugin's input
- **Priority ordering** — lower values execute first (security → cache → logging)
- **Short-circuit** — skip tool/model execution with a synthetic result
- **PluginContext** — type-safe shared state across all hook invocations
- **Zero overhead** — no cost when no plugins registered

## Hook Types

| Hook | When | Can Short-Circuit? |
|------|------|:-:|
| `before_tool_call` | Before tool executes | ✅ |
| `after_tool_call` | After tool executes | ❌ |
| `before_model_call` | Before LLM call | ✅ |
| `after_model_call` | After LLM response | ❌ |

## Registration

```rust
let agent = LlmAgentBuilder::new("assistant")
    .model(model)
    .plugin(Arc::new(MySecurityPlugin))    // priority 10
    .plugin(Arc::new(MyCachePlugin))       // priority 30
    .plugin(Arc::new(MyLoggingPlugin))     // priority 100
    .build()?;
```

## Example

See `examples/plugin_system/` for a full working demo with caching, sanitization, and logging plugins.

## Related

- [Retry & Reflect](retry-reflect) — built-in plugin for tool failure recovery
- [Callbacks](callbacks) — legacy callback system (still supported)
