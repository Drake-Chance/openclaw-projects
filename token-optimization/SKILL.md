---
name: token-optimization
description: Reduce OpenClaw API costs by 90%+ through proven optimization tactics. Use when context is growing large, costs are rising, or building multi-agent architectures. Covers file size rules, memory search protocols, subagent delegation, batch API usage, and context hygiene to prevent expensive token waste.
---

# Token Optimization

Proven tactics that reduced production costs from $480/day to $12/day (97.5% reduction).

## Core Problem

**Large files and tool outputs in main loop context = expensive burns.**

Example incident: Loading a 90KB file into Sonnet main loop cost $20 in under an hour.

## Quick Start

### Pre-Action Checklist (Run Before Every Task)

Answer these three questions:

1. **Scale check:** >5 files, >10KB content, or recursive operations?
2. **Complexity check:** Deep reasoning, multi-step analysis, or refactoring?
3. **Duration check:** >3 tool calls or >2 minutes?

**If ANY answer is YES → Spawn subagent. Don't do it in main loop.**

### File Size Rules (HARD LIMITS)

Before reading ANY file:

```powershell
# Check size first
Get-Item "file.txt" | Select-Object Length
```

- **<5KB:** Safe for main loop
- **5-20KB:** Warning — consider grep/head or subagent
- **>20KB:** BLOCKED — must use subagent or extraction script

### Memory Search Protocol

**NEVER** read `memory/*.md` files directly:

1. **Search first:** `memory_search -query "relevant keywords"`
2. **Get specific lines:** `memory_get -path "memory/file.md" -from 10 -lines 20`
3. **Never load full files** into context

## Model Tiers

| Agent | Model | Cost | Use For |
|-------|-------|------|---------|
| Main loop | Sonnet 4.5 | $3/$15 MTok | Chat, planning, simple tasks |
| Subagents | Opus 4.6 | $5/$25 MTok | Deep work, large files |
| Batch API | Opus 4 | $2.50/$12.50 MTok | Async work (24h max) |
| Cron jobs | Gemini 3 Pro | Free | Background tasks |

**Keep main loop cheap. Delegate heavy work.**

## Delegation Triggers (AUTO-DELEGATE)

Spawn subagent when:

- "Analyze entire..." / "List all..." for >50 files
- Any file >10KB
- Multi-file refactoring or cross-file analysis
- Browser automation (>3 actions)
- Research requiring >3 sources
- Data processing/transformation
- Code review or security audit

## Tool Output Rules

If exec/process output >5KB:

1. Save to temp file: `command > temp-output.txt`
2. Summarize key points (3-5 bullets max)
3. Include file path for user review
4. **NEVER paste full output** into response

## Context Hygiene

- Keep responses brief (every token stays in context)
- Don't dump raw config/schema/JSON — summarize
- Never call `gateway config.get` or `config.schema` in main loop
- Use tree files for project structure (don't scan recursively)

## Complete Guide

For full details including:

- Cost breakdown and real examples
- Batch API workflow
- Emergency brake rules
- Safety scripts (safe-read.ps1, file-size-check.ps1)
- Subagent best practices
- What gets expensive fast

See **[references/complete-guide.md](references/complete-guide.md)**

## Bottom Line

**Main loop = expensive. Keep it small.**

- Search, don't read
- Check size, don't assume  
- Delegate heavy work
- Summarize, don't echo
- Brief replies, not essays
