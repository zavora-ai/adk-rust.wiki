# Schema Normalization

> **New in v0.8.2** — MCP tool schemas normalized per-provider at request time.

Each LLM provider has different JSON Schema requirements. ADK-Rust normalizes schemas automatically so MCP tools work across all providers without manual tweaking.

## How It Works

McpToolset returns raw schemas. Each model adapter normalizes at request time via `SchemaAdapter`.

## Provider Behavior

| Feature | Gemini | OpenAI Strict | OpenAI | Anthropic |
|---------|--------|---------------|--------|-----------|
| `$ref` | Resolves | Preserves | Preserves | Preserves |
| `anyOf`/`oneOf` | Collapses | Preserves | Preserves | Preserves |
| `additionalProperties` | Removes | Sets `false` | Preserves | Preserves |
| `const` | → `enum` | → `enum` | → `enum` | Preserves |

## Example

```bash
cargo run --manifest-path examples/schema_normalization/Cargo.toml
```

## Related

- [MCP Tools](mcp-tools) — MCP integration
- [Providers](providers) — LLM provider configuration
