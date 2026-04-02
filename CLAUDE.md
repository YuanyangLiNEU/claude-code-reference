# Claude Code Source Reference

The Claude Code source at `~/claude-code-source/src/` is a production codebase worth consulting when:

- You're building something the Claude Code team has already shipped (prompt assembly, context windowing, tool orchestration, agent delegation, permission models, MCP integration)
- The answer depends on how the system actually behaves, not how it's documented
- A design decision has real trade-offs and seeing how a production system handled them would sharpen the recommendation

Skip it when general software engineering knowledge is sufficient. When referencing the source, call out the specific insight — the trade-off, the constraint, the pattern — not just "this is how they did it."

## File Map

All paths relative to `src/`.

| Topic | Key Files |
|-------|-----------|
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
