# Codemode: Product Strategy

## What Is Codemode

Codemode is a TypeScript SDK that wraps MCP server tool calls in generated code APIs, enabling LLMs to write code instead of making direct tool calls. This eliminates two critical token inefficiencies in MCP-based agents:

1. **Tool definition overhead** — Traditional MCP loads all tool schemas into the model context upfront. With thousands of tools, this costs hundreds of thousands of tokens per request.
2. **Intermediate result redundancy** — Every tool result passes through the model context to inform the next call. When an LLM writes code instead, intermediate data never touches the context — only the final result does.

Empirical measurements show a **~98% reduction in token usage** for complex multi-step workflows (e.g., ~150K tokens → ~2K for a Google Drive → Salesforce sync workflow).

Cloudflare's "Code Mode" explored this approach but tied it to their Workers ecosystem (V8 isolates, Wrangler, remote execution). Codemode is the deployment-agnostic alternative: runs locally without a sandbox, supports any LLM provider, and can be extended to any remote execution environment.

---

## Problem Statement

MCP has become the dominant protocol for giving LLMs access to external tools and data sources. But scaling MCP beyond a handful of tools hits a wall:

- **Context cost**: 50 tools × ~500 tokens per schema = 25,000 tokens consumed before the model writes a single word
- **Orchestration cost**: Multi-step workflows require multiple round-trips through the model, each re-incurring context overhead
- **Data verbosity**: Tool results (e.g., a spreadsheet with 10,000 rows) are returned in full and fill the context, even when only 5 rows are relevant
- **Testing gap**: Direct MCP tool calls are hard to unit test. There's no clean abstraction layer.

LLMs write excellent code. They have vastly more training data on TypeScript than on tool-calling syntax. Codemode leverages this by presenting MCP servers as typed TypeScript APIs and letting the model write code to orchestrate them.

---

## Solution Architecture

### The Core Loop

Instead of exposing individual MCP tools, Codemode exposes a **single `execute_code` tool** to the LLM:

```
LLM writes TypeScript → execute_code tool runs it → result returned to LLM
```

The LLM code calls typed wrapper functions that proxy to MCP servers under the hood. Data filtering, loops, and conditionals happen inside the execution environment — only the final result enters the model context.

### Two-Component System

**`@codemode/cli`** — Code generation
Connects to MCP servers (via `@modelcontextprotocol/sdk`) and generates typed TypeScript wrappers from their tool schemas. Run once at project setup or as part of a build step.

**`@codemode/runtime`** — Runtime
Provides the `execute_code` tool, execution engine, system prompt generation, skill library, and auth infrastructure.

---

## Technical Decisions

### Codegen

The CLI generates TypeScript wrappers in two styles that are both available:

**Namespace objects** — for LLM code generation (natural, discoverable):
```typescript
await mcp.github.createIssue({ title: 'Fix login bug', body: '...' })
await mcp.notion.createPage({ parent: { database_id: '...' }, properties: { ... } })
```

**Flat ES module imports** — for developer code and IDE tooling:
```typescript
import { createIssue } from './generated/mcp/github'
import { createPage } from './generated/mcp/notion'
```

**Codegen modes:**
- **Checked-in files** (default): Generated to `./generated/mcp/`. Checked into source control. Inspectable, hand-editable, full IDE autocomplete.
- **Runtime generation**: Generated on startup into a virtual path. Used for dynamic MCP servers discovered at runtime.

### Execution Model

**Local (default):** LLM-generated code is written to a temp file, transpiled by esbuild/tsx, and loaded via Node.js `dynamic import()`. No sandbox — trusted execution, same process. Developer accepts risk explicitly in config.

**Pluggable via `ExecutionProvider` interface:**
```typescript
interface ExecutionProvider {
  execute(code: string, context: ExecutionContext): Promise<ExecutionResult>
}
```

Future providers: Docker, E2B, Fly.io Sprites. The interface is defined from day one so the execution backend can be swapped without changing application code.

### System Prompt Strategy

Adaptive based on total tool count:

- **< 50 tools**: Full TypeScript declarations loaded into context. LLM writes code immediately without discovery steps.
- **≥ 50 tools**: Progressive disclosure. System prompt contains a tool index and summary. LLM calls a `read_tool_definitions(toolNames: string[])` function to load specific schemas on demand before using them.

This mirrors how Anthropic's approach uses a file-tree representation for large tool sets.

### Workflow Library

A core feature, not an afterthought. When the LLM generates code to accomplish a task, that code can be saved as a named, versioned workflow:

```
workflows/
├── sync-drive-to-salesforce.ts
├── weekly-slack-digest.ts
└── notion-to-linear-issues.ts
```

Workflows are:
- **Reusable** — invoke by name without re-generating
- **Human-refinable** — developers edit the generated TypeScript directly
- **Versioned** — tracked in source control alongside the codebase
- **Composable** — the LLM can call saved workflows as primitives in future workflows

This creates a compounding productivity effect: as users and LLMs build up a workflow library, complex multi-step orchestrations become single function invocations.

### Return Model

Code execution uses **explicit return** semantics. The LLM writes a function body; the final return value is serialized and passed back to the model context.

```typescript
// LLM writes:
const issues = await mcp.github.listIssues({ state: 'open', labels: ['bug'] })
const critical = issues.filter(i => i.comments > 5)
return critical.map(i => ({ number: i.number, title: i.title }))
// ↑ Only this reaches the LLM context — not the full 200-issue response
```

Users who refine workflows over time adjust what gets returned to minimize context consumption.

### Auth

Three auth mechanisms, selected per-server in config:

| Mechanism | Use case |
|-----------|----------|
| MCP OAuth 2.1 | MCP servers that expose an authorization server |
| Environment variables / `.env` | API keys, tokens for local development |
| System keychain (macOS Keychain, etc.) | Secure production credentials without `.env` files |

