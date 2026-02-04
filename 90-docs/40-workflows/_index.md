---
type: doc-index
category: workflows
doc_version: "1.0.0"
system_version: "3.2.0"
last_updated: "2026-02-03"
generated_by: "doc-scribe"
---

# AURUM Workflows Documentation

> Pipelines executáveis que orquestram agents e gates.

## Overview

O AURUM define 6 workflows principais, cada um com pipeline, agents e gates específicos.

## Main Workflows

### 1. Extraction Pipeline

```
INPUT
  │
  ├──► [1.1] Read STATE.yaml
  ├──► [1.2] Load Knowledge Base (KB WIRING)
  ├──► [1.3] Get user input
  │
  ▼
┌─────────────────────────────────────────────────────────────────────┐
│ G-MODE: ANATOMISTA MODE SELECTION                                   │
│   [LITE] Direct extraction                                          │
│   [FULL] 6-layer structural analysis                                │
│   [TRANSFER] Apply existing anatomy to outputs                      │
└─────────────────────────────────────────────────────────────────────┘
  │
  ▼
┌─────────────────────────────────────────────────────────────────────┐
│ P0: INTAKE                          Agent: source-decoder           │
└─────────────────────────────────────────────────────────────────────┘
  │
  ▼
┌─────────────────────────────────────────────────────────────────────┐
│ G0: SOURCE VALIDATION               density >= 5?                   │
└─────────────────────────────────────────────────────────────────────┘
  │
  ▼
┌─────────────────────────────────────────────────────────────────────┐
│ P1: DECODE                          Agent: refinery-maestro         │
└─────────────────────────────────────────────────────────────────────┘
  │
  ▼
┌─────────────────────────────────────────────────────────────────────┐
│ G1: ROUTING APPROVAL                user approves plan              │
└─────────────────────────────────────────────────────────────────────┘
  │
  ▼
┌─────────────────────────────────────────────────────────────────────┐
│ P2: EXTRACT (PARALLEL)              4 Lenses via Task tool          │
│   ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐           │
│   │methodology│ │ framework │ │  insight  │ │  content  │           │
│   │ distiller │ │crystallize│ │   miner   │ │ alchemist │           │
│   └─────┬─────┘ └─────┬─────┘ └─────┬─────┘ └─────┬─────┘           │
│         └─────────────┴───────┬─────┴─────────────┘                 │
│                               ▼                                     │
│                    ┌──────────────────────┐                         │
│                    │ AGGREGATOR (maestro) │                         │
│                    └──────────────────────┘                         │
└─────────────────────────────────────────────────────────────────────┘
  │
  ▼
G2 ──► P3 (knowledge-weaver) ──► P4 (vault-engineer) ──► G3 ──► P5
```

**Trigger:** `/AURUM:tasks:refine`
**Duration:** Single session
**Output:** Artifacts in 20-24/

---

### 2. Normalization Pipeline

```
N0 (Scan) ──► GN0 ──► N1 (Diagnose) ──► N2 (Fix) ──► GN1 ──► N3 (Report) ──► GN2 ──► N4 (Update)
```

**Trigger:** `/AURUM:tasks:normalize`
**Modes:**
- Post-extraction (automatic)
- Manual (on-demand)
- Weekly (scheduled)
- Pre-synthesis (before major synthesis)

**Output:** Health score, fixes applied

---

### 3. Meta-Learning Pipeline

```
ML0 (Scope) ──► ML1 (Gather) ──► GML0 ──► ML2 (Analyze) ──► ML3 (Capture) ──► GML1 ──► UPDATE
```

**Trigger:** `/AURUM:tasks:reflect`
**Analysis:** 5 Whys causal chain
**Output:** Learning logs (EL-*)

---

### 4. Evolution Pipeline

```
E0 (Trigger) ──► E1 (Analyze) ──► GE0 ──► E2 (Draft PRD) ──► GE1 ──► SUBMIT
```

