# ADK-Rust Official Documentation

Welcome to the official documentation for **ADK-Rust** (Agent Development Kit for Rust).  
This documentation provides comprehensive guides and references for building AI agents using the Rust implementation of the ADK framework.



## Getting Started

- [Introduction](Introduction) — Overview of ADK-Rust, its architecture, and key concepts
- [Quickstart](Quickstart) — Build your first agent in under 10 minutes



## Core

- [Core Types](core/Core) — Fundamental types: Content, Part, Agent trait, Tool trait, contexts
- [Runner](core/Runner) — Agent execution runtime and configuration



## Models

- [Model Providers](models/Providers) — LLM integrations: Gemini, OpenAI, Anthropic, DeepSeek, Groq, Ollama
- [Ollama](models/Ollama) — Local inference with Ollama
- [mistral.rs Integration](models/Mistralrs) — Native mistral.rs for high-performance local inference



## Agents

- [LlmAgent](agents/LlmAgent) — The core agent type using Large Language Models
- [Workflow Agents](agents/WorkflowAgents) — Deterministic agents: Sequential, Parallel, Loop
- [Multi-Agent Systems](agents/MultiAgent) — Building agent hierarchies with sub-agents
- [Graph Agents](agents/GraphAgents) — LangGraph-style workflow orchestration
- [Realtime Agents](agents/RealtimeAgents) — Voice-enabled agents with OpenAI/Gemini



## Tools

- [Function Tools](tools/FunctionTools) — Create custom tools with async Rust functions
- [Built-in Tools](tools/BuiltInTools) — Pre-built tools like GoogleSearchTool
- [MCP Tools](tools/McpTools) — Model Context Protocol integration
- [Browser Tools](tools/BrowserTools) — 46 WebDriver tools for web automation
- [UI Tools](tools/UiTools) — Dynamic UI generation with forms, cards, charts



## Sessions & State

- [Sessions](sessions/Sessions) — Session management and lifecycle
- [State Management](sessions/State) — Managing conversation state with prefixes



## Callbacks & Events

- [Callbacks](callbacks/Callbacks) — Intercept and customize agent behavior
- [Events](events/Events) — Understanding the event system and conversation history



## Artifacts

- [Artifacts](artifacts/Artifacts) — Binary data storage and retrieval



## Observability

- [Telemetry](observability/Telemetry) — Logging, tracing, and monitoring



## Deployment

- [Launcher](deployment/Launcher) — Running agents in console or server mode
- [Server](deployment/Server) — REST API and web UI integration
- [A2A Protocol](deployment/A2A) — Agent-to-Agent communication



## Evaluation

- [Agent Evaluation](evaluation/Evaluation) — Testing and validating agent behavior



## Security

- [Access Control](security/AccessControl) — Role-based permissions and audit logging
- [Guardrails](security/Guardrails) — PII redaction, content filtering, schema validation
- [Memory](security/Memory) — Long-term semantic memory for agents



## Studio

- [ADK Studio](studio/Studio) — Visual development environment for building agents


## Development

- [Development Guidelines](development/DevelopmentGuidelines) — Contributing guide and best practices


## Validation Status

All code samples in this documentation are validated through working examples in the `official_docs_examples/` packages.

Each documentation page has corresponding examples that **compile and execute successfully**.