The CLI handles the OAuth device flow and keychain storage. Secrets are never embedded in generated wrapper code.

### Error Handling

Runtime errors (syntax, MCP error response, timeout) are returned to the LLM as structured stderr output:

```
Error: MCP tool 'github:createIssue' returned error: 422 Unprocessable Entity
  Required field 'title' is missing
  Code: /tmp/codemode-exec-abc123.ts:3:5
```

The LLM receives the full stderr output and can retry with corrected code in the next turn.

### MCP Transport

All MCP transport is delegated to `@modelcontextprotocol/sdk`. Codemode supports whatever transports the SDK supports (stdio, SSE, Streamable HTTP). No custom transport implementation.

### Config File

`codemode.config.json` (or `codemode.config.ts`) at project root:

```json
{
  "servers": [
    {
      "name": "github",
      "transport": "stdio",
      "command": "npx @github/mcp-server",
      "auth": { "type": "env", "key": "GITHUB_TOKEN" }
    },
    {
      "name": "notion",
      "transport": "sse",
      "url": "http://localhost:3001/sse",
      "auth": { "type": "oauth" }
    }
  ],
  "output": {
    "generated": "./generated/mcp",
    "workflows": "./workflows"
  },
  "execution": {
    "provider": "local",
    "timeout": 30000
  },
  "prompt": {
    "toolThreshold": 50
  }
}
```

CLI flags override any config file setting.

---

## Package Architecture

Monorepo with independent packages:

| Package | Responsibility |
|---------|---------------|
| `@codemode/core` | Runtime, execute_code tool, ExecutionProvider interface, workflow library, system prompt generation, auth |
| `@codemode/cli` | `codemode generate` CLI, MCP server introspection, TypeScript wrapper codegen, config management |
| `@codemode/provider-local` | Default local execution via dynamic import() + esbuild |
| `@codemode/provider-docker` | Docker-based sandboxed execution *(future)* |
| `@codemode/provider-e2b` | E2B cloud sandbox execution *(future)* |

All packages published to npm under the `@codemode` scope.

---

## LLM Integration

Codemode is **provider-agnostic**. It generates:
1. A system prompt (with tool declarations or index)
2. A single `execute_code` tool definition (compatible with any tool-calling format)

Consumers wire these into their own agent loop with their LLM provider of choice (Anthropic, OpenAI, Gemini, local models via Ollama, etc.). The SDK does not ship an agent loop or LLM client.

Example integration with Vercel AI SDK:

```typescript
import { codemode } from '@codemode/core'
import { streamText } from 'ai'
import { anthropic } from '@ai-sdk/anthropic'

const { system, tools } = await codemode.load('./codemode.config.json')

const result = streamText({
  model: anthropic('claude-opus-4-6'),
  system,
  tools,
  messages: conversation,
})
```

---

## Target Users

Codemode is designed for three overlapping groups from day one:

**AI Agent Developers** — Engineers building LLM-powered agents who need efficient, scalable MCP integration. They integrate `@codemode/core` into their agent loop.

**MCP Server Authors** — Developers who build MCP servers and want auto-generated TypeScript SDKs so their tools are more accessible to both humans and LLMs.

**AI-Powered App Developers** — Full-stack engineers who need to connect their application to external services via MCP without building a bespoke agent framework.

---

## Competitive Differentiation

| | Cloudflare Code Mode | Codemode |
|---|---|---|
| Execution | V8 isolates (cloud) | Local dynamic import, pluggable providers |
| Deployment | Cloudflare Workers only | Any environment |
| Sandbox | Required (V8) | Optional, provider-based |
| Auth | Workers bindings | OAuth, env vars, system keychain |
| Open source | No | Yes (MIT/Apache) |
| Workflow library | No | Yes (core feature) |
| LLM support | OpenAI, Anthropic via SDK | Provider-agnostic |
| Codegen output | Runtime only | Checked-in files or runtime |

---

## MVP Scope

The first working demo targets **2-3 popular community MCP servers** to demonstrate broad compatibility:

- **Brave Search MCP** — demonstrates search + data filtering in generated code
- **Slack MCP** — demonstrates multi-step workflows (search messages → summarize → post reply)
- **Notion MCP** — demonstrates structured data operations (query database → transform → create pages)

**MVP pipeline:**
1. `codemode generate` reads from config, connects to servers, emits typed wrappers
2. LLM receives system prompt with tool declarations and a single `execute_code` tool
3. LLM writes TypeScript against the wrappers to complete a task
4. Code executes locally via dynamic import, result returned to LLM
5. Optionally: LLM-generated function saved as a named workflow

---

## Open Source Strategy

Fully open source under **MIT or Apache 2.0**. Goals:
- Establish Codemode as the standard library for MCP code execution
- Build community contributions for execution providers and MCP server integrations
- Grow the workflow library ecosystem (shared community workflows)

No open-core or commercial licensing planned at this stage.

---

## What We Are Not Building

- A sandboxed remote execution environment (that's a provider's job)
- An LLM client or agent framework (provider-agnostic by design)
- A managed MCP server hosting platform
- A Cloudflare-specific integration

---

## Open Questions

1. **Return model**: Explicit return is the current direction, but console-based capture may be more natural for LLM-generated code. Revisit with real LLM testing.
2. **Workflow versioning**: What's the right primitive — git history, a manifest file, semantic versioning?
3. **Dynamic server discovery**: For agents that connect to MCP servers at runtime (not known at codegen time), what's the fallback DX?
4. **Trademark**: Cloudflare uses "Code Mode" as a feature name, not a trademark. Monitor but likely not a concern.