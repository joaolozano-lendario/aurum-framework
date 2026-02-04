---
type: documentation
section: overview
title: "AURUM Architecture"
created: 2026-02-03
generated_by: system
source: "CLAUDE.md, agents/*.md"
---

# AURUM Architecture

> 7-Layer Cognitive Architecture with 18 State-of-Art Agents

## Overview

AURUM (Cognitive Refinery) is a **living cognitive organism** that:
- Extracts knowledge from raw inputs using 4 parallel lenses
- Normalizes artifacts for vault consistency
- Learns from its own operations (meta-learning)
- Evolves through evidence-based proposals
- Documents itself continuously

## 7-Layer Cognitive Architecture

Every AURUM agent implements this 7-layer stack:

```
┌─────────────────────────────────────────────────────────────────┐
│ Layer 7: Knowledge Base Integration                             │
│   Cross-agent knowledge, handoff protocols, external sources    │
├─────────────────────────────────────────────────────────────────┤
│ Layer 6: Meta-Cognitive Awareness                               │
│   Self-observation, bias detection, learning from errors        │
├─────────────────────────────────────────────────────────────────┤
│ Layer 5: Context Adaptation                                     │
│   Mode switching, context-aware behavior                        │
├─────────────────────────────────────────────────────────────────┤
│ Layer 4: Personality Calibration                                │
│   Style, values, communication patterns                         │
├─────────────────────────────────────────────────────────────────┤
│ Layer 3: Execution Capabilities                                 │
│   Decision trees, tool usage, output generation                 │
├─────────────────────────────────────────────────────────────────┤
│ Layer 2: Cognitive Processing                                   │
│   Reasoning patterns, heuristics, causal analysis               │
├─────────────────────────────────────────────────────────────────┤
│ Layer 1: Knowledge Substrate                                    │
│   Domain expertise, thought leaders, pattern libraries          │
└─────────────────────────────────────────────────────────────────┘
```

## 5 Squads

### Squad Alpha (Extraction)
**Mission:** Extract knowledge from raw inputs

| Agent | Role | Inspiration |
|-------|------|-------------|
| refinery-maestro | Orchestrator | Forte + Munger + Bush |
| source-decoder | Input normalization | Shannon + Miller |
| methodology-distiller | Extract processes | Drucker + Dalio |
| framework-crystallizer | Extract models | Osterwalder + Christensen |
| insight-miner | Extract principles | Kahneman + Klein |
| content-alchemist | Derive content ideas | Kleon + Sivers |
| knowledge-weaver | Connect artifacts | Bush + Luhmann |
| vault-engineer | Write to vault | Knuth + Fowler |

### Squad Omega (Normalization)
**Mission:** Maintain vault health and consistency

| Agent | Role |
|-------|------|
| normalizer | Orchestrate validation |
| schema-enforcer | Validate frontmatter |
| link-auditor | Check link integrity |

### Squad Sigma (Meta-Learning)
**Mission:** Learn from system operations

| Agent | Role |
|-------|------|
| system-reflector | Capture learnings |
| pattern-harvester | Detect patterns |
| reflexion-engine | Double-loop learning |

### Squad Phoenix (Evolution)
**Mission:** Evolve the system based on evidence

| Agent | Role |
|-------|------|
| evolution-architect | Design improvements |

### Squad Delta (Documentation)
**Mission:** Generate living documentation

| Agent | Role |
|-------|------|
| doc-architect | Design doc structure |
| doc-auditor | Verify quality |
| doc-scribe | Generate content |
| log-chronicler | Maintain logs |

## Extraction Pipeline

```
INPUT → P0(decode) → G0 → P1(route) → G1 → P2(extract) → G2 → P3(synthesize) → P4(crystallize) → G3 → P5(deliver)
```

### Phases
- **P0:** Source normalization (source-decoder)
- **P1:** Routing plan (refinery-maestro)
- **P2:** Parallel extraction (4 lenses)
- **P3:** Connection synthesis (knowledge-weaver)
- **P4:** Vault writing (vault-engineer)
- **P5:** State update and delivery

### Gates
- **G0:** Source validation (density >= 5?)
- **G1:** Routing approval (user confirms plan)
- **G2:** Quality check (yield >= threshold?)
- **G3:** Output validation (all artifacts valid?)

## Knowledge Base

All agents share access to:
- `00-system/knowledge/core/extraction-methodology.yaml`
- `00-system/knowledge/core/anti-patterns.yaml`
- `00-system/knowledge/core/gate-definitions.yaml`
- `00-system/knowledge/core/glossary.yaml`

## State Management

Single source of truth: `STATE.yaml`

Tracks:
- Current session state
- Extraction metrics
- Vault health
- Learning counts
- PRD status

---

*See [[agents]] for full agent specifications*
*See [[gates]] for gate definitions*
