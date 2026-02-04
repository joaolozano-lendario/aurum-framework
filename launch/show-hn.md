# Show HN: AURUM - Cognitive extraction system that turns raw content into structured knowledge

**Title:** Show HN: AURUM - Cognitive extraction system that turns raw content into structured knowledge

**URL:** https://github.com/joaolozano-lendario/aurum-framework

---

## First Comment (Post immediately after submission)

Hi HN! I built AURUM because I was drowning in content but starving for actionable knowledge.

**The problem:** We all consume tons of articles, podcasts, transcripts, and research. Most of it disappears into note graveyards - written once, never connected, eventually forgotten.

**The solution:** AURUM is a cognitive refinery that runs on Claude Code. It uses 40 specialized agents to extract:
- **Methodologies** - Step-by-step processes
- **Frameworks** - Mental models and structures
- **Insights** - Atomic principles and "aha" moments
- **Content ideas** - Derivative content opportunities

Every artifact gets automatically linked (minimum 3 connections, enforced), validated through quality gates, and integrated into an Obsidian vault.

**Key technical decisions:**
- 7-layer agent architecture (~120k words of embedded expertise)
- 24 quality gates - nothing ships without validation
- Parallel extraction - 4 lenses run simultaneously
- STATE.yaml persistence - system maintains consciousness across sessions
- Self-evolution - the system proposes its own improvements via PRDs

**What makes it different from ChatGPT/Claude chat:**
- Specialized agents vs general-purpose chat
- Enforced structure vs freeform output
- Quality gates vs "ship whatever"
- Persistent state vs session amnesia
- Auto-linking vs manual organization

**Trade-offs I made:**
- Requires Claude Code CLI (not web-based)
- Obsidian-native (not tool-agnostic)
- Opinionated structure (not infinitely flexible)
- Prioritizes precision over volume

**Future plans:**
- MCP server for external integrations
- Visual workflow builder
- Progressive memory for sessions

Would love feedback from anyone building knowledge systems or working with AI agents. What patterns have you found useful?

---

## Backup First Comment (If first gets flagged)

Built this because my notes were a graveyard. AURUM uses 40 specialized agents + 24 quality gates to extract structured knowledge from any content into Obsidian.

Key insight: specialized agents with enforced connections beat general-purpose chat for knowledge work.

Tech: Claude Code CLI, 7-layer agent architecture, parallel extraction, persistent state via YAML.

Happy to discuss the architecture or trade-offs!
