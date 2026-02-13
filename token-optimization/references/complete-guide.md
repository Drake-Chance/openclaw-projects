# OpenClaw Token Optimization Guide

**Problem:** Lost $20 in under an hour due to loading large files into context. Here's how we fixed it.

---

## Core Architecture

### Model Tiers
- **Main loop:** Sonnet 4.5 ($3/$15 per MTok) — user chat, planning, simple tasks
- **Heavy work:** Opus 4.6 via subagents ($5/$25 per MTok) — deep work, large file processing
- **Batch API:** Opus 4 ($2.50/$12.50 per MTok) — 50% off for async work (24h max)
- **Background:** Gemini 3 Pro (free) — cron jobs, monitoring
- **Heartbeat:** Qwen 3 8B (free, local) — status checks

**Key Rule:** Keep main loop cheap. Delegate expensive work to subagents.

---

## Pre-Action Checklist (Run Before EVERY Task)

1. **Scale check:** >5 files, >10KB content, or recursive operations?
2. **Complexity check:** Deep reasoning, multi-step analysis, or refactoring?
3. **Duration check:** >3 tool calls or >2 minutes?

**If ANY answer is YES → Spawn subagent. Don't do it in main loop.**

---

## File Size Rules (HARD LIMITS)

### Before Reading ANY File:
```powershell
# Check size first
Get-Item "file.txt" | Select-Object Length

# OR use guardian script
.\safe-read.ps1 -Path "file.txt"
```

### Limits:
- **<5KB:** Safe for main loop
- **5-20KB:** Warning — consider grep/head or subagent
- **>20KB:** BLOCKED — must use subagent or extraction script

### What to Do When Blocked:
```powershell
# Option 1: Grep for specific content
Select-String -Path "file.txt" -Pattern "ERROR|CRITICAL"

# Option 2: Read first N lines
Get-Content "file.txt" -Head 50

# Option 3: Delegate to subagent
sessions_spawn -task "Process file.txt and summarize key findings"

# Option 4: Write extraction script
# Create PowerShell to pull only relevant sections
```

---

## Memory Search Protocol

### MANDATORY: Search Before Reading
**NEVER** read `memory/*.md` files directly. Always:

1. **Search first:** `memory_search -query "relevant keywords"`
2. **Get specific lines:** `memory_get -path "memory/file.md" -from 10 -lines 20`
3. **Never load full files** into context

### Example:
```
❌ WRONG: read memory/api-keys.md
✅ RIGHT: memory_search "stripe api keys" → memory_get memory/api-keys.md -from 15 -lines 5
```

---

## Tool Output Rules

### If exec/process Output >5KB:
1. **Save to temp file:** `command > temp-output.txt`
2. **Summarize key points:** 3-5 bullets max
3. **Include file path** for user to review if needed
4. **NEVER paste full output** into response

### Example:
```powershell
# Wrong
git log --all > output.txt
<paste 10KB of git history>

# Right
git log --all > output.txt
# Summarize: "50 commits in past week, 3 authors, last commit: 'fix auth bug'"
```

---

## Context Hygiene

### Keep Responses Brief
**Every token in your reply stays in context for future turns.**

- Don't dump raw config/schema/JSON
- Summarize findings, don't echo them back
- Avoid repeating yourself across messages

### Never Call These in Main Loop:
- `gateway config.get` or `config.schema` (use grep or subagent)
- Full memory file reads (use memory_search)
- Recursive directory scans (use tree files or subagent)

---

## Subagent Best Practices

### When to Delegate (AUTO-DELEGATE):
- "Analyze entire..." or "List all..." for >50 files
- Any file >10KB
- Multi-file refactoring
- Browser automation (>3 actions)
- Research requiring >3 sources
- Data processing/transformation
- Code review or security audit

### How to Delegate:
```javascript
sessions_spawn({
  task: "Read SUBAGENT-RULES.md and follow optimization rules strictly.\n\n[YOUR TASK HERE]",
  label: "neo",
  runTimeoutSeconds: 600
})
```

### CRITICAL: Never Inline Secrets
**Tell subagent to search memory, don't paste the actual key:**
```
❌ WRONG: "Use this Stripe key: sk_live_abc123..."
✅ RIGHT: "Search memory for 'Stripe secret key' and use it"
```

