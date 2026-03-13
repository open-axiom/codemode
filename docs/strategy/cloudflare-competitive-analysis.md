# Cloudflare Codemode: Competitive Analysis

## How Cloudflare's Codemode Works

**Core idea:** Instead of exposing N tools to an LLM, expose a single `execute_code` tool. The LLM writes TypeScript that calls typed wrappers. Only the final return value enters the model context and intermediate results stay in the execution environment.

**Pipeline:**

```
tools → generateTypes() → TypeScript declarations in tool description
                                    ↓
LLM writes async () => { ... } calling codemode.toolName(args)
                                    ↓
normalizeCode() (acorn AST) strips markdown fences, export default, etc.
                                    ↓
DynamicWorkerExecutor → spins up isolated Worker
  ├── Proxy intercepts codemode.* calls
  ├── Routes via Workers RPC to ToolDispatcher on host
  ├── Console output captured
  └── Promise.race with timeout
                                    ↓
{ result, logs?, error? } returned to LLM
```

---

## What They Did Well

### 1. Clean separation of concerns

- `@cloudflare/codemode` (no AI SDK dep) vs `@cloudflare/codemode/ai` (AI SDK integration)
- `Executor` interface is minimal and pluggable — 1 method, clear contract
- `ToolDispatcher` as an RPC target is elegant

### 2. Robust type generation pipeline

- Handles Zod v3/v4, Standard Schema, JSON Schema, AI SDK `jsonSchema()` wrapper
- `$ref` resolution, `anyOf`/`oneOf`/`allOf`, tuple types, OpenAPI `nullable`
- Depth guard (20), circular reference detection, per-tool error isolation
- JSDoc/property name escaping is production-hardened

### 3. AST-based code normalization

- Uses acorn to handle all the ways LLMs emit code (markdown fences, `export default`, named functions, trailing expressions)
- Graceful fallback on parse errors — wraps and lets the sandbox handle it
- Well-tested (dedicated test file with many edge cases)

### 4. Security layering

- Runtime-level network blocking (`globalOutbound: null`) — not filter-based
- Schema validation before tool execution
- `needsApproval` tools excluded entirely
- Per-execution Worker isolation

### 5. Comprehensive example app

- Executor switching (Workers vs Node server)
- MCP server management UI
- Tool execution cards with code highlighting and logs

---

## What's Missing / Where We Differentiate


| Gap in Cloudflare                                                                                                                           | Our Strategy                                                                                                                             |
| ------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Cloudflare Workers only** — `DynamicWorkerExecutor` requires `WorkerLoader` binding. Their Node executor is a demo hack (HTTP callbacks). | We run local by default via `dynamic import()` + esbuild. Pluggable `ExecutionProvider` for Docker/E2B/Fly.io later.                     |
| **No codegen CLI** — types generated at runtime only. No checked-in files, no IDE autocomplete for developers.                              | `@codemode/cli` generates checked-in TypeScript wrappers. Two styles: namespace objects (for LLMs) and flat ES imports (for developers). |
| **No workflow library** — code executes and is forgotten. No reuse, no composition.                                                         | Core feature: saved workflows as `.ts` files, versioned in git, composable by LLMs in future conversations.                              |
| **No progressive disclosure** — all tool types dumped into tool description regardless of count.                                            | Adaptive: <50 tools → full declarations; ≥50 tools → index + on-demand `read_tool_definitions()`.                                        |
| **No auth story** — relies on Workers bindings and env vars passed through.                                                                 | Three mechanisms: MCP OAuth 2.1, env vars, system keychain. CLI handles OAuth device flow.                                               |
| **No sandbox is "no sandbox"** — if you're not on Workers, you have no isolation.                                                           | We're explicit: local = trusted, no sandbox. Sandbox comes via provider (Docker, E2B).                                                   |
| **Single AI SDK dependency** — only works with Vercel AI SDK's `tool()`.                                                                    | Provider-agnostic: generates a system prompt + tool definition compatible with any provider.                                             |


---

## What We Should Adopt

### 1. The `Executor` interface pattern

```typescript
interface Executor {
  execute(code: string, fns: Record<string, (...args: unknown[]) => Promise<unknown>>): Promise<ExecuteResult>
}
```

Simple, testable, provider-swappable. Our `ExecutionProvider` should match this.

### 2. AST-based normalization

Acorn is the right tool. Their normalization handles real-world LLM output patterns we'd otherwise discover painfully. 

### 3. Type generation from JSON Schema

Their `jsonSchemaToTypeString()` is ~200 lines of hard-won edge cases (`$ref` resolution, escaping, depth guards). We need the same converter since MCP tools expose JSON Schema.

### 4. `sanitizeToolName()`

MCP tool names contain hyphens, dots, numbers. Their regex-based sanitizer handles all edge cases. Trivial to port.

### 5. Console capture pattern

Override `console.log/warn/error` at execution start, collect into `logs[]`, return alongside result. Simple and effective.

### 6. Schema validation wrapping

Validate tool args against schema before calling the real function. Catches type confusion from LLM-generated code early.

---

## What We Should Do Differently

### 1. Codegen-first, not runtime-first

Cloudflare generates types at runtime because they're in a serverless context. We should generate files at build time (`codemode generate`). Benefits:

- IDE autocomplete for developers writing workflows
- Git-diffable changes when MCP servers update
- Hand-editable wrappers for advanced users

### 2. Workflow library as a first-class primitive

This is our biggest differentiator. When LLM code works, save it:

```
.codemode/workflows/
├── sync-drive-to-salesforce.ts
├── weekly-slack-digest.ts
```

The LLM can call saved workflows in future sessions. Compounding productivity.

### 3. Local execution as the default

Their `DynamicWorkerExecutor` is clever but requires Cloudflare infrastructure. Our `@codemode/provider-local` uses `dynamic import()` + tsdown and runs anywhere Node runs. The tradeoff (no sandbox) is acceptable for development and explicit in config. We will provide remote execution environments later.

### 4. MCP transport delegation

Cloudflare implements their own MCP integration via their agents framework. We delegate entirely to `@modelcontextprotocol/sdk` — whatever transports it supports (stdio, SSE, Streamable HTTP), we support.

### 5. Separate packages, not one blob

Cloudflare ships everything as `@cloudflare/codemode`. We split:

- `@codemode/core` — runtime, execute_code tool, workflows
- `@codemode/cli` — codegen, introspection, config
- `@codemode/local-provider` — default executor
- `@codemode/docker-provider` etc. — future

This lets users install only what they need and avoids AI SDK peer deps leaking.

---

## Bottom Line

Cloudflare built a solid v0.1 proof-of-concept that validates the core thesis (LLMs write better code than tool calls). Their implementation is well-architected but tightly coupled to Workers and missing key features we've identified: codegen CLI, workflow library, progressive disclosure, multi-provider support, and proper auth.

---

## Action Items for MVP

1. Adapt the type generation pipeline (`jsonSchemaToTypeString`, `sanitizeToolName`)
2. Port the AST normalization logic (acorn-based, with their edge case coverage)
3. Use a similar `Executor` interface shape for our `ExecutionProvider`
4. Build the codegen CLI (`codemode generate`)
5. Build the workflow save/load system
6. Skip sandbox for MVP — local `dynamic import()` is sufficient

---

*Analysis date: 2026-03-12*
*Source: [https://github.com/cloudflare/agents](https://github.com/cloudflare/agents) (v0.1.3, packages/codemode/)*