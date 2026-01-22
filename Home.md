# ADK-Rust Official Documentation

Welcome to the official documentation for ADK-Rust (Agent Development Kit for Rust). This documentation provides comprehensive guides and references for building AI agents using the Rust implementation of the ADK framework.

## Getting Started

- [Introduction](Introduction) - Overview of ADK-Rust, its architecture, and key concepts
- [Quickstart](Quickstart) - Build your first agent in under 10 minutes

## Core

- [Core Types](Core-Core) - Fundamental types: Content, Part, Agent trait, Tool trait, contexts
- [Runner](Core-Runner) - Agent execution runtime and configuration

## Models

- [Model Providers](Models-Providers) - LLM integrations: Gemini, OpenAI, Anthropic, DeepSeek, Groq, Ollama
- [Ollama](Models-Ollama) - Local inference with Ollama
- [mistral.rs Integration](Models-Mistralrs) - Native mistral.rs for high-performance local inference

## Agents

- [LlmAgent](Agents-Llm-Agent) - The core agent type using Large Language Models
- [Workflow Agents](Agents-Workflow-Agents) - Deterministic agents: Sequential, Parallel, Loop
- [Multi-Agent Systems](Agents-Multi-Agent) - Building agent hierarchies with sub-agents
- [Graph Agents](Agents-Graph-Agents) - LangGraph-style workflow orchestration
- [Realtime Agents](Agents-Realtime-Agents) - Voice-enabled agents with OpenAI/Gemini

## Tools

- [Function Tools](Tools-Function-Tools) - Create custom tools with async Rust functions
- [Built-in Tools](Tools-Built-In-Tools) - Pre-built tools like GoogleSearchTool
- [MCP Tools](Tools-Mcp-Tools) - Model Context Protocol integration
- [Browser Tools](Tools-Browser-Tools) - 46 WebDriver tools for web automation
- [UI Tools](Tools-Ui-Tools) - Dynamic UI generation with forms, cards, charts

## Sessions & State

- [Sessions](Sessions-Sessions) - Session management and lifecycle
- [State Management](Sessions-State) - Managing conversation state with prefixes

## Callbacks & Events

- [Callbacks](Callbacks-Callbacks) - Intercept and customize agent behavior
- [Events](Events-Events) - Understanding the event system and conversation history

## Artifacts

- [Artifacts](Artifacts-Artifacts) - Binary data storage and retrieval

## Observability

- [Telemetry](Observability-Telemetry) - Logging, tracing, and monitoring

## Deployment

- [Launcher](Deployment-Launcher) - Running agents in console or server mode
- [Server](Deployment-Server) - REST API and web UI integration
- [A2A Protocol](Deployment-A2a) - Agent-to-Agent communication

## Evaluation

- [Agent Evaluation](Evaluation-Evaluation) - Testing and validating agent behavior

## Security

- [Access Control](Security-Access-Control) - Role-based permissions and audit logging
- [Guardrails](Security-Guardrails) - PII redaction, content filtering, schema validation
- [Memory](Security-Memory) - Long-term semantic memory for agents

## Studio

- [ADK Studio](Studio-Studio) - Visual development environment for building agents

## Development

- [Development Guidelines](Development-Development-Guidelines) - Contributing guide and best practices

---

## Validation Status

All code samples in this documentation are validated through working examples in the `official_docs_examples/` packages. Each documentation page has corresponding examples that compile and execute successfully.