**Trigger:** `/AURUM:tasks:propose-evolution`
**Requirements:** Evidence from meta-learning
**Output:** PRD documents

---

### 5. Documentation Pipeline

```
D0 (Scope) ──► GD0 ──► D1 (Scan) ──► D2 (Generate) ──► GD1 ──► D3 (Index) ──► D4 (Validate) ──► GD2
```

**Trigger:** `/AURUM:tasks:generate-docs`
**Output:** Documentation in 90-docs/

---

### 6. AL Processing Pipeline

```
AL-P0 (Classify) ──► AL-G0 ──► AL-P1 (Extract) ──► AL-P2 (Template) ──► AL-P3 (Vault) ──► AL-P4 (TODO sync)
```

**Trigger:** `/AURUM:tasks:al-refine`
**Classification:** Reunião, Oferta, Conteúdo Alan, Newsletter, Task
**Output:** AL/ namespace, TODO.md sync

---

## Handoff Protocol

Cada transição de fase gera um handoff estruturado:

```yaml
handoff:
  id: "HO-{from_agent}-{to_agent}-{timestamp}"
  from_agent: "{agent name}"
  to_agent: "{agent name}"
  phase_transition: "P{n} → P{n+1}"
  extraction_id: "{EXT-YYYYMMDD-SEQ}"
  payload:
    files: [...]
    metrics: {...}
  gate_result:
    gate: "G{n}"
    decision: "PASS | FAIL | PARTIAL"
    reason: "{justification}"
  timestamp: "{ISO timestamp}"
```

**Logged to:** `40-meta/handoff-log.md`

---

## Quality Gates

### Extraction Gates

| Gate | Question | Criteria |
|------|----------|----------|
| G0 | Input worth processing? | density >= 5 |
| G1 | Plan correct? | user approval |
| G2 | Quality sufficient? | yield >= threshold |
| G3 | Output valid? | all checks pass |

### Normalizer Gates

| Gate | Question | Criteria |
|------|----------|----------|
| GN0 | Scope valid? | non-empty |
| GN1 | Fixes applied? | verified |
| GN2 | Report complete? | score calculated |

### Meta-Learning Gates

| Gate | Question | Criteria |
|------|----------|----------|
| GML0 | Enough data? | >= 1 operation |
| GML1 | Learning valid? | factual, causal |

### Evolution Gates

| Gate | Question | Criteria |
|------|----------|----------|
| GE0 | Feasible? | tech OK, laws OK |
| GE1 | PRD complete? | all sections |

### Documentation Gates

| Gate | Question | Criteria |
|------|----------|----------|
| GD0 | Scope valid? | target exists |
| GD1 | Generated OK? | files created |
| GD2 | Quality OK? | coverage >= target |

---

## Routines

### Session Routine

```
1. Read STATE.yaml
2. Check interrupted operations
3. Vault pulse check
4. Display ready state
```

**Trigger:** Session start
**Command:** `/AURUM:tasks:run-routine` (Session)

### Post-Extraction Routine

```
1. Quick normalization (schema + links)
2. Log operation to 40-meta/extraction-log.md
3. Log handoffs to 40-meta/handoff-log.md
4. Capture learning via system-reflector
5. Update STATE.yaml
6. Check thresholds
```

**Trigger:** After /AURUM:tasks:refine

### Weekly Routine

```
1. Full vault audit
2. Pattern harvest
3. Reflection synthesis
4. Evolution review
5. Gap analysis
6. Generate weekly digest
```

**Trigger:** Manual or scheduled
**Command:** `/AURUM:tasks:run-routine` (Weekly)

---

## Related Documentation

- [[10-modules/_index]] - Modules documentation
- [[20-agents/_index]] - Agents documentation
- [[30-commands/_index]] - Commands documentation

---
*Generated by AURUM Documentor Module | 2026-02-03*
