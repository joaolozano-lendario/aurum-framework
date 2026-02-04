<div align="center">

<!-- Logo placeholder - replace with actual logo -->
```
     █████╗ ██╗   ██╗██████╗ ██╗   ██╗███╗   ███╗
    ██╔══██╗██║   ██║██╔══██╗██║   ██║████╗ ████║
    ███████║██║   ██║██████╔╝██║   ██║██╔████╔██║
    ██╔══██║██║   ██║██╔══██╗██║   ██║██║╚██╔╝██║
    ██║  ██║╚██████╔╝██║  ██║╚██████╔╝██║ ╚═╝ ██║
    ╚═╝  ╚═╝ ╚═════╝ ╚═╝  ╚═╝ ╚═════╝ ╚═╝     ╚═╝
```

# AURUM Framework

**Transform raw knowledge into structured intelligence. Automatically.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-3.5.0-blue.svg)](CHANGELOG.md)
[![Claude Code](https://img.shields.io/badge/Claude_Code-Compatible-blueviolet.svg)](https://claude.ai)

[Documentation](90-docs/) • [Quick Start](#quick-start) • [Architecture](#architecture) • [Contributing](CONTRIBUTING.md)

</div>

---

## What is AURUM?

AURUM is a **cognitive extraction system** that transforms unstructured content—transcripts, articles, books, podcasts, research papers—into connected, structured knowledge artifacts inside an Obsidian vault.

```
Your messy input → AURUM → Structured knowledge you can actually use
```

**It's not a linear pipeline.** It's a living cognitive organism with feedback loops:

```
Input → Extract → Normalize → Learn → Evolve → Document → (feedback) → Improve
```

---

## 30-Second Demo

```bash
# 1. Open in Claude Code
cd aurum-framework
claude

# 2. Start a session
/AURUM:tasks:run-routine
# Select: "Session"

# 3. Process any content
/refine
# Paste your content and watch AURUM extract:
# - Methodologies (step-by-step processes)
# - Frameworks (mental models)
# - Insights (atomic principles)
# - Content Ideas (derivative content)
```

**Result:** Structured artifacts with metadata, connections, and confidence scores—ready to use.

---

## Why AURUM?

<table>
<tr>
<td width="50%">

### The Problem

- You consume tons of content but retain little
- Notes become graveyards of unconnected ideas
- No system to extract actionable knowledge
- Manual organization doesn't scale
- Context is lost between sessions

</td>
<td width="50%">

### The Solution

- **Parallel extraction** with specialized agents
- **Automatic linking** between related concepts
- **Quality gates** ensure only valuable output
- **State persistence** maintains context across sessions
- **Meta-learning** improves the system over time

</td>
</tr>
</table>

---

## Features

| Feature | Description |
|---------|-------------|
| 🧠 **40 Specialized Agents** | 7-layer cognitive architecture with ~120k words of embedded expertise |
| 🔄 **8 Processing Modules** | Extraction, Normalization, Meta-Learning, Evolution, Documentation, Deep Mining, Packaging |
| ⚡ **Parallel Processing** | 4 extraction lenses run simultaneously for speed |
| 🚦 **24 Quality Gates** | Every output passes validation before delivery |
| 📊 **State Persistence** | `STATE.yaml` maintains consciousness across sessions |
| 🔗 **Auto-Linking** | Minimum 3 connections per artifact (enforced) |
| 📈 **Self-Improvement** | System proposes its own evolution via PRDs |
| 🎯 **Confidence Calibration** | Every claim includes confidence scores |

---

## Architecture

```mermaid
flowchart TB
    subgraph Input
        A[Raw Content]
    end

    subgraph "P0: Intake"
        B[source-decoder]
    end

    subgraph "P1: Decode"
        C[refinery-maestro]
    end

    subgraph "P2: Extract (Parallel)"
        D1[methodology-distiller]
        D2[framework-crystallizer]
        D3[insight-miner]
        D4[content-alchemist]
    end

    subgraph "P3: Synthesize"
        E[knowledge-weaver]
    end

    subgraph "P4: Crystallize"
        F[vault-engineer]
    end

    subgraph Output
        G[Structured Artifacts]
    end

    A --> B
    B -->|G0: Validate| C
    C -->|G1: Route| D1 & D2 & D3 & D4
    D1 & D2 & D3 & D4 -->|G2: Quality| E
    E --> F
    F -->|G3: Verify| G
```

### The 7-Layer Agent Architecture

Each of AURUM's 40 agents is built with:

1. **Knowledge Substrate** - What the agent knows
2. **Cognitive Processing** - How the agent thinks
3. **Execution Capabilities** - How the agent acts
4. **Personality Calibration** - Who the agent is
5. **Context Adaptation** - When the agent adjusts
6. **Meta-Cognitive Awareness** - Self-observation and bias detection
7. **Knowledge Base Integration** - Cross-agent coordination

---

## Quick Start

### Prerequisites

- [Claude Code CLI](https://claude.ai/claude-code) installed
- [Obsidian](https://obsidian.md/) (optional, for viewing)

### Installation

```bash
# Clone the repository
git clone https://github.com/joaolozano-lendario/aurum-framework.git
cd aurum-framework

# Copy configuration
cp config.example.yaml config.yaml

# Open in Claude Code
claude
```

### First Extraction

```bash
# Initialize session
/AURUM:tasks:run-routine
# → Select "Session"

# Process your first content
/refine
# → Paste any content (article, transcript, notes)
# → Approve the extraction plan
# → Review generated artifacts
```

---

## Modules Overview

| Module | Squad | Function | Key Agents |
|--------|-------|----------|------------|
| **Extraction** | Alpha | Extract knowledge from raw input | source-decoder, methodology-distiller, framework-crystallizer, insight-miner |
| **Normalizer** | Omega | Ensure vault consistency | normalizer, schema-enforcer, link-auditor |
| **Meta-Learning** | Sigma | Detect patterns across extractions | pattern-harvester, system-reflector |
| **Evolution** | Phoenix | Propose system improvements | evolution-architect |
| **Documentor** | Delta | Generate living documentation | doc-architect, doc-scribe |
| **Deep Miner** | Zeta | Mine external sources at scale | discovery-scout, harvest-collector |
| **Packaging** | Gamma | Export knowledge products | export-maestro, pill-forge |

---

## The 10 Laws

AURUM operates under strict principles:

| # | Law | Meaning |
|---|-----|---------|
| L01 | **Fidelity Above All** | Never distort the source |
| L02 | **Extraction Before Derivation** | Understand before creating |
| L03 | **Connection is Value** | Minimum 3 connections per artifact |
| L04 | **Calibrated Confidence** | Know what you know and don't know |
| L05 | **Minimum Viable Processing** | Don't process more than necessary |
| L06 | **Schema as Skeleton** | Structure enables emergence |
| L07 | **Track Everything** | Every decision reconstructible |
| L08 | **Evolve Incrementally** | Small, tested changes |
| L09 | **User Intent is Sacred** | User purpose overrides all |
| L10 | **Silence is Strength** | Better nothing than noise |

---

## Vault Structure

```
aurum-framework/
├── 00-inbox/              # Raw inputs awaiting processing
├── 20-methodologies/      # Extracted methodologies (MTH-*)
├── 21-frameworks/         # Crystallized frameworks (FWK-*)
├── 22-insights/           # Mined principles (INS-*)
├── 23-content-ideas/      # Content derivatives (CTI-*)
├── 24-connections/        # Synthesized connections (CON-*)
├── 30-pills/              # Knowledge pills for distribution
├── 40-meta/               # MOCs, logs, indexes
├── 60-meta-learning/      # Learning logs, patterns
├── 70-evolution/          # PRDs, changelog, roadmap
├── 70-templates/          # Artifact templates
├── 00-system/             # Agents, schemas, workflows
├── 90-docs/               # Living documentation
├── STATE.yaml             # System consciousness
├── CLAUDE.md              # System identity
└── config.yaml            # Configuration
```

---

## Comparison

| Feature | AURUM | Manual Notes | Generic AI |
|---------|-------|--------------|------------|
| Structured extraction | ✅ Multi-lens parallel | ❌ Manual | ⚠️ Single-pass |
| Quality enforcement | ✅ 24 gates | ❌ None | ❌ None |
| Knowledge connections | ✅ Auto-linked (3+ min) | ⚠️ Manual | ❌ None |
| State persistence | ✅ STATE.yaml | ❌ None | ⚠️ Limited |
| Self-improvement | ✅ PRD generation | ❌ None | ❌ None |
| Confidence tracking | ✅ Per-claim | ❌ None | ❌ None |
| Obsidian integration | ✅ Native | ✅ Native | ❌ Export needed |

---

## Commands Reference

### Quick Commands
```bash
/refine          # Full extraction pipeline
/status          # System status
/find            # Smart vault search
```

### By Module
```bash
# Extraction
/AURUM:tasks:extract         # Single lens extraction
/AURUM:tasks:synthesize      # Cross-vault synthesis

# Normalizer
/AURUM:tasks:normalize       # Normalize artifacts
/AURUM:tasks:audit-vault     # Full vault audit

# Meta-Learning
/AURUM:tasks:reflect         # Post-operation reflection
/AURUM:tasks:harvest-patterns # Detect patterns

# Evolution
/AURUM:tasks:propose-evolution # Generate improvement PRD
```

<details>
<summary>View all 56 commands</summary>

See [Commands Reference](90-docs/02-reference/commands.md) for the complete list.

</details>

---

## Configuration

```yaml
# config.yaml
owner:
  name: "Your Name"
  id: "your-github-username"

extraction:
  default_threshold: 7        # Minimum quality score (1-10)
  parallel_lenses: true       # Enable parallel extraction

normalization:
  auto_run: true              # Run after each extraction
  link_minimum: 3             # Minimum connections per artifact

meta_learning:
  pattern_threshold: 3        # Observations before pattern
  auto_reflect: true          # Auto-reflect after operations
```

---

## Roadmap

- [x] 40 agents with 7-layer architecture
- [x] 8 processing modules
- [x] 24 quality gates
- [x] Deep mining from external sources
- [ ] MCP server for external integrations
- [ ] Progressive memory for sessions
- [ ] Visual workflow builder
- [ ] Multi-language support

See [ROADMAP.md](70-evolution/ROADMAP.md) for details.

---

## Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Quick Contribution
```bash
# Fork and clone
git clone https://github.com/YOUR_USERNAME/aurum-framework.git

# Create feature branch
git checkout -b feature/your-feature

# Make changes and commit
git commit -m "feat: add your feature"

# Push and create PR
git push origin feature/your-feature
```

---

## Community

- [GitHub Discussions](https://github.com/joaolozano-lendario/aurum-framework/discussions) - Questions and ideas
- [Issues](https://github.com/joaolozano-lendario/aurum-framework/issues) - Bug reports and features

---

## License

MIT License - see [LICENSE](LICENSE) for details.

---

<div align="center">

**AURUM Framework v3.5.0**

*"Every input contains gold. Extract it."*

Built with [Claude Code](https://claude.ai/claude-code) • Designed for [Obsidian](https://obsidian.md/)

</div>
