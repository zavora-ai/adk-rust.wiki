# ACP Server

> **New in v0.8.2** — Expose ADK agents as ACP-compatible agents for IDE connections.

The ACP Server makes any ADK-Rust agent connectable from IDEs (Kiro, VS Code, Claude Desktop) via the Agent Client Protocol.

## Quick Start

```rust
use adk_acp::server::{AcpServer, AcpServerConfigBuilder, TransportConfig};

let config = AcpServerConfigBuilder::new()
    .agent(my_agent)
    .session_service(session_svc)
    .agent_name("my-agent")
    .transport(TransportConfig::Stdio)
    .build()?;

let handle = AcpServer::run(config).await?;
// Server is running on stdio...
handle.shutdown();
handle.wait().await?;
```

## Feature Flag

```toml
adk-acp = { version = "0.8.2", features = ["server"] }
```

## Transports

| Transport | Use Case | Config |
|-----------|----------|--------|
| Stdio | IDE connections (spawn as child process) | `TransportConfig::Stdio` |
| HTTP | Remote/cloud deployments | `TransportConfig::Http { bind_address, port }` |

## Protocol Flow

```
IDE → initialize → Server responds with capabilities
IDE → session/create → Server creates ADK session
IDE → session/prompt → Server runs agent, streams notifications
IDE → session/close → Server cleans up
```

## Example

See `examples/acp_server/` for a full working demo with a coding assistant agent.

## Related

- [ACP Client](https://github.com/zavora-ai/adk-rust/tree/main/adk-acp) — connect TO external ACP agents
- [A2A Protocol](a2a) — agent-to-agent communication
