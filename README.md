# Arcwright

A lightweight agent runner for autonomous development pipelines. Define agents, models, and prompts in a database — run them anywhere with just API keys.

> *The architect of the arc. The one who builds the framework that the workers operate within.*

---

## The Problem

Modern AI agent platforms are powerful but opinionated. They own agent identity, model selection, session management, and workspace configuration. If you're building an orchestration layer on top — defining tasks, pipelines, and agent roles in your own UI — you hit a ceiling where your control plane and the platform's control plane start fighting over who decides what.

You end up with two sources of truth: your database says "use Opus for this task" but the platform's config files say "this agent uses Sonnet." Keeping them in sync means SSH-ing into a box and running CLI commands every time you change a preset in your UI.

## The Idea

**Arcwright is a minimal agent runtime that takes instructions from your database, not from config files.**

It does one thing: given a model, a system prompt, a set of tools, and a message — run the agent loop until the model is done. No opinions about how agents are defined. No config files. No platform lock-in.

```
Your DB → Arcwright → Model Provider API → Tool Loop → Done
```

Everything that makes an agent *that agent* — its model, its personality, its tools, its constraints — comes from the caller at runtime. Arcwright doesn't know or care where that config lives. It just runs the loop.

---

## How It Works

### The Agent Loop

```
┌─────────────────────────────────────────────────┐
│                                                 │
│   1. Receive: model, system prompt, tools, msg  │
│   2. Call model provider API                    │
│   3. Model responds with text and/or tool calls │
│   4. Execute tools (exec, read, write)          │
│   5. Send tool results back to model            │
│   6. Repeat 2-5 until model stops calling tools │
│   7. Return final output                        │
│                                                 │
└─────────────────────────────────────────────────┘
```

That's it. The loop is ~200 lines. Everything else is plumbing.

### Tool Set

Pipeline agents need a small, well-defined tool set:

| Tool | Description |
|------|-------------|
| `exec` | Run shell commands (git, npm, lint, test, etc.) |
| `read` | Read file contents |
| `write` | Create or overwrite files |
| `edit` | Precise text replacement in files |

No chat channels. No browser. No cron. These are headless workers — they check out a branch, do their job, push, and exit.

### Integration Point

Arcwright slots into an existing orchestration layer. In our case:

```
AgentDeck (UI + DB)
  │
  ├── tasks, projects, boards
  ├── agent definitions (model, system prompt, tools)
  ├── presets (role → agent mapping)
  └── workflows (pipeline definitions)
        │
        ▼
Orchestrate CLI
  │
  ├── Reads task from AgentDeck
  ├── Derives pipeline, agents, branch
  ├── For each pipeline phase:
  │     │
  │     ▼
  │   Arcwright
  │     ├── Fetches agent config from AgentDeck
  │     ├── Calls model API directly
  │     ├── Runs tool loop
  │     └── Returns when done
  │
  └── Detects sentinel commit, moves to next phase
```

The orchestration layer doesn't change. Only what happens inside `spawn` changes — from "call a platform CLI" to "call Arcwright."

---

## What This Enables

### Runtime Model Selection

Task A needs Opus for complex architecture. Task B is a one-line fix that Haiku can handle. Today, this requires different agent IDs with different model configs. With Arcwright, the model is a parameter:

```javascript
arcwright.run({
  model: "anthropic/claude-opus-4",  // or haiku, or deepseek, or whatever
  systemPrompt: agentConfig.systemPrompt,
  tools: ["exec", "read", "write", "edit"],
  message: composedTaskMessage,
});
```

### UI-Driven Agent Configuration

Agent definitions live in your database, editable from your UI:

```sql
-- agents table
id          | name     | model                      | system_prompt
------------|----------|----------------------------|------------------
builder     | Builder  | anthropic/claude-sonnet-4-6 | # Builder Agent\n...
builder-pro | Builder+ | anthropic/claude-opus-4     | # Builder Agent\n...
planner     | Planner  | anthropic/claude-sonnet-4-6 | # Planner Agent\n...
```

Change a model in the UI → next pipeline run uses it. No CLI commands, no config file edits, no restarts.

### Workspace Injection

Instead of maintaining workspace directories on disk for each agent, inject workspace context at runtime:

```javascript
arcwright.run({
  model: agent.model,
  systemPrompt: agent.systemPrompt,
  // Workspace files injected as system context
  context: [
    { role: "system", content: agent.agentsMd },
    { role: "system", content: agent.toolsMd },
    { role: "system", content: projectContext },
  ],
  message: taskMessage,
});
```

The agent's "workspace" is assembled from database fields, not from files on disk that need syncing.

### Provider Agnosticism

Arcwright talks to model providers through a thin adapter layer:

```
Anthropic  → POST /v1/messages (tool_use)
OpenAI     → POST /v1/chat/completions (function_calling)
OpenRouter → POST /api/v1/chat/completions (unified)
```

Swap providers per-agent or per-task. No platform-level reconfiguration.

---

## Scope & Non-Goals

### What Arcwright Does
- Run a model ↔ tool loop until completion
- Execute a small set of tools (exec, read, write, edit)
- Support multiple model providers (Anthropic, OpenAI, OpenRouter)
- Accept all configuration at runtime (no config files)
- Return structured results

