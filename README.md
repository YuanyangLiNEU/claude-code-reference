# Claude Code Source Reference

Teach Claude Code to learn from its own source code.

This project provides a `CLAUDE.md` snippet and file map that makes Claude Code consult its own production source when helping you with design decisions, prompt engineering, context management, and tool architecture.

## Why?

When you ask Claude Code for advice on building prompts, managing context, designing tools, or orchestrating agents — it gives you generic guidance. But Claude Code itself has already solved these problems in production. Its source contains battle-tested patterns for:

- **Prompt assembly** — How to structure system prompts with memoized sections and cache boundaries
- **Context management** — How to decide what stays in context vs. what gets compacted
- **Tool design** — How 45+ tools define schemas, permissions, and execution logic
- **Agent orchestration** — How sub-agents are spawned, briefed, and managed
- **Permission systems** — How layered permission models work in practice
- **MCP integration** — How external tool servers are discovered and connected

This project bridges the gap: instead of generic advice, Claude Code gives you recommendations grounded in how Anthropic's own engineers solved the same problems.

## What's Included

```
CLAUDE.md          # Drop-in snippet with behavioral instructions + file map
```

## Setup

### 1. Get the Claude Code source

The source was extracted from the npm source map (v2.1.88). Several mirrors exist:

```bash
git clone https://github.com/anthropics/claude-code.git ~/claude-code-source
```

### 2. Add the reference to your project

Copy the contents of `CLAUDE.md` from this repo into your project's `CLAUDE.md` (or `~/.claude/CLAUDE.md` for global access).

Update the path in the snippet to point to where you cloned the source:

```markdown
The Claude Code source at `~/claude-code-source/src/` is available as a production reference.
```

### 3. Use it

Just ask Claude Code questions where implementation details matter. It will automatically consult the source when the answer benefits from seeing how the real system works.

**Examples:**

- "How should I structure my system prompt for caching efficiency?"
- "What's a good pattern for tool permission checking?"
- "How does Claude Code handle context compaction?"
- "I'm building an agent system — how does Claude Code manage sub-agent delegation?"

## How It Works

The `CLAUDE.md` snippet does two things:

1. **Behavioral instruction** — Tells Claude Code when to consult the source (non-obvious patterns, real trade-offs, problems the team has already solved) and when to skip it (routine questions where general knowledge suffices).

2. **File map** — A topic-indexed reference so Claude Code knows exactly which files to read instead of searching the entire codebase.

## What It Doesn't Do

- It doesn't make Claude Code read the entire source on every question
- It doesn't cite the source for common patterns you'd find in any codebase
- It doesn't replace understanding — it surfaces the specific insight, trade-off, or constraint worth knowing

## File Map

| Topic | Key Files (relative to `src/`) |
|-------|-------------------------------|
| System Prompts | `constants/prompts.ts`, `constants/systemPromptSections.ts` |
| Context Assembly | `context.ts`, `utils/queryContext.ts` |
| Query Engine | `QueryEngine.ts`, `query.ts` |
| Tool System | `tools.ts`, `Tool.ts`, `tools/*/` |
| Agent System | `tools/AgentTool/` |
| Permissions | `hooks/useCanUseTool.tsx`, `types/permissions.ts` |
| API Client | `services/api/claude.ts` |
| Memory System | `memdir/`, `services/SessionMemory/` |
| Settings/Config | `utils/settings/` |
| MCP Integration | `services/mcp/`, `tools/MCPTool/` |
| Prompt Caching | `constants/prompts.ts`, `services/api/claude.ts` |
| Compact/Summarization | `services/compact/` |
| Commands | `commands.ts`, `commands/*/` |
| Skills/Plugins | `skills/`, `plugins/` |
| Message Types | `types/message.ts`, `utils/messages.ts` |
| State Management | `state/AppState.tsx`, `state/AppStateStore.ts` |
| Output/Rendering | `cli/print.ts`, `constants/outputStyles.ts` |
| User Input | `utils/processUserInput/` |
| History | `history.ts` |
| Hooks System | `utils/settings/types.ts`, `types/hooks.ts` |

## Contributing

Found a useful pattern in the source that should be in the file map? Open a PR.

## License

This project provides reference instructions only — no Claude Code source is included. The Claude Code source is property of Anthropic.
