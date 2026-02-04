---
type: documentation
section: overview
title: "Getting Started with AURUM"
created: 2026-02-03
generated_by: system
---

# Getting Started with AURUM

> Your first 5 minutes with the Cognitive Refinery

## Prerequisites

- Claude Code CLI installed
- This repository cloned
- Obsidian (optional, for vault viewing)

## First Session

### 1. Start Session Routine

```bash
/AURUM:tasks:run-routine
# Select: Session
```

This reads STATE.yaml and shows current system status.

### 2. Run Your First Extraction

```bash
/AURUM:tasks:refine
```

You'll be prompted to:
1. Provide content (paste text or file path)
2. Choose extraction mode (LITE recommended for first run)
3. Approve the routing plan
4. Wait for extraction to complete

### 3. Check Results

```bash
/AURUM:tasks:check-status
```

See your new artifacts in:
- `20-methodologies/` - Extracted processes
- `21-frameworks/` - Extracted models
- `22-insights/` - Extracted principles
- `23-content-ideas/` - Content ideas

### 4. Normalize (Optional)

```bash
/AURUM:tasks:normalize
# Select: Last extraction
```

Validates and fixes any issues in your new artifacts.

### 5. Reflect (Optional)

```bash
/AURUM:tasks:reflect
# Select: Last operation
```

Captures learnings from the extraction for system improvement.

## Quick Reference

| Want to... | Use... |
|------------|--------|
| Extract knowledge | `/AURUM:tasks:refine` |
| Check vault health | `/AURUM:tasks:normalize` |
| See what you have | `/AURUM:tasks:browse-vault` |
| Find something | `/find {query}` |
| Check system status | `/status` |

## Next Steps

- Read [[architecture]] to understand how AURUM works
- Try [[extraction]] guide for advanced extraction options
- Explore [[commands]] for full command reference

---

*Welcome to your second brain.*
