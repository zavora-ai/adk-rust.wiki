# ADK-Rust Official Documentation

Welcome to the official documentation for ADK-Rust (Agent Development Kit for Rust). This documentation provides comprehensive guides and references for building AI agents using the Rust implementation of the ADK framework.

## Getting Started

- [Introduction](introduction) - Overview of ADK-Rust, its architecture, and key concepts
- [Quickstart](quickstart) - Build your first agent in under 10 minutes

## Core

- [Core Types](core/core) - Fundamental types: Content, Part, Agent trait, Tool trait, contexts
- [Runner](core/runner) - Agent execution runtime and configuration

## Models

- [Model Providers](models/providers) - LLM integrations: Gemini, OpenAI, Anthropic, DeepSeek, Groq, Ollama
- [Ollama](models/ollama) - Local inference with Ollama
- [mistral.rs Integration](models/mistralrs) - Native mistral.rs for high-performance local inference

## Agents

- [LlmAgent](agents/llm-agent) - The core agent type using Large Language Models
- [Workflow Agents](agents/workflow-agents) - Deterministic agents: Sequential, Parallel, Loop
- [Multi-Agent Systems](agents/multi-agent) - Building agent hierarchies with sub-agents
- [Graph Agents](agents/graph-agents) - LangGraph-style workflow orchestration
- [Realtime Agents](agents/realtime-agents) - Voice-enabled agents with OpenAI/Gemini

## Tools

- [Function Tools](tools/function-tools) - Create custom tools with async Rust functions
- [Built-in Tools](tools/built-in-tools) - Pre-built tools like GoogleSearchTool
- [MCP Tools](tools/mcp-tools) - Model Context Protocol integration
- [Browser Tools](tools/browser-tools) - 46 WebDriver tools for web automation
- [UI Tools](tools/ui-tools) - Dynamic UI generation with forms, cards, charts

## Sessions & State

- [Sessions](sessions/sessions) - Session management and lifecycle
- [State Management](sessions/state) - Managing conversation state with prefixes

## Callbacks & Events

- [Callbacks](callbacks/callbacks) - Intercept and customize agent behavior
- [Events](events/events) - Understanding the event system and conversation history

## Artifacts

- [Artifacts](artifacts/artifacts) - Binary data storage and retrieval

## Observability

- [Telemetry](observability/telemetry) - Logging, tracing, and monitoring

## Deployment

- [Launcher](deployment/launcher) - Running agents in console or server mode
- [Server](deployment/server) - REST API and web UI integration
- [A2A Protocol](deployment/a2a) - Agent-to-Agent communication

## Evaluation

- [Agent Evaluation](evaluation/evaluation) - Testing and validating agent behavior

## Security

- [Access Control](security/access-control) - Role-based permissions and audit logging
- [Guardrails](security/guardrails) - PII redaction, content filtering, schema validation
- [Memory](security/memory) - Long-term semantic memory for agents

## Studio

- [ADK Studio](studio/studio) - Visual development environment for building agents

## Development

- [Development Guidelines](development/development-guidelines) - Contributing guide and best practices

---

## Validation Status

All code samples in this documentation are validated through working examples in the `doc-test/` packages. Each documentation page has corresponding examples that compile and execute successfully.
