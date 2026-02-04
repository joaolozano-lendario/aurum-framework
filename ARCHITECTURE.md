# AURUM Architecture

> Deep dive into the cognitive architecture powering AURUM Framework.

## Overview

AURUM is built on three foundational principles:

1. **Agents are specialists** - Each agent has deep expertise in one domain
2. **Pipelines are workflows** - Phases and gates ensure quality flow
3. **State is persistent** - Context survives across sessions

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           AURUM ARCHITECTURE                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌──────────────┐    ┌──────────────┐    ┌──────────────┐                 │
│   │    INPUT     │───▶│   PIPELINE   │───▶│    OUTPUT    │                 │
│   │              │    │              │    │              │                 │
│   │ - Raw text   │    │ - 8 Modules  │    │ - Artifacts  │                 │
│   │ - Documents  │    │ - 40 Agents  │    │ - STATE.yaml │                 │
│   │ - URLs       │    │ - 24 Gates   │    │ - Logs       │                 │
│   └──────────────┘    └──────────────┘    └──────────────┘                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## The 7-Layer Agent Architecture

Each of AURUM's 40 agents is constructed with seven cognitive layers:

### Layer 1: Knowledge Substrate
**What the agent KNOWS**

- Domain expertise and foundational knowledge
- Embedded thought leaders (e.g., Tiago Forte for PKM, Charlie Munger for mental models)
- ~3,000 words of curated knowledge per agent

### Layer 2: Cognitive Processing
**HOW the agent THINKS**

- Mental models for decision-making
- Reasoning patterns and heuristics
- Problem-solving approaches

### Layer 3: Execution Capabilities
**HOW the agent ACTS**

- Core functions and procedures
- Tool integrations (Read, Write, Edit, etc.)
- Output specifications

### Layer 4: Personality Calibration
**WHO the agent IS**

- Voice and communication style
- Confidence expression patterns
- Interaction preferences

### Layer 5: Context Adaptation
**WHEN the agent ADJUSTS**

- Mode switching based on input type
- Quality threshold adjustments
- Resource allocation decisions

### Layer 6: Meta-Cognitive Awareness
**Self-observation and bias detection**

- Known biases and blind spots
- Self-correction mechanisms
- Quality self-assessment

### Layer 7: Knowledge Base Integration
**Cross-agent coordination**

- Handoff protocols
- Shared knowledge access
- Inter-agent contracts

---

## Module Architecture

### 1. Extraction Module (Squad Alpha)

The core knowledge extraction pipeline.

```
P0: INTAKE          P1: DECODE         P2: EXTRACT (Parallel)
┌──────────┐       ┌──────────┐       ┌──────────────────────────────┐
│ source-  │──G0──▶│ refinery-│──G1──▶│ methodology  │ framework    │
│ decoder  │       │ maestro  │       │ distiller    │ crystallizer │
└──────────┘       └──────────┘       │──────────────┼──────────────│
                                      │ insight      │ content      │
                                      │ miner        │ alchemist    │
                                      └──────────────┴──────────────┘
                                                 │
                                                G2
                                                 │
P5: DELIVER        P4: CRYSTALLIZE    P3: SYNTHESIZE
┌──────────┐       ┌──────────┐       ┌──────────┐
│ Artifacts│◀──G3──│ vault-   │◀──────│knowledge-│
│ + STATE  │       │ engineer │       │ weaver   │
└──────────┘       └──────────┘       └──────────┘
```

**Agents:**
- `source-decoder`: Normalizes input, detects format, calculates density
- `refinery-maestro`: Routes to appropriate lenses, orchestrates extraction
- `methodology-distiller`: Extracts step-by-step processes
- `framework-crystallizer`: Identifies mental models and structures
- `insight-miner`: Mines atomic principles and "aha" moments
- `content-alchemist`: Generates derivative content ideas
- `knowledge-weaver`: Synthesizes connections across extractions
- `vault-engineer`: Formats and places artifacts in vault

### 2. Normalizer Module (Squad Omega)