### What Arcwright Does NOT Do
- **Chat/messaging** — no Telegram, Discord, etc. Use a platform for that.
- **Session persistence** — each run is stateless. Caller manages history.
- **Scheduling/cron** — the orchestration layer handles when things run.
- **Sandboxing** — runs tools in the caller's environment. Container isolation is the caller's job.
- **Agent discovery** — doesn't know what agents exist. The caller tells it what to run.

Arcwright is a **runtime**, not a platform. It's the engine, not the car.

---

## Architecture

```
┌──────────────────────────────────────────────────────┐
│  Caller (orchestrate CLI, script, API server, etc.)  │
│                                                      │
│  arcwright.run({                                     │
│    model: "anthropic/claude-sonnet-4-6",              │
│    systemPrompt: "...",                              │
│    tools: ["exec", "read", "write", "edit"],         │
│    message: "Implement dark mode...",                │
│    cwd: "/root/projects/myapp",                      │
│  })                                                  │
└──────────────────────────┬───────────────────────────┘
                           │
                           ▼
┌──────────────────────────────────────────────────────┐
│  Arcwright Core                                      │
│                                                      │
│  ┌─────────────┐  ┌──────────────┐  ┌────────────┐  │
│  │ Provider     │  │ Tool         │  │ Loop       │  │
│  │ Adapter      │  │ Executor     │  │ Controller │  │
│  │              │  │              │  │            │  │
│  │ anthropic()  │  │ exec()       │  │ run()      │  │
│  │ openai()     │  │ read()       │  │ maxTurns   │  │
│  │ openrouter() │  │ write()      │  │ timeout    │  │
│  │              │  │ edit()       │  │ callbacks  │  │
│  └──────┬──────┘  └──────┬───────┘  └─────┬──────┘  │
│         │                │                 │         │
│         └────────────────┼─────────────────┘         │
│                          │                           │
└──────────────────────────┼───────────────────────────┘
                           │
              ┌────────────┼────────────┐
              ▼            ▼            ▼
         Anthropic     OpenAI     OpenRouter
           API          API         API
```

### Components

**Provider Adapter** — Translates between Arcwright's internal format and each provider's API. Handles auth, tool format differences, streaming.

**Tool Executor** — Runs tools in the local environment. Each tool is a function: receives args, returns a result string. Extensible — add custom tools by registering a function.

**Loop Controller** — Manages the message → response → tool → response cycle. Configurable limits (max turns, timeout, token budget). Emits events for logging/monitoring.

---

## API Surface (Proposed)

```typescript
interface ArcwrightConfig {
  model: string;                    // "anthropic/claude-sonnet-4-6"
  apiKey: string;                   // or resolved from env
  systemPrompt: string;             // agent's system prompt
  tools?: string[];                 // ["exec", "read", "write", "edit"]
  customTools?: Tool[];             // additional tool definitions
  message: string;                  // the task message
  cwd?: string;                     // working directory for exec/file tools
  maxTurns?: number;                // max tool-use rounds (default: 50)
  timeout?: number;                 // total timeout in seconds
  context?: ContextMessage[];       // additional system/user context
  onToolCall?: (tool, args) => void;  // callback for monitoring
  onMessage?: (message) => void;      // callback for streaming
}

interface ArcwrightResult {
  status: "completed" | "timeout" | "error" | "max_turns";
  output: string;                   // final assistant message
  toolCalls: ToolCall[];            // log of all tool calls made
  usage: { input: number; output: number; cost: number };
  turns: number;
  durationMs: number;
}

// Usage
const result = await arcwright.run(config);
```

---

## Relationship to Existing Stack

| Component | Current | With Arcwright |
|-----------|---------|----------------|
| Task management | AgentDeck UI + DB | Same |
| Agent config | OpenClaw config files | AgentDeck DB |
| Model selection | Per agent ID (fixed) | Per task/preset (runtime) |
| Agent runtime | OpenClaw gateway | Arcwright |
| Orchestration | orchestrate CLI + Lobster | Same |
| Pipeline definition | .lobster files | Same |
| Completion detection | Sentinel commits | Same |
| Chat (human ↔ AI) | OpenClaw | OpenClaw (unchanged) |

Arcwright replaces the **pipeline agent runtime** only. The human-facing chat experience stays on OpenClaw — that's where its channel integrations, session persistence, and conversation management shine.

---

## Status

**Concept stage.** This README captures the architecture and rationale. No code yet.

### First Milestone: Proof of Concept
- [ ] Anthropic provider adapter (messages API + tool_use)
- [ ] Tool executor (exec, read, write, edit)
- [ ] Agent loop controller
- [ ] Run a single builder agent on a real task
- [ ] Compare output quality vs OpenClaw-spawned agent

### Second Milestone: Integration
- [ ] Agent config from AgentDeck DB
- [ ] `orchestrate spawn` backend swap (OpenClaw → Arcwright)
- [ ] OpenRouter provider adapter
- [ ] Token/cost tracking

### Third Milestone: Production
- [ ] Timeout and error handling hardened
- [ ] Streaming output support
- [ ] Custom tool registration
- [ ] Multi-provider fallback
