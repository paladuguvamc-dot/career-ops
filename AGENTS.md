# Career-Ops — Multi-Agent Support

Career-ops works with multiple AI coding agents. Read the appropriate instructions file for your agent:

## Supported Agents

| Agent | Instructions File | Status |
|-------|------------------|--------|
| **Antigravity** (Google DeepMind) | `ANTIGRAVITY.md` | ✅ Primary |
| **Claude Code** (Anthropic) | `CLAUDE.md` | ✅ Fully supported |
| **Gemini CLI** (Google) | `GEMINI.md` | ✅ Fully supported |
| **OpenCode** | `CLAUDE.md` (shared) | ✅ Fully supported |
| **Codex** (OpenAI) | `CLAUDE.md` (shared) | 🔜 Coming soon |

## Key Points (All Agents)

- Reuse the existing modes, scripts, templates, and tracker flow — do not create parallel logic.
- Store user-specific customization in `config/profile.yml`, `modes/_profile.md`, or `article-digest.md` — never in `modes/_shared.md`.
- Never submit an application on the user's behalf.
- All `modes/*.md` files are shared across all agents.

## Agent-Specific Setup

- **Antigravity**: Open the career-ops directory in Antigravity. The `ANTIGRAVITY.md` file provides tool mappings for `browser_subagent`, `search_web`, `run_command`, etc.
- **Claude Code**: Run `claude` in the career-ops directory. `CLAUDE.md` is auto-loaded.
- **Gemini CLI**: Run `gemini` in the career-ops directory. `GEMINI.md` is auto-loaded. Commands in `.gemini/commands/`.
- **OpenCode**: Run `opencode` in the career-ops directory. Commands in `.opencode/commands/`.
- **Codex**: See `docs/CODEX.md` for Codex-specific setup.