Ensures vault consistency and health.

```
N0: SCOPE          N1: SCAN           N2: FIX
┌──────────┐       ┌──────────┐       ┌──────────┐
│ Define   │─GN0──▶│ schema-  │──────▶│ auto-fix │
│ targets  │       │ enforcer │       │ + report │
└──────────┘       │ link-    │       └──────────┘
                   │ auditor  │              │
                   └──────────┘             GN1
                                             │
                        N4: REPORT     N3: VERIFY
                        ┌──────────┐   ┌──────────┐
                        │ Health   │◀──│ Validate │
                        │ score    │   │ fixes    │
                        └──────────┘   └──────────┘
```

**Health Score Calculation:**
```
HEALTH = schema(25%) + links(20%) + tags(15%) + connections(15%)
       + folders(10%) + mocs(5%) + naming(5%) + duplicates(5%)

Target: >= 80/100
```

### 3. Meta-Learning Module (Squad Sigma)

Detects patterns across extractions.

```
ML0: GATHER        ML1: ANALYZE       ML2: PATTERN
┌──────────┐       ┌──────────┐       ┌──────────┐
│ Collect  │─GML0─▶│ system-  │──────▶│ pattern- │
│ evidence │       │ reflector│       │ harvester│
└──────────┘       └──────────┘       └──────────┘
                                             │
                                           GML1
                                             │
                        ML4: UPDATE    ML3: VALIDATE
                        ┌──────────┐   ┌──────────┐
                        │ Knowledge│◀──│ 3+ obs   │
                        │ base     │   │ required │
                        └──────────┘   └──────────┘
```

**Pattern Detection Requirements:**
- Minimum 3 observations before pattern declaration
- Cross-source validation required
- Confidence scoring mandatory

### 4. Evolution Module (Squad Phoenix)

Proposes and tracks system improvements.

```
E0: EVIDENCE       E1: DRAFT          E2: VALIDATE
┌──────────┐       ┌──────────┐       ┌──────────┐
│ Gather   │──────▶│ evolution│─GE0──▶│ Feasible │
│ patterns │       │ architect│       │ + aligned│
└──────────┘       └──────────┘       └──────────┘
                                             │
                                           GE1
                                             │
                        E4: TRACK      E3: FINALIZE
                        ┌──────────┐   ┌──────────┐
                        │ ROADMAP  │◀──│ PRD      │
                        │ CHANGELOG│   │ complete │
                        └──────────┘   └──────────┘
```

### 5. Deep Miner Module (Squad Zeta)

Autonomous external knowledge harvesting.

```
DM-P0: DISCOVER    DM-P1: PLAN        DM-P2: HARVEST (Parallel)
┌──────────┐       ┌──────────┐       ┌──────────────────────────┐
│discovery-│─DM-G0▶│ Plan     │─DM-G1▶│ Source 1 │ Source 2 │...│
│ scout    │       │ targets  │       │ harvest- │ harvest- │   │
└──────────┘       └──────────┘       │ collector│ collector│   │
                                      └──────────┴──────────┴───┘
                                                 │
                                              DM-G2
                                                 │
DM-P5: REPORT      DM-P4: INTEGRATE   DM-P3: SYNTHESIZE
┌──────────┐       ┌──────────┐       ┌──────────┐
│ Mining   │◀DM-G3─│ Vault    │◀──────│ Cross-   │
│ report   │       │ merge    │       │ source   │
└──────────┘       └──────────┘       └──────────┘
```

---

## Gate System

Gates are non-negotiable checkpoints (Law L06).

### Gate Categories

| Category | Gates | Purpose |
|----------|-------|---------|
| Extraction | G0, G1, G2, G3 | Quality control for extraction |
| Normalization | GN0, GN1, GN2 | Vault health maintenance |
| Meta-Learning | GML0, GML1 | Pattern validation |
| Evolution | GE0, GE1 | PRD quality assurance |
| Documentation | GD0, GD1, GD2 | Documentation coverage |
| Deep Mining | DM-G0, DM-G1, DM-G2, DM-G3 | External source quality |
| Packaging | GP0, GP1 | Export quality |

