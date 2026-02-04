# Reddit Launch Posts

## r/ObsidianMD

**Title:** I built a cognitive extraction system that turns any content into structured Obsidian notes (40 AI agents, quality gates, auto-linking)

**Body:**

After months of my Obsidian vault becoming a note graveyard, I built AURUM - a "cognitive refinery" that actually extracts usable knowledge from content.

**What it does:**
- Takes any input (transcripts, articles, podcasts)
- Runs it through 40 specialized AI agents
- Outputs structured artifacts: Methodologies, Frameworks, Insights, Content Ideas
- Auto-links everything (minimum 3 connections per note, enforced)
- Maintains vault health scoring

**How it's different from AI chat:**
- Specialized agents vs general purpose (methodology-distiller knows HOW to extract processes)
- Quality gates at every step (nothing ships without validation)
- Persistent state across sessions (STATE.yaml remembers context)
- Native Obsidian integration (frontmatter, wiki-links, tags)

**Technical highlights:**
- Runs on Claude Code CLI
- 7-layer agent architecture
- 24 quality gates
- Parallel extraction (4 lenses simultaneously)
- Self-evolution (system proposes its own improvements)

**Open source:** https://github.com/joaolozano-lendario/aurum-framework

Looking for feedback from fellow Obsidian power users. What knowledge extraction patterns have worked for you?

---

## r/PKMS

**Title:** Cognitive refinery: How I stopped my second brain from becoming a note graveyard

**Body:**

My PKM system had a problem: I was great at capturing, terrible at connecting.

Notes went in, rarely came out. Related ideas lived in isolation. Every "weekly review" became archaeology.

So I built AURUM - an AI-powered extraction system that enforces the practices I couldn't maintain manually.

**Core philosophy:**
- Connection is value (enforced minimum 3 links)
- Extraction before derivation (understand, then create)
- Silence is strength (better nothing than noise)
- Calibrated confidence (every claim has a confidence score)

**What extraction looks like:**
1. Paste any content (transcript, article, notes)
2. System analyzes and proposes extraction plan
3. Parallel processing by 4 specialized agents
4. Quality gates validate each output
5. Artifacts deposited with auto-connections

**Results:**
- Vault health scoring (know when things are getting messy)
- Pattern detection across extractions
- System self-improvement via PRDs

Open source, runs on Claude Code: https://github.com/joaolozano-lendario/aurum-framework

Would love to discuss with other PKM enthusiasts. What does your extraction process look like?

---

## r/ClaudeAI

**Title:** Built a 40-agent cognitive system on Claude Code - lessons learned from the architecture

**Body:**

Sharing my experience building AURUM, a knowledge extraction system using Claude Code's agent capabilities.

**Architecture decisions:**

**1. Agent specialization beats generalization**
- 40 agents, each ~3k words of embedded expertise
- methodology-distiller only extracts processes
- insight-miner only identifies atomic principles
- Result: much better output than general prompts

**2. Quality gates are non-negotiable**
- 24 gates throughout the pipeline
- If G2 (extraction quality) fails, system stops
- Uncomfortable but necessary for trust

**3. 7-layer agent architecture**
- Knowledge (what it knows)
- Cognitive (how it thinks)
- Execution (how it acts)
- Personality (who it is)
- Context (when it adjusts)
- Meta-cognitive (self-awareness)
- Integration (cross-agent coordination)

**4. State persistence via YAML**
- STATE.yaml maintains "consciousness"
- Survives across sessions
- Enables multi-step workflows

**Challenges:**
- Context management across parallel agents
- Balancing thoroughness vs token usage
- Maintaining consistency across 40 agent definitions

Code: https://github.com/joaolozano-lendario/aurum-framework

Happy to deep-dive on any architectural decisions!