---

## Emergency Brake Rules

### If You Catch Yourself About To:
- Read a file without checking size → **STOP**, use safe-read.ps1
- Paste >5KB of tool output → **STOP**, save to file and summarize
- Process batch results in main loop → **STOP**, spawn subagent

### Then:
1. Acknowledge the violation
2. Explain what you almost did
3. Present the correct approach

---

## Token Budget Per Message

### Target: <20k input tokens per turn

### How to Stay Under:
- memory_search first, always
- File size checks before reads
- Summarize tool outputs
- Use tree files for project structure
- Delegate large tasks to subagents
- Keep responses concise

---

## Batch API Workflow (50% Cost Savings)

### Use When:
- Multi-file work not needed immediately
- Code review/audit
- Large dataset processing
- Research with >5 files
- Any work that can wait 1-24 hours

### Scripts:
```powershell
# 1. Create requests
.\batch-create-request.ps1 -Tasks @(
    "Task 1",
    "Task 2"
) -OutputFile requests.jsonl

# 2. Submit
.\batch-api-submit.ps1 -RequestsFile requests.jsonl

# 3. Poll for completion
.\batch-api-poll.ps1 -BatchId batch_abc123

# 4. Get results
.\batch-api-get.ps1 -BatchId batch_abc123
```

---

## Cost Breakdown (What We Avoided)

| Scenario | Input Tokens | Cost (Sonnet) |
|----------|-------------|---------------|
| Normal message | ~20k | $0.06 |
| Message with 90KB file | ~110k | $0.33 |
| 5-6 such messages | ~600k | ~$1.80 |
| Plus compactions | - | ~$2-3 |
| **Total per hour** | - | **~$20** |

**At this rate:** $20/hour = $480/day if unchecked

---

## Safety Scripts

### 1. safe-read.ps1
Hard blocks reads over 5KB (configurable). Forces decision: summarize, grep, or delegate.

```powershell
# Usage
.\safe-read.ps1 -Path "file.txt"
.\safe-read.ps1 -Path "large-file.txt" -Force  # Override if needed
```

### 2. file-size-check.ps1
Quick check returns OK/WARNING/BLOCKED. Run BEFORE any file read.

```powershell
# Usage
.\file-size-check.ps1 -Path "file.txt"

# Exit codes:
# 0 = OK (<5KB)
# 1 = WARNING (5-20KB)
# 2 = BLOCKED (>20KB)
```

---

## What Gets Expensive Fast

1. **Loading large files** — 90KB file = ~30k tokens
2. **Repeating context** — Every tool output stays in history
3. **Config dumps** — gateway config.get can be huge
4. **Recursive scans** — directory listings with >50 files
5. **Batch result processing** — 10 audit reports = 90KB+

---

## Quick Wins

1. ✅ **memory_search before reading** — 90% smaller context
2. ✅ **File size checks** — Catch before damage
3. ✅ **Subagent delegation** — Heavy work at 40% savings (Opus subagent vs Sonnet main loop burnout)
4. ✅ **Batch API** — Non-urgent work at 50% off
5. ✅ **Brief responses** — Less accumulation over time
6. ✅ **Tree files** — Pre-generated project structure summaries
7. ✅ **Grep/head** — Extract only what's needed

---

## Real Example: What Changed

### BEFORE (Cost: ~$20/hour)
```
1. Run batch API audit (10 results)
2. Read entire 90KB JSONL into main loop
3. Process all results in expensive Sonnet context
4. Repeat for multiple files
```

### AFTER (Cost: ~$0.50/hour)
```
1. Run batch API audit (10 results)
2. Check file size: 90KB → BLOCKED
3. Spawn NEO subagent to process and summarize
4. NEO returns 3-bullet summary (<1KB)
5. Main loop stays clean
```

**Savings: 97.5% cost reduction on that operation**

---

## Bottom Line

**Main loop = expensive. Keep it small.**
- Search, don't read
- Check size, don't assume
- Delegate heavy work
- Summarize, don't echo
- Brief replies, not essays

**These rules turned $480/day into $12/day.**
