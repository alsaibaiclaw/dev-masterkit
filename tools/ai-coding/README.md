# AI Coding Tools — Curated

## The Big Three

### Claude Code
- **Best for:** Complex refactoring, multi-file changes, reasoning
- **Strengths:** Context understanding, follows instructions precisely
- **Weaknesses:** Slower than Cursor, no inline diff UI
- **Setup:** `pip install anthropic-cli` or via Cursor/VS Code extension
- **Cost:** ~$0.015-0.03 per 1K tokens (varies by model)
- **Verdict:** Best for architectural work and "think deeply" tasks

### Cursor
- **Best for:** Daily coding, inline completions, quick iterations
- **Strengths:** Speed, diff UI, tab-to-complete, Composer for multi-file
- **Weaknesses:** Can be too aggressive with suggestions, context limits
- **Setup:** cursor.com, free tier available
- **Cost:** Pro $20/mo, unlimited slow requests + 500 fast/mo
- **Verdict:** Best daily driver for most developers

### GitHub Copilot
- **Best for:** Inline suggestions, boilerplate, repetitive code
- **Strengths:** Deep IDE integration, fast, understands your codebase style
- **Weaknesses:** Less capable for complex reasoning, requires good prompts
- **Setup:** VS Code extension or JetBrains plugin
- **Cost:** $10/mo individual, $19/mo business
- **Verdict:** Good augmentation, not replacement for thinking

## Specialized Tools

### Context Bridge (ours!)
- **Best for:** Persistent codebase context across AI sessions
- **What:** MCP server with knowledge graph for sub-millisecond code queries
- **When:** When AI keeps re-reading the same files
- **Repo:** https://github.com/hussain-alsaibai/context-bridge

### Ollama
- **Best for:** Local model running, no API costs
- **What:** Run Llama, Mistral, CodeLlama locally
- **When:** Privacy matters, cost control, offline work
- **Setup:** `curl -fsSL https://ollama.com/install.sh | sh`
- **Cost:** $0 (uses your hardware)

### Continue.dev
- **Best for:** Open-source alternative to Copilot
- **What:** Free, extensible AI coding assistant
- **When:** Budget constraints, customization needs
- **Setup:** VS Code extension

## Model Selection Guide

| Task | Best Model | Why |
|------|-----------|-----|
| Complex architecture | Claude Opus / GPT-5.2 | Deep reasoning |
| Daily coding | Claude Sonnet / Kimi K2.6 | Speed + smarts |
| Quick completions | Cursor-fast / Copilot | Speed |
| Code review | Claude Sonnet 4.6 | Catches subtle bugs |
| Debugging | Claude Opus / Grok-4 | Pattern matching |
| Refactoring | Claude Sonnet | Consistent style |
| Security audit | Claude Opus | Thorough, careful |
| Documentation | GPT-5.2 / Sonnet | Clear prose |
| Regex/one-liners | Kimi K2.6 | Pattern recognition |

## Cost Optimization

1. **Use cheaper models for simple tasks** — Don't burn Opus on boilerplate
2. **Cache context** — Use Context Bridge or similar to avoid re-reading files
3. **Batch requests** — Group small tasks into single prompts
4. **Use local models** — Ollama for simple completions
5. **Monitor spend** — Track daily costs, set alerts

## Dead Tools (Removed from Active List)

- Tabnine — Outperformed by Copilot/Cursor
- Replit Ghostwriter — Discontinued
- Amazon CodeWhisperer — Rebranded to Q, less capable
- Codeium — Good but Cursor is better integrated

**Last updated:** 2026-06-20
**Verified by:** Production use across 15+ projects