### Gate Behavior

```
IF gate.passes:
    CONTINUE to next phase
ELSE IF gate.partial:
    CONTINUE with reduced scope + flag
ELSE:
    ABORT or RETRY based on gate type
```

---

## State Management

### STATE.yaml Structure

```yaml
identity:
  name: "AURUM"
  version: "3.5.0"

session:
  current: "SESSION-20260204-001"
  started: "2026-02-04T10:00:00Z"

metrics:
  total_extractions: 42
  total_artifacts: 156
  vault_health: 87

last_action:
  type: "extraction"
  id: "EXT-20260204-001"
  timestamp: "2026-02-04T11:30:00Z"

pending:
  normalizations: []
  reflections: ["EXT-20260204-001"]
```

### State Update Protocol

1. **Read** STATE.yaml at session start
2. **Update** after each significant operation
3. **Log** all changes to `40-meta/state-log.md`
4. **Verify** integrity on session close

---

## Handoff Protocol

Inter-agent communication follows a strict contract:

```yaml
handoff:
  id: "HO-{from}-{to}-{timestamp}"
  from_agent: "source-decoder"
  to_agent: "refinery-maestro"
  phase_transition: "P0 → P1"
  extraction_id: "EXT-20260204-001"
  payload:
    files: ["00-inbox/raw/input.md"]
    metrics:
      density_score: 7
      word_count: 2500
  gate_result:
    gate: "G0"
    decision: "PASS"
    reason: "Density 7 >= threshold 5"
  timestamp: "2026-02-04T10:30:00Z"
```

---

## Vault Structure

```
aurum-framework/
├── 00-inbox/              # Input staging area
│   ├── raw/               # Unprocessed inputs
│   └── processing/        # Currently being processed
│
├── 20-methodologies/      # Step-by-step processes
├── 21-frameworks/         # Mental models
├── 22-insights/           # Atomic principles
├── 23-content-ideas/      # Derivative content
├── 24-connections/        # Cross-artifact synthesis
│
├── 30-pills/              # Exportable knowledge pills
├── 31-skills/             # Exportable skills
├── 32-asteroids/          # Micro-content pieces
│
├── 40-meta/               # System metadata
│   ├── MOC-*.md           # Maps of Content
│   ├── extraction-log.md  # Extraction history
│   ├── handoff-log.md     # Inter-agent handoffs
│   └── state-log.md       # State changes
│
├── 60-meta-learning/      # System learning
│   ├── logs/              # Learning logs (EL-*)
│   └── patterns/          # Detected patterns (PAT-*)
│
├── 70-evolution/          # System evolution
│   ├── prds/              # Product Requirement Docs
│   ├── ROADMAP.md         # Future plans
│   └── CHANGELOG.md       # Version history
│
├── 70-templates/          # Artifact templates
├── 00-system/             # Core system files
│   ├── agents/            # 40 agent definitions
│   ├── contracts/         # Inter-agent contracts
│   ├── knowledge/         # Knowledge bases
│   ├── schemas/           # Validation schemas
│   └── workflows/         # Pipeline definitions
│
├── 90-docs/               # Documentation
│
├── STATE.yaml             # System consciousness
├── CLAUDE.md              # System identity
└── config.yaml            # User configuration
```

---

## Extension Points

### Adding New Agents

1. Create agent file in `00-system/agents/`
2. Follow 7-layer template
3. Define handoff contracts
4. Add to squad roster
5. Update CLAUDE.md metrics

### Adding New Commands

1. Create command in `.claude/commands/AURUM/tasks/`
2. Follow LIVE command template
3. Define gate requirements
4. Test with `/AURUM:tasks:check-status`

### Adding New Gates

1. Define gate in relevant workflow
2. Specify pass/fail/partial criteria
3. Document in CLAUDE.md
4. Add to gate registry

---

*AURUM Architecture v3.5.0*
