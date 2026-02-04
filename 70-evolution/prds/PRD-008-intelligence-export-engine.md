# PRD-008: AURUM Intelligence Export Engine

> **Status:** COMPLETE
> **Author:** Squad Architect (Critical Analysis Review)
> **Date:** 2026-02-03
> **Priority:** HIGH
> **Type:** SYSTEM EVOLUTION
> **Source:** HANDOFF-20260203-PRD008-EXECUTION.md + HANDOFF-20260203-PRD008-INTELLIGENCE-EXPORT.md
> **Predecessor:** PRD-007 (Squad Architecture Evolution - COMPLETE)
> **Version:** 2.0 (post-critical-analysis revision)

---

## Executive Summary

AURUM e uma refinaria de conhecimento que extrai, normaliza, aprende e evolui. Porem, todo conhecimento refinado fica preso dentro do vault em formato de artifacts (INS-*, FWK-*, MTH-*, CTI-*). PRD-008 adiciona uma **camada de exportacao** (Squad Gamma) que transforma artifacts internos em 3 formatos injetaveis:

- **PILLS** - Capsulas atomicas de conhecimento injetaveis em contexto de IAs
- **SKILLS** - Scripts de acao executavel derivados de metodologias
- **ASTEROIDS** - Micro-impactos de conhecimento de alto impacto

A implementacao e **100% aditiva** (zero modificacoes em codigo existente), **opt-in** (/refine continua funcionando sem packaging), e **scoped** (distribuicao externa deferida para PRD-009).

**Scope:** Packaging only (P6). Distribution (P7) deferida.

```
                          +---------------+
        SOURCES --------->|    AURUM      |
                          |   REFINERY    |
                          +-------+-------+
                                  |
                   +--------------+--------------+
                   v              v              v
            +----------+   +----------+   +----------+
            |  PILLS   |   |  SKILLS  |   | ASTEROIDS|
            | INS+FWK  |   | MTH+PAT  |   |   CTI    |
            | -> inject |   | -> exec  |   | -> impact|
            +----------+   +----------+   +----------+
                   |              |              |
                   v              v              v
               30-pills/     31-skills/    32-asteroids/
```

---

## Problem Statement

### Situacao Atual

```yaml
current_state:
  system_version: "3.3.0"
  health_score: 95

  strong:
    - "Extraction pipeline P0-P5 fully operational"
    - "34 agents across 6 squads, all 7-layer compliant"
    - "185 artifacts extracted and organized"
    - "18 gates, 18 handoffs, 12 contracts"
    - "Pill schema exists (knowledge-pill.schema.yaml, 300 lines)"
    - "30-pills/ directory structure exists"

  gap:
    - "Knowledge stays TRAPPED inside vault as raw artifacts"
    - "No mechanism to transform artifacts into injectable formats"
    - "No standardized export formats for external consumption"
    - "INS/FWK/MTH/CTI are descriptive, not actionable/injectable"
    - "No commands for packaging or pill creation"
    - "Skill and asteroid schemas dont exist"
    - "No lifecycle management for exported knowledge"

  tech_debt:
    - "Squad Zeta (15 agents) has 0 contracts"
    - "CLAUDE.md growing in cognitive load"
    - "Only 1 workflow file (main-workflow.yaml)"
```

### Situacao Desejada

```yaml
target_state:
  system_version: "3.4.0"
  health_score: ">= 95 (no regression)"

  new_capabilities:
    - "3 export formats: Pills, Skills, Asteroids"
    - "Squad Gamma (4 agents) handling all packaging"
    - "Dedicated orchestrator (export-maestro) for packaging pipeline"
    - "4 new commands for packaging operations"
    - "Lifecycle management for all export formats"
    - "Base export schema for consistency across formats"
    - "Opt-in integration with /refine pipeline"

  architecture:
    squads: 7  # +1 Gamma
    agents: 38  # +4 (export-maestro, pill-forge, skill-smith, asteroid-belt)
    gates: 20  # +2 (GP0, GP1)
    handoffs: 20  # +2 (HO-rm-em, HO-em-transformers)
    contracts: 16  # +4 (1 per new agent)
    commands: 47  # +4 (/package, /create-pill, /create-skill, /package-status)
    pipeline: "P0-P5 + opt-in P6"

  preserved:
    - "Pipeline P0-P5 untouched"
    - "All 34 existing agents untouched"
    - "All 12 existing contracts untouched"
    - "All 18 existing gates untouched"
    - "All 18 existing handoffs untouched"
    - "/refine works without packaging (opt-in preserved)"
```

---

## Critical Analysis Applied

> Esta versao do PRD incorpora 12 issues identificados na analise critica do handoff original.

| # | Issue | Severidade | Resolucao Aplicada |
|---|-------|-----------|-------------------|
| 1 | Commander role miscast (pill-forge) | HIGH | Criado export-maestro como orchestrator dedicado |
| 2 | Premature distribution layer | HIGH | P7/distributor/context-matcher deferidos para PRD-009 |
| 3 | Agent bloat (5 agents) | MEDIUM | Reduzido para 4 agents com responsabilidades claras |
| 4 | Inflated line requirements (800 all) | MEDIUM | Minimums por role: orchestrator 800+, transformer 500+, specialist 400+ |
| 5 | Naming conflict (SKILL vs skill) | MEDIUM | Mantido SKILL com disambiguation documentada (ver Risk #5) |
| 6 | No commands defined | HIGH | 4 commands definidos (/package, /create-pill, /create-skill, /package-status) |
| 7 | Pill lifecycle missing | MEDIUM | Lifecycle definido: draft->active->deprecated->archived |
| 8 | Gate ID inconsistency (GX0) | LOW | Removido GX0 (distribution deferred), usando GP0/GP1 |
| 9 | Contract debt (Zeta has 0) | LOW | Registrado como tech debt, nao bloqueia PRD-008 |
| 10 | Testing strategy absent | MEDIUM | 3 test cases concretos definidos no EPIC-4 |
| 11 | Schema consistency risk | MEDIUM | Base export schema criado (shared fields across formats) |
| 12 | CLAUDE.md cognitive load | LOW | Secao slim (15 linhas max), detalhes em knowledge files |

### Decisoes de Design

| Decisao | Alternativa Rejeitada | Rationale |
|---------|----------------------|-----------|
| export-maestro como commander | pill-forge como commander | Separation of concerns: orquestracao != transformacao |
| 4 agents (nao 5) | 5 agents com distributor | L05: nao existe target de distribuicao. Defer. |
| P6 only (sem P7) | P6 + P7 distribution | L10: nao produzir infra para zero targets |
| Minimums por role | 800 flat | Quality over padding. Transformer != orchestrator |
| Base schema compartilhado | 3 schemas independentes | DRY. Campos comuns extraidos. |
| Lifecycle states | Sem lifecycle | Pills sem lifecycle = orphans inevitaveis |
| 4 commands explicitos | Zero (opt-in only) | Sem comando = sem usabilidade |

---

## Project Structure

```
+-------------------------------------------------------------------------------------------------------------+
|                              PRD-008 PROJECT HIERARCHY                                                       |
+-------------------------------------------------------------------------------------------------------------+
|                                                                                                               |
|  PRD-008: Intelligence Export Engine                                                                          |
|  |                                                                                                            |
|  +-- EPIC-1: Foundation & Schemas (P0)                                                                        |
|  |   +-- STORY-1.1: Directory Structure                                                                       |
|  |   |   +-- TASK-1.1.1: Create 30-pills/ subdirectories                                                      |
|  |   |   +-- TASK-1.1.2: Create 31-skills/ with _registry.yaml                                                |
|  |   |   +-- TASK-1.1.3: Create 32-asteroids/ with _registry.yaml                                             |
|  |   |                                                                                                        |
|  |   +-- STORY-1.2: Export Schemas                                                                             |
|  |   |   +-- TASK-1.2.1: Create base-export-schema.yaml (shared fields)                                       |
|  |   |   +-- TASK-1.2.2: Validate existing knowledge-pill.schema.yaml against base                             |
|  |   |   +-- TASK-1.2.3: Create knowledge-skill.schema.yaml (extends base)                                    |
|  |   |   +-- TASK-1.2.4: Create knowledge-asteroid.schema.yaml (extends base)                                 |
|  |   |                                                                                                        |
|  |   +-- STORY-1.3: Knowledge Files & Rules                                                                   |
|  |   |   +-- TASK-1.3.1: Create packaging-rules.yaml (transform rules)                                        |
|  |   |   +-- TASK-1.3.2: Create export-lifecycle.yaml (state machine)                                          |
|  |   |   +-- TASK-1.3.3: Create artifact-to-export-mapping.yaml (source->target)                               |
|  |   |                                                                                                        |
|  |   Checkpoint SC_FND_001: All schemas valid, folders exist, rules defined                                    |
|  |                                                                                                            |
|  +-- EPIC-2: Squad Gamma - Packaging Agents (P0)                                                              |
|  |   +-- STORY-2.1: export-maestro (Orchestrator)                                                              |
|  |   |   +-- TASK-2.1.1: Design orchestration logic for packaging pipeline                                     |
|  |   |   +-- TASK-2.1.2: Implement 7-layer agent (800+ lines)                                                  |
|  |   |   +-- TASK-2.1.3: Validate against SC_AGT_001                                                           |
|  |   |                                                                                                        |
|  |   +-- STORY-2.2: pill-forge (Transformer)                                                                   |
|  |   |   +-- TASK-2.2.1: Implement 7-layer agent (500+ lines)                                                  |
|  |   |   +-- TASK-2.2.2: Validate against SC_AGT_001                                                           |
|  |   |                                                                                                        |
|  |   +-- STORY-2.3: skill-smith (Transformer)                                                                  |
|  |   |   +-- TASK-2.3.1: Implement 7-layer agent (500+ lines)                                                  |
|  |   |   +-- TASK-2.3.2: Validate against SC_AGT_001                                                           |
|  |   |                                                                                                        |
|  |   +-- STORY-2.4: asteroid-belt (Specialist)                                                                 |
|  |   |   +-- TASK-2.4.1: Implement 7-layer agent (400+ lines)                                                  |
|  |   |   +-- TASK-2.4.2: Validate against SC_AGT_001                                                           |
|  |   |                                                                                                        |
|  |   Checkpoint SC_AGT_ALL: All 4 agents pass SC_AGT_001                                                      |
|  |                                                                                                            |
|  +-- EPIC-3: Integration & Commands (P1)                                                                       |
|  |   +-- STORY-3.1: Contracts                                                                                  |
|  |   |   +-- TASK-3.1.1: Create contract-export-maestro.md                                                     |
|  |   |   +-- TASK-3.1.2: Create contract-pill-forge.md                                                         |
|  |   |   +-- TASK-3.1.3: Create contract-skill-smith.md                                                        |
|  |   |   +-- TASK-3.1.4: Create contract-asteroid-belt.md                                                      |
|  |   |                                                                                                        |
|  |   +-- STORY-3.2: Handoffs & Gates                                                                          |
|  |   |   +-- TASK-3.2.1: Add HO-rm-em handoff (refinery-maestro -> export-maestro)                             |
|  |   |   +-- TASK-3.2.2: Add HO-em-tf handoff (export-maestro -> transformers)                                 |
|  |   |   +-- TASK-3.2.3: Add GP0 gate (Packaging Input Validation)                                             |
|  |   |   +-- TASK-3.2.4: Add GP1 gate (Package Quality Gate)                                                   |
|  |   |                                                                                                        |
|  |   +-- STORY-3.3: Commands                                                                                   |
|  |   |   +-- TASK-3.3.1: Create /package command (batch packaging post-extraction)                              |
|  |   |   +-- TASK-3.3.2: Create /create-pill command (single artifact -> pill)                                  |
|  |   |   +-- TASK-3.3.3: Create /create-skill command (single artifact -> skill)                                |
|  |   |   +-- TASK-3.3.4: Create /package-status command (show packaging state)                                  |
|  |   |                                                                                                        |
|  |   +-- STORY-3.4: Pipeline Integration                                                                       |
|  |   |   +-- TASK-3.4.1: Add post-hook option in /refine for packaging                                         |
|  |   |   +-- TASK-3.4.2: Add packaging section to config.yaml                                                   |
|  |   |                                                                                                        |
|  |   Checkpoint SC_INT_001: All contracts valid, handoffs wired, commands functional                            |
|  |                                                                                                            |
|  +-- EPIC-4: Documentation, Testing & Validation (P1)                                                          |
|  |   +-- STORY-4.1: Documentation Updates                                                                      |
|  |   |   +-- TASK-4.1.1: Update STATE.yaml (aditivo - add Gamma squad + packaging module)                       |
|  |   |   +-- TASK-4.1.2: Update CLAUDE.md (slim section, 15 lines max)                                          |
|  |   |   +-- TASK-4.1.3: Update agents/_index.md (add Squad Gamma section)                                      |
|  |   |   +-- TASK-4.1.4: Update config.yaml (add packaging section)                                             |
|  |   |                                                                                                        |
|  |   +-- STORY-4.2: Testing                                                                                    |
|  |   |   +-- TASK-4.2.1: Test /refine without packaging (no regression)                                         |
|  |   |   +-- TASK-4.2.2: Test /create-pill from existing INS artifact                                           |
|  |   |   +-- TASK-4.2.3: Test /package after mock extraction batch                                              |
|  |   |                                                                                                        |
|  |   +-- STORY-4.3: Final Validation                                                                           |
|  |   |   +-- TASK-4.3.1: Run *validate-squad gamma                                                              |
|  |   |   +-- TASK-4.3.2: Generate before/after metrics report                                                    |
|  |   |   +-- TASK-4.3.3: Update PRD-008 status to COMPLETE                                                      |
|  |   |                                                                                                        |
|  |   Checkpoint SC_VAL_001: All tests pass, squad validates, metrics meet targets                               |
|  |                                                                                                            |
+-------------------------------------------------------------------------------------------------------------+
```

---

## EPIC-1: Foundation & Schemas (P0)

### Overview

```yaml
epic:
  id: "EPIC-1"
  title: "Foundation & Schemas"
  priority: P0
  status: "READY"
  owner: "squad-architect"

  objective: |
    Criar toda a infraestrutura de base antes de qualquer agent:
    1. Directory structure para os 3 formatos de exportacao
    2. Base schema compartilhado + 2 novos schemas (skill, asteroid)
    3. Knowledge files com regras de transformacao e lifecycle

  success_criteria:
    - "Todas pastas existem com _registry.yaml"
    - "base-export-schema.yaml define campos compartilhados"
    - "knowledge-skill.schema.yaml e knowledge-asteroid.schema.yaml validados"
    - "packaging-rules.yaml define mappings artifact -> export"
    - "export-lifecycle.yaml define state machine"

  dependencies: []

  stories: 3
  tasks: 10
```

---

### STORY-1.1: Directory Structure

```yaml
story:
  id: "STORY-1.1"
  title: "Directory Structure"
  epic: "EPIC-1"
  priority: P0
  status: "READY"

  as_a: "System operator"
  i_want: "Organized storage for all 3 export formats"
  so_that: "Pills, skills, and asteroids have clear homes with registries"

  tasks: 3
```

#### TASK-1.1.1: Create 30-pills/ subdirectories

```yaml
task:
  id: "TASK-1.1.1"
  story: "STORY-1.1"
  title: "Create 30-pills/ subdirectories"
  type: "infrastructure"
  priority: P0
  status: "READY"

  description: |
    30-pills/ already exists with _registry.yaml.
    Add missing subdirectories for common domains.
    Verify _registry.yaml structure is valid.

  actions:
    - "Glob 30-pills/ to audit existing structure"
    - "Verify _registry.yaml exists and is valid YAML"
    - "Create missing domain subdirectories if needed"

  output:
    structure: |
      30-pills/
        _registry.yaml
        copywriting/
        marketing/
        productivity/
        sales/
        pkm/

  depends_on: []
```

#### TASK-1.1.2: Create 31-skills/ with _registry.yaml

```yaml
task:
  id: "TASK-1.1.2"
  story: "STORY-1.1"
  title: "Create 31-skills/ with _registry.yaml"
  type: "infrastructure"
  priority: P0
  status: "READY"

  description: |
    Create the skills directory structure from scratch.
    Skills are executable scripts derived from MTH-* and PAT-* artifacts.

  actions:
    - "Create 31-skills/ directory"
    - "Create 31-skills/_registry.yaml with header and empty entries"
    - "Create domain subdirectories matching 30-pills/ pattern"

  output:
    structure: |
      31-skills/
        _registry.yaml
        productivity/
        marketing/
        pkm/

  registry_template: |
    # Skills Registry - AURUM Intelligence Export Engine
    # Auto-updated by skill-smith agent
    version: "1.0.0"
    updated_at: null
    total_skills: 0
    skills: []

  depends_on: []
```

#### TASK-1.1.3: Create 32-asteroids/ with _registry.yaml

```yaml
task:
  id: "TASK-1.1.3"
  story: "STORY-1.1"
  title: "Create 32-asteroids/ with _registry.yaml"
  type: "infrastructure"
  priority: P0
  status: "READY"

  description: |
    Create the asteroids directory structure from scratch.
    Asteroids are micro-impact knowledge units from CTI-* artifacts.

  actions:
    - "Create 32-asteroids/ directory"
    - "Create 32-asteroids/_registry.yaml with header and empty entries"
    - "Create domain subdirectories"

  output:
    structure: |
      32-asteroids/
        _registry.yaml
        copywriting/
        marketing/
        content/

  depends_on: []
```

---

### STORY-1.2: Export Schemas

```yaml
story:
  id: "STORY-1.2"
  title: "Export Schemas"
  epic: "EPIC-1"
  priority: P0
  status: "READY"

  as_a: "Agent developer"
  i_want: "Consistent schemas across all 3 export formats"
  so_that: "Pill-forge, skill-smith, and asteroid-belt produce structurally valid outputs"

  design_decision: |
    CRITICAL: Create a base-export-schema.yaml with shared fields (id, type, domain,
    core, injection, metadata) then extend for each format. This avoids schema drift
    and ensures consistency. (Issue #11 from critical analysis)

  tasks: 4
```

#### TASK-1.2.1: Create base-export-schema.yaml

```yaml
task:
  id: "TASK-1.2.1"
  story: "STORY-1.2"
  title: "Create base-export-schema.yaml (shared fields)"
  type: "design"
  priority: P0
  status: "READY"

  description: |
    Extract common fields from knowledge-pill.schema.yaml into a base schema.
    All 3 export formats (pill, skill, asteroid) MUST extend this base.
    This is the DRY principle applied to schemas.

  actions:
    - "Read 00-system/schemas/knowledge-pill.schema.yaml"
    - "Extract common fields: id, type, domain, version, core, injection, metadata"
    - "Write base-export-schema.yaml with shared structure"
    - "Add lifecycle_state field (Issue #7)"

  output:
    file: "00-system/schemas/base-export-schema.yaml"
    sections:
      - identification: "id, type, domain, version"
      - core: "name, one_liner, source"
      - injection: "trigger, context_required, activation_mode, priority"
      - lifecycle: "state (draft|active|deprecated|archived), created_at, updated_at, deprecated_at"
      - metadata: "confidence, last_validated, used_by_agents, provenance, usage_stats"
      - quality_gate: "Base quality requirements"

  lifecycle_states: |
    LIFECYCLE STATE MACHINE:

    draft -----> active -----> deprecated -----> archived
      |            |               |
      |            +-> active      +-> active (revalidated)
      |                (updated)
      +-> deleted (never published)

    Transitions:
    - draft -> active:       Quality gate passes (SC_PILL_001 / SC_SKILL_001 / SC_AST_001)
    - active -> active:      Source artifact updated, pill revalidated
    - active -> deprecated:  Source contradicted, superseded, or stale (>180 days)
    - deprecated -> active:  Revalidated with updated content
    - deprecated -> archived: Permanently retired
    - draft -> deleted:      Abandoned before publishing

  depends_on: []
```

#### TASK-1.2.2: Validate existing knowledge-pill.schema.yaml

```yaml
task:
  id: "TASK-1.2.2"
  story: "STORY-1.2"
  title: "Validate existing pill schema against base"
  type: "validation"
  priority: P0
  status: "BLOCKED"

  description: |
    Ensure the existing knowledge-pill.schema.yaml (300 lines) aligns with
    the new base-export-schema.yaml. Add lifecycle_state field if missing.
    Do NOT break existing structure - only add missing fields.

  actions:
    - "Read 00-system/schemas/knowledge-pill.schema.yaml"
    - "Compare fields with base-export-schema.yaml"
    - "Add lifecycle_state field if missing"
    - "Add reference to base schema"
    - "Validate YAML syntax"

  modification_scope: "ADDITIVE ONLY - no existing fields removed or renamed"

  depends_on: ["TASK-1.2.1"]
```

#### TASK-1.2.3: Create knowledge-skill.schema.yaml

```yaml
task:
  id: "TASK-1.2.3"
  story: "STORY-1.2"
  title: "Create knowledge-skill.schema.yaml"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  description: |
    Create the skill schema extending base-export-schema.yaml.
    Skills are EXECUTABLE knowledge derived from MTH-* (methodologies)
    and PAT-* (patterns). They differ from pills in having:
    - Explicit preconditions and postconditions
    - Step-by-step execution script
    - Rollback instructions
    - Input/output definitions

  output:
    file: "00-system/schemas/knowledge-skill.schema.yaml"

  schema_spec: |
    # Extends: base-export-schema.yaml
    skill:
      # From base: id, type, domain, version, core, injection, lifecycle, metadata

      id:
        pattern: "SKILL-{TYPE}-{DOMAIN}-YYYYMMDD-SEQ"
        example: "SKILL-WRK-productivity-20260203-001"

      type:
        enum: ["workflow", "procedure", "checklist", "automation"]
        descriptions:
          workflow: "Multi-step process with decision points (100-200 lines)"
          procedure: "Linear step sequence (50-100 lines)"
          checklist: "Verification list (30-60 lines)"
          automation: "Scriptable routine (50-150 lines)"

      # SKILL-SPECIFIC FIELDS
      execution:
        preconditions:
          description: "What must be true before executing"
          type: "array"
          required: true
        steps:
          description: "Ordered execution steps"
          type: "array"
          min_items: 3
          required: true
        postconditions:
          description: "What should be true after executing"
          type: "array"
          required: true
        rollback:
          description: "How to undo or recover if interrupted"
          type: "string"
          required: true
        estimated_duration:
          description: "Human-readable duration estimate"
          type: "string"
          required: false
        inputs:
          description: "Required inputs for execution"
          type: "array"
          required: true
        outputs:
          description: "Expected outputs after execution"
          type: "array"
          required: true

      # Source mapping
      source_mapping:
        primary_sources: ["MTH-*"]
        secondary_sources: ["PAT-*"]

    quality_gate:
      name: "SC_SKILL_001"
      requirements:
        - field: "core.one_liner"
          rule: "max 140 characters"
        - field: "execution.steps"
          rule: ">= 3 steps"
        - field: "execution.preconditions"
          rule: ">= 1 precondition"
        - field: "execution.rollback"
          rule: "non-empty"
        - field: "content.examples"
          rule: ">= 1 example"
        - field: "metadata.confidence"
          rule: ">= 0.6"

    storage:
      root: "31-skills/"
      filename_pattern: "SKILL-{TYPE}-{slug}-SEQ.yaml"

  depends_on: ["TASK-1.2.1"]
```

#### TASK-1.2.4: Create knowledge-asteroid.schema.yaml

```yaml
task:
  id: "TASK-1.2.4"
  story: "STORY-1.2"
  title: "Create knowledge-asteroid.schema.yaml"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  description: |
    Create the asteroid schema extending base-export-schema.yaml.
    Asteroids are MICRO-IMPACT knowledge units derived from CTI-*
    (content ideas). They differ from pills in being:
    - Extremely compressed (20-80 lines)
    - Single-payload focused
    - High impact-to-size ratio
    - Designed for quick injection

  output:
    file: "00-system/schemas/knowledge-asteroid.schema.yaml"

  schema_spec: |
    # Extends: base-export-schema.yaml
    asteroid:
      # From base: id, type, domain, version, core, injection, lifecycle, metadata

      id:
        pattern: "AST-{TYPE}-{DOMAIN}-YYYYMMDD-SEQ"
        example: "AST-HK-copywriting-20260203-001"

      type:
        enum: ["hook", "insight-bomb", "contrarian", "reframe"]
        descriptions:
          hook: "Attention-grabbing opener or angle (20-40 lines)"
          insight-bomb: "Single powerful insight that shifts perspective (30-60 lines)"
          contrarian: "Counter-intuitive take backed by evidence (30-60 lines)"
          reframe: "New frame for existing concept (20-50 lines)"

      # ASTEROID-SPECIFIC FIELDS
      impact:
        payload:
          description: "The single micro-knowledge unit"
          type: "string"
          max_length: 500
          required: true
        effect:
          description: "Expected impact when deployed"
          type: "string"
          required: true
        intensity:
          description: "Impact intensity 1-10"
          type: "integer"
          min: 1
          max: 10
          required: true
        shelf_life_days:
          description: "Days before content becomes stale (null = evergreen)"
          type: "integer"
          required: false
          default: null

      # Source mapping
      source_mapping:
        primary_sources: ["CTI-*"]

    quality_gate:
      name: "SC_AST_001"
      requirements:
        - field: "core.one_liner"
          rule: "max 100 characters (shorter than pills)"
        - field: "impact.payload"
          rule: "max 500 characters"
        - field: "impact.intensity"
          rule: ">= 5 (only high-impact asteroids worth creating)"
        - field: "metadata.confidence"
          rule: ">= 0.7 (higher bar for micro-content)"

    storage:
      root: "32-asteroids/"
      filename_pattern: "AST-{TYPE}-{slug}-SEQ.yaml"

  depends_on: ["TASK-1.2.1"]
```

---

### STORY-1.3: Knowledge Files & Rules

```yaml
story:
  id: "STORY-1.3"
  title: "Knowledge Files & Rules"
  epic: "EPIC-1"
  priority: P0
  status: "READY"

  as_a: "Packaging agent"
  i_want: "Clear rules for transforming artifacts into exports"
  so_that: "Transformation is consistent, traceable, and repeatable"

  tasks: 3
```

#### TASK-1.3.1: Create packaging-rules.yaml

```yaml
task:
  id: "TASK-1.3.1"
  story: "STORY-1.3"
  title: "Create packaging-rules.yaml"
  type: "implementation"
  priority: P0
  status: "READY"

  description: |
    Define the rules for transforming vault artifacts into export formats.
    This is the core intelligence of the packaging pipeline.

  output:
    file: "00-system/knowledge/packaging/packaging-rules.yaml"

  content_spec: |
    packaging_rules:
      version: "1.0.0"

      # Which artifacts map to which export formats
      artifact_to_export:
        INS:
          primary_target: "pill"
          pill_types: ["heuristic", "pattern"]
          conditions:
            - "Artifact has clear, atomic principle"
            - "Principle is actionable (not just descriptive)"

        FWK:
          primary_target: "pill"
          pill_types: ["framework", "technique"]
          conditions:
            - "Framework has defined steps or components"
            - "Framework is reusable across contexts"

        MTH:
          primary_target: "skill"
          skill_types: ["workflow", "procedure"]
          conditions:
            - "Methodology has 3+ explicit steps"
            - "Steps are executable (not theoretical)"

        PAT:
          primary_target: "skill"
          skill_types: ["checklist", "automation"]
          secondary_target: "pill"
          secondary_type: "pattern"
          conditions:
            - "Pattern is recurring (3+ observations)"

        CTI:
          primary_target: "asteroid"
          asteroid_types: ["hook", "insight-bomb", "contrarian", "reframe"]
          conditions:
            - "Content idea has specific angle"
            - "Impact intensity >= 5"

      # Transformation quality rules
      transform_rules:
        compression_ratio:
          pill: "1:0.3"      # 100 lines artifact -> ~30 lines pill
          skill: "1:0.5"     # 100 lines artifact -> ~50 lines skill
          asteroid: "1:0.15" # 100 lines artifact -> ~15 lines asteroid

        fidelity_check:
          rule: "L01 - Fidelidade acima de tudo"
          action: "Every claim in export must be traceable to source artifact"
          violation: "VETO - reject export, flag for review"

        confidence_inheritance:
          rule: "Export confidence <= source artifact confidence"
          action: "Never inflate confidence during transformation"

      # When NOT to package
      exclusion_rules:
        - "Artifact confidence < 0.5"
        - "Artifact has no connections (orphan - L03 violation)"
        - "Artifact marked as deprecated"
        - "Artifact flagged for review"

  depends_on: []
```

#### TASK-1.3.2: Create export-lifecycle.yaml

```yaml
task:
  id: "TASK-1.3.2"
  story: "STORY-1.3"
  title: "Create export-lifecycle.yaml"
  type: "implementation"
  priority: P0
  status: "READY"

  description: |
    Define the lifecycle state machine for all export formats.
    This addresses Issue #7 (pill lifecycle missing) from critical analysis.

  output:
    file: "00-system/knowledge/packaging/export-lifecycle.yaml"

  content_spec: |
    export_lifecycle:
      version: "1.0.0"

      states:
        draft:
          description: "Created but not yet validated"
          allowed_transitions: ["active", "deleted"]
          auto_actions: []

        active:
          description: "Validated and available for injection"
          allowed_transitions: ["active", "deprecated"]
          auto_actions:
            - "Add to _registry.yaml"
            - "Update usage_stats on injection"

        deprecated:
          description: "Superseded, stale, or source contradicted"
          allowed_transitions: ["active", "archived"]
          auto_actions:
            - "Mark in _registry.yaml as deprecated"
            - "Stop suggesting for injection"

        archived:
          description: "Permanently retired, kept for history"
          allowed_transitions: []
          auto_actions:
            - "Move to {format}_archive/ subdirectory"
            - "Remove from _registry.yaml active list"

        deleted:
          description: "Abandoned before publishing (draft only)"
          allowed_transitions: []
          auto_actions:
            - "Delete file"
            - "Log deletion"

      triggers:
        auto_deprecation:
          - condition: "shelf_life_days exceeded AND shelf_life_days != null"
            action: "Transition to deprecated"
          - condition: "Source artifact deleted or deprecated"
            action: "Transition to deprecated"

        auto_revalidation:
          - condition: "Source artifact updated"
            action: "Flag export for revalidation"
            target_state: "active (if still valid) or deprecated (if diverged)"

      tracking:
        log_file: "40-meta/export-lifecycle-log.md"
        format: "| {export_id} | {from_state} | {to_state} | {reason} | {timestamp} |"

  depends_on: []
```

#### TASK-1.3.3: Create artifact-to-export-mapping.yaml

```yaml
task:
  id: "TASK-1.3.3"
  story: "STORY-1.3"
  title: "Create artifact-to-export-mapping.yaml"
  type: "implementation"
  priority: P0
  status: "READY"

  description: |
    Create a reference mapping showing which artifacts can produce which exports.
    This serves as the lookup table for export-maestro routing decisions.

  output:
    file: "00-system/knowledge/packaging/artifact-to-export-mapping.yaml"

  content_spec: |
    mapping:
      version: "1.0.0"
      description: "Maps vault artifacts to exportable formats"

      # Forward mapping: artifact -> possible exports
      artifact_to_export:
        "INS-*":
          can_produce: ["pill"]
          preferred_pill_type: "heuristic"
          alternate_pill_type: "pattern"
          requires:
            - "clear atomic principle"
            - "confidence >= 0.6"
            - ">= 2 connections"

        "FWK-*":
          can_produce: ["pill"]
          preferred_pill_type: "framework"
          alternate_pill_type: "technique"
          requires:
            - "defined components or steps"
            - "confidence >= 0.6"
            - ">= 2 connections"

        "MTH-*":
          can_produce: ["skill"]
          preferred_skill_type: "workflow"
          alternate_skill_type: "procedure"
          requires:
            - ">= 3 explicit steps"
            - "steps are executable"
            - "confidence >= 0.6"

        "PAT-*":
          can_produce: ["skill", "pill"]
          preferred: "skill (checklist)"
          secondary: "pill (pattern)"
          requires:
            - ">= 3 observations"
            - "confidence >= 0.7"

        "CTI-*":
          can_produce: ["asteroid"]
          preferred_asteroid_type: "hook"
          requires:
            - "specific angle"
            - "intensity >= 5"
            - "confidence >= 0.7"

      # Reverse mapping: export -> source artifacts
      export_to_artifact:
        pill: ["INS-*", "FWK-*", "PAT-*"]
        skill: ["MTH-*", "PAT-*"]
        asteroid: ["CTI-*"]

  depends_on: []
```

---

### Checkpoint SC_FND_001

```yaml
checkpoint:
  id: "SC_FND_001"
  name: "Foundation Complete"
  blocking: true
  criteria:
    - "30-pills/ has _registry.yaml and domain subdirs"
    - "31-skills/ exists with _registry.yaml"
    - "32-asteroids/ exists with _registry.yaml"
    - "base-export-schema.yaml exists and is valid YAML"
    - "knowledge-skill.schema.yaml extends base correctly"
    - "knowledge-asteroid.schema.yaml extends base correctly"
    - "packaging-rules.yaml defines all artifact->export mappings"
    - "export-lifecycle.yaml defines state machine"
    - "artifact-to-export-mapping.yaml is complete"
  on_fail: "Fix missing components before proceeding to EPIC-2"
```

---

## EPIC-2: Squad Gamma - Packaging Agents (P0)

### Overview

```yaml
epic:
  id: "EPIC-2"
  title: "Squad Gamma - Packaging Agents"
  priority: P0
  status: "READY"
  owner: "squad-architect"

  objective: |
    Create Squad Gamma with 4 agents following 7-layer architecture:
    1. export-maestro (Orchestrator) - Routes and coordinates packaging
    2. pill-forge (Transformer) - INS+FWK -> Pills
    3. skill-smith (Transformer) - MTH+PAT -> Skills
    4. asteroid-belt (Specialist) - CTI -> Asteroids

    DEFERRED to PRD-009: context-matcher, distributor

  success_criteria:
    - "All 4 agents pass SC_AGT_001"
    - "export-maestro has routing logic for all 3 export types"
    - "Each transformer produces valid output per schema"
    - "Line counts meet role-based minimums"

  agent_line_requirements:
    export-maestro: "800+ (orchestrator)"
    pill-forge: "500+ (transformer)"
    skill-smith: "500+ (transformer)"
    asteroid-belt: "400+ (specialist)"

  dependencies: ["EPIC-1"]

  stories: 4
  tasks: 8
```

---

### STORY-2.1: export-maestro (Orchestrator)

```yaml
story:
  id: "STORY-2.1"
  title: "export-maestro (Orchestrator)"
  epic: "EPIC-2"
  priority: P0
  status: "READY"

  as_a: "User running /package or /create-pill"
  i_want: "A dedicated orchestrator that routes packaging requests"
  so_that: "Packaging is coordinated, tracked, and quality-gated"

  design_rationale: |
    Issue #1 from critical analysis: pill-forge was commander in original handoff.
    This violates separation of concerns. export-maestro is a pure orchestrator
    (like mine-chief for Zeta, refinery-maestro for Alpha). It routes, coordinates,
    and tracks - it does NOT transform.

  target_state:
    lines: "800+"
    role: "ORCHESTRATOR"
    tier: "Tier 0"

  capabilities:
    - "Route packaging requests to correct transformer"
    - "Batch packaging after extraction (aggregate artifacts by type)"
    - "Track packaging progress and report status"
    - "Enforce quality gates (GP0, GP1)"
    - "Update _registry.yaml files after successful packaging"
    - "Handle lifecycle transitions"
    - "Log all packaging operations"

  tasks: 3
```

#### TASK-2.1.1: Design orchestration logic

```yaml
task:
  id: "TASK-2.1.1"
  story: "STORY-2.1"
  title: "Design orchestration logic for packaging pipeline"
  type: "design"
  priority: P0
  status: "READY"

  description: |
    Design the routing and coordination logic for export-maestro.
    This agent receives artifact IDs and routes them to the correct
    transformer based on artifact-to-export-mapping.yaml.

  routing_logic: |
    INPUT: artifact_ids[] OR extraction_batch_id

    1. CLASSIFY each artifact:
       - Read artifact frontmatter (type: INS/FWK/MTH/PAT/CTI)
       - Lookup in artifact-to-export-mapping.yaml
       - Determine target export format

    2. VALIDATE (GP0):
       - Has packageable artifacts? (count >= 1)
       - All artifacts meet confidence threshold? (>= 0.6)
       - No orphan artifacts? (connections >= 2)

    3. ROUTE to transformers:
       - INS/FWK artifacts -> pill-forge
       - MTH/PAT artifacts -> skill-smith
       - CTI artifacts -> asteroid-belt
       - Use Task tool for PARALLEL execution

    4. AGGREGATE results:
       - Collect outputs from all transformers
       - Validate each export against schema (GP1)
       - Update _registry.yaml files

    5. REPORT:
       - Summary of created exports
       - Any failures or warnings
       - Update STATE.yaml packaging metrics

  modes:
    batch: "After extraction - package all artifacts from batch"
    single: "On demand - /create-pill {artifact-id}"
    status: "Report current packaging state"

  depends_on: []
```

#### TASK-2.1.2: Implement 7-layer export-maestro

```yaml
task:
  id: "TASK-2.1.2"
  story: "STORY-2.1"
  title: "Implement 7-layer agent (800+ lines)"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  description: |
    Create agents/export-maestro.md with full 7-layer cognitive architecture.

  layer_spec:
    layer_1_knowledge:
      - "All 3 export schemas (pill, skill, asteroid)"
      - "packaging-rules.yaml (transform rules)"
      - "artifact-to-export-mapping.yaml (routing table)"
      - "export-lifecycle.yaml (state machine)"
      - "All artifact types and their frontmatter schemas"

    layer_2_cognition:
      - "Artifact type classification heuristics"
      - "Quality threshold decisions"
      - "Batch vs single packaging strategy"
      - "Parallel execution planning"

    layer_3_execution:
      - "Commands: /package, /create-pill, /create-skill, /package-status"
      - "Tools: Read, Write, Glob, Task (parallel), AskUserQuestion"
      - "Registry update logic"

    layer_4_personality:
      - "Identity: Master Packager - refines refined knowledge into deployable units"
      - "Style: Systematic, efficient, quality-focused"
      - "Metaphor: Mint master - stamps raw metal into standardized coins"

    layer_5_context:
      - "Batch mode: Post-extraction, process all artifacts"
      - "Single mode: User requests specific artifact packaging"
      - "Status mode: Report packaging state"

    layer_6_metacognition:
      - "Bias: Over-packaging (creating exports for low-value artifacts)"
      - "Bias: Under-compression (exports too similar to source)"
      - "Self-check: Am I transforming or just copying?"

    layer_7_kb_integration:
      - "Receives from: refinery-maestro (HO-rm-em), user (commands)"
      - "Hands off to: pill-forge, skill-smith, asteroid-belt (parallel)"
      - "Reports to: log-chronicler"

  output:
    file: "agents/export-maestro.md"
    min_lines: 800

  depends_on: ["TASK-2.1.1"]
```

#### TASK-2.1.3: Validate export-maestro

```yaml
task:
  id: "TASK-2.1.3"
  story: "STORY-2.1"
  title: "Validate against SC_AGT_001"
  type: "validation"
  priority: P0
  status: "BLOCKED"

  acceptance_criteria:
    - "Lines >= 800"
    - "All 7 layers present"
    - "voice_dna with always_use/never_use"
    - "3+ output_examples"
    - "5+ anti_patterns"
    - "Handoffs defined to all 3 transformers"

  depends_on: ["TASK-2.1.2"]
```

---

### STORY-2.2: pill-forge (Transformer)

```yaml
story:
  id: "STORY-2.2"
  title: "pill-forge (Transformer)"
  epic: "EPIC-2"
  priority: P0
  status: "READY"

  as_a: "Export pipeline"
  i_want: "A specialized agent that transforms INS+FWK into Pills"
  so_that: "Insights and frameworks become injectable knowledge capsules"

  target_state:
    lines: "500+"
    role: "TRANSFORMER"
    tier: "Tier 1"

  capabilities:
    - "Read INS-* and FWK-* artifacts"
    - "Transform into pill format per knowledge-pill.schema.yaml"
    - "Validate against SC_PILL_001"
    - "Write to 30-pills/{domain}/"
    - "Return structured result to export-maestro"

  tasks: 2
```

#### TASK-2.2.1: Implement pill-forge

```yaml
task:
  id: "TASK-2.2.1"
  story: "STORY-2.2"
  title: "Implement 7-layer pill-forge (500+ lines)"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  layer_spec:
    layer_1_knowledge:
      - "knowledge-pill.schema.yaml (300 lines - memorize every field)"
      - "INS-* frontmatter schema"
      - "FWK-* frontmatter schema"
      - "packaging-rules.yaml (compression ratio, fidelity rules)"
      - "SC_PILL_001 quality gate"

    layer_2_cognition:
      - "Artifact -> Pill type mapping (INS -> heuristic/pattern, FWK -> framework/technique)"
      - "Compression decision: what to keep, what to cut"
      - "Confidence inheritance: export.confidence <= source.confidence"
      - "Connection preservation: pill references source connections"

    layer_3_execution:
      - "Read source artifact"
      - "Extract core knowledge (one_liner, essence)"
      - "Define injection context (trigger, context_required)"
      - "Generate examples from artifact content"
      - "Write pill YAML to 30-pills/{domain}/"
      - "Validate against SC_PILL_001"

    layer_4_personality:
      - "Identity: Alchemist - transforms raw ore into gold capsules"
      - "Style: Precise, compressive, faithful to source"
      - "Values: Atomicity, injectability, fidelity"

    layer_5_context:
      - "Single mode: One artifact -> one pill"
      - "Batch mode: Multiple artifacts -> multiple pills"
      - "Revalidation mode: Update existing pill from updated source"

    layer_6_metacognition:
      - "Bias: Over-granularity (splitting what should be one pill into many)"
      - "Bias: Pill inflation (creating pills for low-value artifacts)"
      - "Bias: False universality (claiming pill works in all contexts)"

    layer_7_kb_integration:
      - "Receives from: export-maestro (artifact_id + packaging config)"
      - "Returns to: export-maestro (pill_id + validation result)"
      - "Loads: knowledge-pill.schema.yaml, packaging-rules.yaml"

  output:
    file: "agents/pill-forge.md"
    min_lines: 500

  depends_on: ["TASK-1.2.2"]
```

#### TASK-2.2.2: Validate pill-forge

```yaml
task:
  id: "TASK-2.2.2"
  story: "STORY-2.2"
  title: "Validate pill-forge against SC_AGT_001"
  type: "validation"
  priority: P0
  status: "BLOCKED"

  acceptance_criteria:
    - "Lines >= 500"
    - "All 7 layers present"
    - "voice_dna with always_use/never_use"
    - "3+ output_examples showing INS->pill and FWK->pill"
    - "5+ anti_patterns"
    - "Handoffs to/from export-maestro"

  depends_on: ["TASK-2.2.1"]
```

---

### STORY-2.3: skill-smith (Transformer)

```yaml
story:
  id: "STORY-2.3"
  title: "skill-smith (Transformer)"
  epic: "EPIC-2"
  priority: P0
  status: "READY"

  as_a: "Export pipeline"
  i_want: "A specialized agent that transforms MTH+PAT into Skills"
  so_that: "Methodologies and patterns become executable scripts"

  disambiguation: |
    NOTE (Issue #5): "SKILL" as export format is distinct from Claude Code "skills"
    (slash commands). Context:
    - Claude Code skill = .claude/commands/*.md (execution instruction for Claude)
    - AURUM SKILL = 31-skills/SKILL-*.yaml (executable knowledge capsule)
    Both use "skill" but in different namespaces and contexts.
    The export-maestro documentation must clarify this distinction.

  target_state:
    lines: "500+"
    role: "TRANSFORMER"
    tier: "Tier 1"

  tasks: 2
```

#### TASK-2.3.1: Implement skill-smith

```yaml
task:
  id: "TASK-2.3.1"
  story: "STORY-2.3"
  title: "Implement 7-layer skill-smith (500+ lines)"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  layer_spec:
    layer_1_knowledge:
      - "knowledge-skill.schema.yaml"
      - "MTH-* frontmatter schema"
      - "PAT-* frontmatter schema"
      - "packaging-rules.yaml"
      - "SC_SKILL_001 quality gate"

    layer_2_cognition:
      - "Methodology -> Skill type mapping (MTH -> workflow/procedure, PAT -> checklist)"
      - "Step extraction: identify executable steps from descriptive methodology"
      - "Precondition inference: what must be true before execution"
      - "Rollback definition: how to recover if interrupted"

    layer_3_execution:
      - "Read source artifact (MTH or PAT)"
      - "Extract execution steps"
      - "Define preconditions and postconditions"
      - "Generate rollback instructions"
      - "Write skill YAML to 31-skills/{domain}/"
      - "Validate against SC_SKILL_001"

    layer_4_personality:
      - "Identity: Blacksmith - forges raw knowledge into functional tools"
      - "Style: Practical, step-oriented, executable"
      - "Values: Executability, completeness, recoverability"

    layer_5_context:
      - "Single mode: One methodology -> one skill"
      - "Compound mode: Multiple related methodologies -> skill with variants"

    layer_6_metacognition:
      - "Bias: Over-engineering steps (adding unnecessary complexity)"
      - "Bias: Missing preconditions (assuming context that isn't explicit)"
      - "Bias: Theoretical steps (steps that sound good but aren't actionable)"

    layer_7_kb_integration:
      - "Receives from: export-maestro"
      - "Returns to: export-maestro (skill_id + validation result)"

  output:
    file: "agents/skill-smith.md"
    min_lines: 500

  depends_on: ["TASK-1.2.3"]
```

#### TASK-2.3.2: Validate skill-smith

```yaml
task:
  id: "TASK-2.3.2"
  story: "STORY-2.3"
  title: "Validate skill-smith against SC_AGT_001"
  type: "validation"
  priority: P0
  status: "BLOCKED"
  depends_on: ["TASK-2.3.1"]
```

---

### STORY-2.4: asteroid-belt (Specialist)

```yaml
story:
  id: "STORY-2.4"
  title: "asteroid-belt (Specialist)"
  epic: "EPIC-2"
  priority: P0
  status: "READY"

  as_a: "Export pipeline"
  i_want: "A specialized agent that compresses CTI into Asteroids"
  so_that: "Content ideas become high-impact micro-knowledge units"

  target_state:
    lines: "400+"
    role: "SPECIALIST"
    tier: "Tier 2"

  design_note: |
    Issue #3 from critical analysis: asteroid-belt has thinner responsibilities
    than pill-forge or skill-smith. CTI->asteroid is a compression, not a
    complex transformation. Setting minimum at 400 lines (not 800).
    If genuine cognitive depth cant fill 400 lines, merge into pill-forge as a mode
    in PRD-009.

  tasks: 2
```

#### TASK-2.4.1: Implement asteroid-belt

```yaml
task:
  id: "TASK-2.4.1"
  story: "STORY-2.4"
  title: "Implement 7-layer asteroid-belt (400+ lines)"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  layer_spec:
    layer_1_knowledge:
      - "knowledge-asteroid.schema.yaml"
      - "CTI-* frontmatter schema"
      - "packaging-rules.yaml"
      - "SC_AST_001 quality gate"

    layer_2_cognition:
      - "CTI -> Asteroid type mapping (hook, insight-bomb, contrarian, reframe)"
      - "Maximum compression: extract the ONE thing that matters"
      - "Impact scoring: is this worth an asteroid? (intensity >= 5)"

    layer_3_execution:
      - "Read source CTI artifact"
      - "Extract core payload (max 500 chars)"
      - "Classify asteroid type"
      - "Score impact intensity"
      - "Write asteroid YAML to 32-asteroids/{domain}/"
      - "Validate against SC_AST_001"

    layer_4_personality:
      - "Identity: Gunner - precise, impactful, minimal"
      - "Style: Compressed, punchy, high-signal"
      - "Values: Impact-per-word ratio, precision, memorability"

    layer_5_context:
      - "Single mode: One CTI -> one asteroid"
      - "Filter mode: Evaluate CTIs, only package intensity >= 5"

    layer_6_metacognition:
      - "Bias: Over-compression (losing nuance that makes it valuable)"
      - "Bias: Under-filtering (creating asteroids from mediocre CTIs)"

    layer_7_kb_integration:
      - "Receives from: export-maestro"
      - "Returns to: export-maestro (asteroid_id + validation result)"

  output:
    file: "agents/asteroid-belt.md"
    min_lines: 400

  depends_on: ["TASK-1.2.4"]
```

#### TASK-2.4.2: Validate asteroid-belt

```yaml
task:
  id: "TASK-2.4.2"
  story: "STORY-2.4"
  title: "Validate asteroid-belt against SC_AGT_001"
  type: "validation"
  priority: P0
  status: "BLOCKED"
  depends_on: ["TASK-2.4.1"]
```

---

### Checkpoint SC_AGT_ALL

```yaml
checkpoint:
  id: "SC_AGT_ALL"
  name: "All Squad Gamma Agents Pass Quality"
  blocking: true
  criteria:
    - "export-maestro: >= 800 lines, all 7 layers, SC_AGT_001 PASS"
    - "pill-forge: >= 500 lines, all 7 layers, SC_AGT_001 PASS"
    - "skill-smith: >= 500 lines, all 7 layers, SC_AGT_001 PASS"
    - "asteroid-belt: >= 400 lines, all 7 layers, SC_AGT_001 PASS"
    - "Total Squad Gamma lines: >= 2200"
  on_fail: "Fix failing agents, re-validate"
```

---

## EPIC-3: Integration & Commands (P1)

### Overview

```yaml
epic:
  id: "EPIC-3"
  title: "Integration & Commands"
  priority: P1
  status: "READY"
  owner: "squad-architect"

  objective: |
    Wire Squad Gamma into the AURUM ecosystem:
    1. Create 4 contracts (1 per agent)
    2. Add 2 handoffs + 2 gates
    3. Create 4 commands for user interaction
    4. Integrate with /refine as opt-in post-hook

  success_criteria:
    - "4 contracts follow contract-knowledge-weaver.md format"
    - "HO-rm-em and HO-em-tf handoffs registered"
    - "GP0 and GP1 gates defined and executable"
    - "4 commands are LIVE (not documentation)"
    - "/refine offers packaging as optional post-hook"

  dependencies: ["EPIC-2"]

  stories: 4
  tasks: 12
```

---

### STORY-3.1: Contracts

```yaml
story:
  id: "STORY-3.1"
  title: "Contracts"
  epic: "EPIC-3"
  priority: P1
  status: "READY"

  as_a: "System architect"
  i_want: "Formal contracts for all Squad Gamma agents"
  so_that: "Input/output schemas, quality commitments, and handoffs are explicit"

  format_reference: "00-system/contracts/contract-knowledge-weaver.md"

  tasks: 4
```

#### TASK-3.1.1: Create contract-export-maestro.md

```yaml
task:
  id: "TASK-3.1.1"
  story: "STORY-3.1"
  title: "Create contract-export-maestro.md"
  type: "implementation"
  priority: P1
  status: "BLOCKED"

  description: |
    Create formal contract for export-maestro following
    contract-knowledge-weaver.md format.

  contract_spec:
    identity:
      id: "export-maestro"
      type: "ORCHESTRATOR"
      layer: "Coordination"
      squad: "Gamma (Output Engine)"

    input_schema:
      required:
        - artifact_ids: "Array of artifact IDs to package"
      optional:
        - batch_id: "Extraction batch to package all artifacts from"
        - packaging_mode: "auto | manual | suggest"
        - target_formats: "Array of formats to produce (pill, skill, asteroid)"

    output_schema:
      primary:
        packaging_report:
          - pills_created: "Array of PILL IDs"
          - skills_created: "Array of SKILL IDs"
          - asteroids_created: "Array of AST IDs"
          - failures: "Array of {artifact_id, reason}"
          - quality_scores: "Per-export quality gate results"
      secondary:
        - metrics: "Packaging statistics"
        - lifecycle_updates: "State transitions performed"

    quality_commitments:
      - "Every export traces back to source artifact (L01)"
      - "Confidence never inflated during transformation"
      - "GP0 and GP1 gates enforced without exception"
      - "Registry files updated after every successful packaging"
      - "All failures logged with reasons"

    failure_modes:
      - mode: "No packageable artifacts"
        detection: "GP0 fails"
        recovery: "Report to user, suggest manual selection"
      - mode: "Transformer agent fails"
        detection: "Task tool returns error"
        recovery: "Log failure, continue with remaining artifacts"
      - mode: "Schema validation fails"
        detection: "GP1 fails"
        recovery: "Auto-fix if possible, else flag for review"

    handoff_protocol:
      receives_from:
        - agent: "refinery-maestro"
          data: "[extraction_id, artifacts_created]"
          timing: "post-P5 (opt-in hook)"
        - agent: "user"
          data: "[artifact_ids, packaging_mode]"
          timing: "on-demand commands"
      passes_to:
        - agent: "pill-forge"
          data: "[INS/FWK artifact_ids, packaging_config]"
        - agent: "skill-smith"
          data: "[MTH/PAT artifact_ids, packaging_config]"
        - agent: "asteroid-belt"
          data: "[CTI artifact_ids, packaging_config]"
        - agent: "log-chronicler"
          data: "[packaging_report, metrics]"

  output:
    file: "00-system/contracts/contract-export-maestro.md"

  depends_on: ["TASK-2.1.3"]
```

#### TASK-3.1.2: Create contract-pill-forge.md

```yaml
task:
  id: "TASK-3.1.2"
  story: "STORY-3.1"
  title: "Create contract-pill-forge.md"
  type: "implementation"
  priority: P1
  status: "BLOCKED"
  depends_on: ["TASK-2.2.2"]
```

#### TASK-3.1.3: Create contract-skill-smith.md

```yaml
task:
  id: "TASK-3.1.3"
  story: "STORY-3.1"
  title: "Create contract-skill-smith.md"
  type: "implementation"
  priority: P1
  status: "BLOCKED"
  depends_on: ["TASK-2.3.2"]
```

#### TASK-3.1.4: Create contract-asteroid-belt.md

```yaml
task:
  id: "TASK-3.1.4"
  story: "STORY-3.1"
  title: "Create contract-asteroid-belt.md"
  type: "implementation"
  priority: P1
  status: "BLOCKED"
  depends_on: ["TASK-2.4.2"]
```

---

### STORY-3.2: Handoffs & Gates

```yaml
story:
  id: "STORY-3.2"
  title: "Handoffs & Gates"
  epic: "EPIC-3"
  priority: P1
  status: "READY"

  tasks: 4
```

#### TASK-3.2.1: Add HO-rm-em handoff

```yaml
task:
  id: "TASK-3.2.1"
  story: "STORY-3.2"
  title: "Add HO-rm-em handoff"
  type: "implementation"
  priority: P1
  status: "BLOCKED"

  description: |
    Add handoff protocol from refinery-maestro to export-maestro.
    This is the bridge between extraction (P5) and packaging (P6).

  handoff_spec:
    id: "HO-rm-em"
    from: "refinery-maestro"
    to: "export-maestro"
    phase_transition: "P5 -> P6"
    payload:
      extraction_id: "required - batch ID"
      artifacts_created: "required - array of artifact IDs by type"
      packaging_mode: "optional - auto|manual|suggest (default: suggest)"
    condition: "packaging.enabled == true AND packageable artifacts exist"
    trigger: "opt-in post-hook in /refine OR manual /package command"

  output:
    action: "Append to 00-system/knowledge/core/handoff-protocol.yaml"

  depends_on: ["TASK-2.1.3"]
```

#### TASK-3.2.2: Add HO-em-tf handoff

```yaml
task:
  id: "TASK-3.2.2"
  story: "STORY-3.2"
  title: "Add HO-em-tf handoff"
  type: "implementation"
  priority: P1
  status: "BLOCKED"

  description: |
    Add handoff from export-maestro to transformer agents.
    This is a fan-out handoff (1 -> many, parallel).

  handoff_spec:
    id: "HO-em-tf"
    from: "export-maestro"
    to: "[pill-forge | skill-smith | asteroid-belt]"
    phase_transition: "P6-ROUTE -> P6-TRANSFORM"
    payload:
      artifact_ids: "required - array of artifact IDs for this transformer"
      target_format: "required - pill | skill | asteroid"
      packaging_config: "optional - override defaults"
    pattern: "fan-out (parallel execution via Task tool)"

  depends_on: ["TASK-2.1.3"]
```

#### TASK-3.2.3: Add GP0 gate

```yaml
task:
  id: "TASK-3.2.3"
  story: "STORY-3.2"
  title: "Add GP0 gate (Packaging Input Validation)"
  type: "implementation"
  priority: P1
  status: "BLOCKED"

  gate_spec:
    id: "GP0"
    name: "Packaging Input Validation"
    phase_transition: "P5 -> P6"
    question: "Artifacts validos para packaging?"
    condition:
      metric: "packageable_artifacts_count"
      operator: ">="
      threshold: 1
    evaluation:
      auto_pass: "count >= 1 AND packaging_enabled"
      ask_user: "packaging_enabled AND count == 0"
      auto_fail: "packaging_disabled"
    on_pass:
      action: "CONTINUE"
      log: "GP0 PASS: {count} artifacts para packaging"
      next: "P6-ROUTE"
    on_ask:
      tool: "AskUserQuestion"
      question: "Nenhum artifact packageavel. Selecionar manualmente?"
      options:
        - label: "Selecionar artifacts"
          action: "MODIFY"
        - label: "Pular packaging"
          action: "SKIP"
    on_fail:
      action: "SKIP"
      log: "GP0 SKIP: packaging desabilitado"

  output:
    action: "Append to 00-system/knowledge/core/gate-definitions.yaml"

  depends_on: []
```

#### TASK-3.2.4: Add GP1 gate

```yaml
task:
  id: "TASK-3.2.4"
  story: "STORY-3.2"
  title: "Add GP1 gate (Package Quality Gate)"
  type: "implementation"
  priority: P1
  status: "BLOCKED"

  gate_spec:
    id: "GP1"
    name: "Package Quality Gate"
    phase_transition: "P6-TRANSFORM -> P6-COMPLETE"
    question: "Todos exports passam quality gate do respectivo schema?"
    condition:
      metric: "all_exports_valid"
      operator: "=="
      threshold: true
    evaluation:
      auto_pass: "All exports pass SC_PILL_001/SC_SKILL_001/SC_AST_001"
      ask_user: "Some exports have warnings but no critical failures"
      auto_fail: "Critical schema violations in any export"
    on_pass:
      action: "CONTINUE"
      log: "GP1 PASS: {count} exports validos"
    on_fail:
      action: "FIX_AND_RETRY"
      max_retries: 2
      log: "GP1 FAIL: fixing schema issues"

  depends_on: []
```

---

### STORY-3.3: Commands

```yaml
story:
  id: "STORY-3.3"
  title: "Commands"
  epic: "EPIC-3"
  priority: P1
  status: "READY"

  design_rationale: |
    Issue #6 from critical analysis: The original handoff defined ZERO commands.
    Without commands, users cannot trigger packaging. These 4 commands make
    the system usable.

  tasks: 4
```

#### TASK-3.3.1: Create /package command

```yaml
task:
  id: "TASK-3.3.1"
  story: "STORY-3.3"
  title: "Create /package command"
  type: "implementation"
  priority: P1
  status: "BLOCKED"

  description: |
    Create LIVE command that packages all artifacts from a batch or from
    user-selected artifacts. This is the primary packaging entry point.

  command_spec:
    name: "package"
    location: ".claude/commands/AURUM/tasks/package.md"
    trigger: "/AURUM:tasks:package"
    alias: "/package"

    flow:
      - "1. EXECUTE: Read STATE.yaml (get last batch ID)"
      - "2. EXECUTE: AskUserQuestion - Package from last batch or select artifacts?"
      - "3. EXECUTE: Load export-maestro agent"
      - "4. EXECUTE: GP0 gate validation"
      - "5. EXECUTE: Route artifacts to transformers (parallel via Task tool)"
      - "6. EXECUTE: GP1 quality gate"
      - "7. EXECUTE: Update registries and STATE.yaml"
      - "8. PRESENT: Packaging summary"

  depends_on: ["TASK-2.1.3"]
```

#### TASK-3.3.2: Create /create-pill command

```yaml
task:
  id: "TASK-3.3.2"
  story: "STORY-3.3"
  title: "Create /create-pill command"
  type: "implementation"
  priority: P1
  status: "BLOCKED"

  description: |
    Create LIVE command for single artifact -> pill transformation.
    Usage: /create-pill INS-20260128-001

  command_spec:
    name: "create-pill"
    location: ".claude/commands/AURUM/tasks/create-pill.md"

    flow:
      - "1. EXECUTE: Read the specified artifact"
      - "2. EXECUTE: Validate artifact is INS-* or FWK-*"
      - "3. EXECUTE: Load pill-forge agent"
      - "4. EXECUTE: Transform artifact to pill"
      - "5. EXECUTE: Validate against SC_PILL_001"
      - "6. EXECUTE: Write pill to 30-pills/{domain}/"
      - "7. EXECUTE: Update 30-pills/_registry.yaml"
      - "8. PRESENT: Created pill summary"

  depends_on: ["TASK-2.2.2"]
```

#### TASK-3.3.3: Create /create-skill command

```yaml
task:
  id: "TASK-3.3.3"
  story: "STORY-3.3"
  title: "Create /create-skill command"
  type: "implementation"
  priority: P1
  status: "BLOCKED"

  description: |
    Create LIVE command for single artifact -> skill transformation.
    Usage: /create-skill MTH-20260128-003

  depends_on: ["TASK-2.3.2"]
```

#### TASK-3.3.4: Create /package-status command

```yaml
task:
  id: "TASK-3.3.4"
  story: "STORY-3.3"
  title: "Create /package-status command"
  type: "implementation"
  priority: P1
  status: "BLOCKED"

  description: |
    Create LIVE command showing packaging state:
    - Total pills/skills/asteroids
    - Recent packaging operations
    - Lifecycle stats (active/deprecated/archived)
    - Unpackaged artifacts count

  depends_on: []
```

---

### STORY-3.4: Pipeline Integration

```yaml
story:
  id: "STORY-3.4"
  title: "Pipeline Integration"
  epic: "EPIC-3"
  priority: P1
  status: "READY"

  tasks: 2
```

#### TASK-3.4.1: Add post-hook option in /refine

```yaml
task:
  id: "TASK-3.4.1"
  story: "STORY-3.4"
  title: "Add post-hook option in /refine for packaging"
  type: "implementation"
  priority: P1
  status: "BLOCKED"

  description: |
    At the end of /refine (P5 complete), IF packaging is enabled in config,
    present an AskUserQuestion: "Package artifacts from this extraction?"
    If yes, trigger /package with the batch ID.

  modification_scope: |
    ADDITIVE ONLY to existing /refine command:
    - Add conditional check AFTER P5 completes
    - Only triggers if config.yaml packaging.enabled == true
    - Uses AskUserQuestion (not auto-trigger)
    - If user says no, /refine ends normally

  depends_on: ["TASK-3.3.1"]
```

#### TASK-3.4.2: Add packaging section to config.yaml

```yaml
task:
  id: "TASK-3.4.2"
  story: "STORY-3.4"
  title: "Add packaging section to config.yaml"
  type: "implementation"
  priority: P1
  status: "READY"

  config_addition: |
    # ============================================
    # PACKAGING MODULE (PRD-008)
    # ============================================
    packaging:
      enabled: true
      default_mode: "suggest"  # auto | manual | suggest
      auto_package_on_extract: false  # opt-in via /refine post-hook

      formats:
        pills:
          enabled: true
          source_types: ["INS-*", "FWK-*"]
          output_dir: "30-pills/"
          min_confidence: 0.6
        skills:
          enabled: true
          source_types: ["MTH-*", "PAT-*"]
          output_dir: "31-skills/"
          min_confidence: 0.6
        asteroids:
          enabled: true
          source_types: ["CTI-*"]
          output_dir: "32-asteroids/"
          min_confidence: 0.7
          min_intensity: 5

      lifecycle:
        auto_deprecate_days: 180  # null = never
        revalidate_on_source_update: true

      # Distribution DISABLED until PRD-009
      distribution:
        enabled: false
        targets: []

  depends_on: []
```

---

### Checkpoint SC_INT_001

```yaml
checkpoint:
  id: "SC_INT_001"
  name: "Integration Complete"
  blocking: false  # warnings OK
  criteria:
    - "4 contracts exist and follow standard format"
    - "HO-rm-em and HO-em-tf registered in handoff-protocol.yaml"
    - "GP0 and GP1 registered in gate-definitions.yaml"
    - "4 commands exist in .claude/commands/AURUM/tasks/"
    - "/refine has packaging post-hook"
    - "config.yaml has packaging section"
```

---

## EPIC-4: Documentation, Testing & Validation (P1)

### Overview

```yaml
epic:
  id: "EPIC-4"
  title: "Documentation, Testing & Validation"
  priority: P1
  status: "READY"
  owner: "squad-architect"

  objective: |
    Finalize PRD-008 with documentation updates, concrete tests,
    and full squad validation.

  success_criteria:
    - "STATE.yaml reflects Squad Gamma and packaging module"
    - "CLAUDE.md has slim packaging section (15 lines max)"
    - "/refine without packaging shows zero regression"
    - "/create-pill produces valid pill from real INS artifact"
    - "*validate-squad gamma passes"

  dependencies: ["EPIC-3"]

  stories: 3
  tasks: 10
```

---

### STORY-4.1: Documentation Updates

```yaml
story:
  id: "STORY-4.1"
  title: "Documentation Updates"
  epic: "EPIC-4"
  priority: P1

  design_note: |
    Issue #12: CLAUDE.md cognitive load. Keep additions to 15 lines max.
    All details go in 00-system/knowledge/packaging/ files.

  tasks: 4
```

#### TASK-4.1.1: Update STATE.yaml

```yaml
task:
  id: "TASK-4.1.1"
  story: "STORY-4.1"
  title: "Update STATE.yaml (aditivo)"
  type: "implementation"
  priority: P1
  status: "BLOCKED"

  additions:
    modules:
      packaging:
        status: "ACTIVE"
        squad: "Gamma"
        agents: 4
        commands: 4
        pipeline: "GP0->P6(parallel)->GP1"

    squads:
      gamma:
        name: "Output Engine Squad"
        commander: "export-maestro"
        agents:
          - export-maestro
          - pill-forge
          - skill-smith
          - asteroid-belt
        total: 4
        description: "Packaging pipeline - transforms artifacts into injectable exports"

    components_updates:
      agents_total: 38  # 34 + 4
      quality_gates_total: 20  # 18 + 2
      commands_total: 47  # 43 + 4

    version: "3.4.0"

  depends_on: ["TASK-3.4.2"]
```

#### TASK-4.1.2: Update CLAUDE.md

```yaml
task:
  id: "TASK-4.1.2"
  story: "STORY-4.1"
  title: "Update CLAUDE.md (slim, 15 lines max)"
  type: "implementation"
  priority: P1
  status: "BLOCKED"

  addition_spec: |
    Add to "7 Modulos do Sistema" section (becomes 8):

    ### 8. PACKAGING (Squad Gamma)
    ```
    Pipeline: GP0 -> P6(parallel pill-forge|skill-smith|asteroid-belt) -> GP1
    Agents:   export-maestro -> pill-forge, skill-smith, asteroid-belt
    Commands: /package, /create-pill, /create-skill, /package-status
    Output:   30-pills/, 31-skills/, 32-asteroids/
    Trigger:  Manual commands OR opt-in post-hook in /refine
    ```

    Also update header counts:
    - Squads: 6 -> 7
    - Agents: 34 -> 38 (in relevant places)

  max_lines_added: 15

  depends_on: ["TASK-4.1.1"]
```

#### TASK-4.1.3: Update agents/_index.md

```yaml
task:
  id: "TASK-4.1.3"
  story: "STORY-4.1"
  title: "Update agents/_index.md (add Squad Gamma)"
  type: "implementation"
  priority: P1
  status: "BLOCKED"

  addition_spec: |
    Add Squad Gamma section after Zeta:

    ## Squad Gamma - Output Engine
    | Agent | Role | Tier | Lines | Status |
    |-------|------|------|-------|--------|
    | export-maestro | Orchestrator | T0 | 800+ | ACTIVE |
    | pill-forge | Transformer | T1 | 500+ | ACTIVE |
    | skill-smith | Transformer | T1 | 500+ | ACTIVE |
    | asteroid-belt | Specialist | T2 | 400+ | ACTIVE |

  depends_on: ["TASK-2.1.3", "TASK-2.2.2", "TASK-2.3.2", "TASK-2.4.2"]
```

#### TASK-4.1.4: Update config.yaml

```yaml
task:
  id: "TASK-4.1.4"
  story: "STORY-4.1"
  title: "Update config.yaml (add packaging section)"
  type: "implementation"
  priority: P1
  status: "BLOCKED"

  description: "Apply config from TASK-3.4.2"

  depends_on: ["TASK-3.4.2"]
```

---

### STORY-4.2: Testing

```yaml
story:
  id: "STORY-4.2"
  title: "Testing"
  epic: "EPIC-4"
  priority: P1

  design_rationale: |
    Issue #10 from critical analysis: Testing strategy was absent in
    original handoff. These 3 tests are concrete and verifiable.

  tasks: 3
```

#### TASK-4.2.1: Test /refine without packaging

```yaml
task:
  id: "TASK-4.2.1"
  story: "STORY-4.2"
  title: "Test /refine without packaging (no regression)"
  type: "testing"
  priority: P1
  status: "BLOCKED"

  test_case:
    name: "TC-001: Pipeline Regression Test"
    precondition: "config.yaml packaging.enabled = true"
    input: "Any source text suitable for extraction"
    procedure:
      - "Run /refine with a test input"
      - "Complete extraction pipeline P0-P5"
      - "At P5 completion, verify AskUserQuestion about packaging appears"
      - "Select 'Skip packaging'"
      - "Verify extraction completed normally"
      - "Verify no packaging artifacts created"
    expected_output:
      - "Extraction artifacts in 20-24/ as normal"
      - "STATE.yaml updated with extraction (not packaging)"
      - "Zero pills/skills/asteroids created"
    pass_criteria: "Pipeline P0-P5 unchanged, packaging optional"

  depends_on: ["TASK-3.4.1"]
```

#### TASK-4.2.2: Test /create-pill from existing artifact

```yaml
task:
  id: "TASK-4.2.2"
  story: "STORY-4.2"
  title: "Test /create-pill from existing INS artifact"
  type: "testing"
  priority: P1
  status: "BLOCKED"

  test_case:
    name: "TC-002: Single Pill Creation"
    precondition: "At least 1 INS-* artifact exists in 22-insights/"
    input: "/create-pill {existing INS artifact ID}"
    procedure:
      - "Identify an existing INS artifact (e.g., INS-20260128-001)"
      - "Run /create-pill INS-20260128-001"
      - "Verify pill-forge agent activates"
      - "Verify pill YAML created in 30-pills/{domain}/"
      - "Verify pill passes SC_PILL_001"
      - "Verify _registry.yaml updated"
    expected_output:
      - "PILL-*.yaml file in correct domain subdirectory"
      - "Valid YAML matching knowledge-pill.schema.yaml"
      - "Pill.metadata.confidence <= source INS confidence"
      - "Pill.core.source references original INS"
      - "_registry.yaml contains new entry"
    pass_criteria: "Valid pill created, traceable to source, registered"

  depends_on: ["TASK-3.3.2"]
```

#### TASK-4.2.3: Test /package after mock extraction

```yaml
task:
  id: "TASK-4.2.3"
  story: "STORY-4.2"
  title: "Test /package after mock extraction batch"
  type: "testing"
  priority: P1
  status: "BLOCKED"

  test_case:
    name: "TC-003: Batch Packaging"
    precondition: "Multiple artifacts exist (INS + MTH + CTI)"
    input: "/package (using last batch or manual selection)"
    procedure:
      - "Run /package"
      - "Verify GP0 gate passes (packageable artifacts found)"
      - "Verify parallel execution (pill-forge + skill-smith + asteroid-belt)"
      - "Verify GP1 gate validates all exports"
      - "Verify registries updated"
      - "Verify STATE.yaml packaging metrics updated"
    expected_output:
      - ">= 1 pill in 30-pills/"
      - ">= 1 skill in 31-skills/ (if MTH artifacts exist)"
      - ">= 0 asteroids (only if CTI with intensity >= 5)"
      - "All registries reflect new exports"
      - "STATE.yaml shows packaging metrics"
    pass_criteria: "Batch packaging works end-to-end"

  depends_on: ["TASK-3.3.1"]
```

---

### STORY-4.3: Final Validation

```yaml
story:
  id: "STORY-4.3"
  title: "Final Validation"
  epic: "EPIC-4"
  priority: P1

  tasks: 3
```

#### TASK-4.3.1: Validate Squad Gamma

```yaml
task:
  id: "TASK-4.3.1"
  story: "STORY-4.3"
  title: "Run *validate-squad gamma"
  type: "validation"
  priority: P1
  status: "BLOCKED"

  acceptance_criteria:
    - "Overall score >= 7.0"
    - "All 4 agents pass SC_AGT_001"
    - "Tier structure valid (1 orchestrator, 2 transformers, 1 specialist)"
    - "All contracts exist and are valid"
    - "All handoffs registered"
    - "All gates registered"

  depends_on: ["TASK-4.2.3"]
```

#### TASK-4.3.2: Generate metrics report

```yaml
task:
  id: "TASK-4.3.2"
  story: "STORY-4.3"
  title: "Generate before/after metrics report"
  type: "documentation"
  priority: P1
  status: "BLOCKED"

  report_format: |
    ## PRD-008 Metrics Report

    | Metric | Before (v3.3.0) | After (v3.4.0) | Delta |
    |--------|-----------------|-----------------|-------|
    | Export formats | 0 | 3 | +3 |
    | Squads | 6 | 7 | +1 (Gamma) |
    | Agents | 34 | 38 | +4 |
    | Gates | 18 | 20 | +2 (GP0, GP1) |
    | Handoffs | 18 | 20 | +2 (HO-rm-em, HO-em-tf) |
    | Contracts | 12 | 16 | +4 |
    | Commands | 43 | 47 | +4 |
    | Schemas | 1 | 4 | +3 (base, skill, asteroid) |
    | Knowledge files | 10 | 13 | +3 (packaging) |
    | Pipeline | P0-P5 | P0-P5 + opt-in P6 | +P6 |
    | Version | 3.3.0 | 3.4.0 | bump |

  depends_on: ["TASK-4.3.1"]
```

#### TASK-4.3.3: Update PRD status

```yaml
task:
  id: "TASK-4.3.3"
  story: "STORY-4.3"
  title: "Update PRD-008 status to COMPLETE"
  type: "documentation"
  priority: P1
  status: "BLOCKED"

  actions:
    - "Update PRD-008 status from PROPOSED to COMPLETE"
    - "Log completion in 70-evolution/CHANGELOG.md"
    - "Update STATE.yaml with PRD-008 completion"

  depends_on: ["TASK-4.3.2"]
```

---

### Checkpoint SC_VAL_001

```yaml
checkpoint:
  id: "SC_VAL_001"
  name: "Squad Validated"
  blocking: true
  criteria:
    - "*validate-squad gamma score >= 7.0"
    - "TC-001 passes (no regression)"
    - "TC-002 passes (pill creation)"
    - "TC-003 passes (batch packaging)"
    - "Metrics report generated"
    - "No breaking changes to existing system"
```

---

## Execution Plan

### Phase Sequence

```
+-------------------------------------------------------------------------------------------------------------+
|                                    EXECUTION PHASES                                                          |
+-------------------------------------------------------------------------------------------------------------+
|                                                                                                               |
|  PHASE 1: Foundation (EPIC-1)                                                                                 |
|  ============================                                                                                 |
|                                                                                                               |
|  Batch A (PARALLEL via Task tool):                                                                            |
|  +-----------------------------+  +-----------------------------+  +-----------------------------+            |
|  | TASK-1.1.1: 30-pills/ dirs  |  | TASK-1.1.2: 31-skills/     |  | TASK-1.1.3: 32-asteroids/   |            |
|  +-----------------------------+  +-----------------------------+  +-----------------------------+            |
|                                                                                                               |
|  Sequential:                                                                                                  |
|  +-----------------------------+                                                                              |
|  | TASK-1.2.1: base schema     | --> blocks all other schemas                                                 |
|  +-----------------------------+                                                                              |
|                                                                                                               |
|  Batch B (PARALLEL, after base schema):                                                                       |
|  +-----------------------------+  +-----------------------------+  +-----------------------------+            |
|  | TASK-1.2.2: validate pill   |  | TASK-1.2.3: skill schema   |  | TASK-1.2.4: asteroid schema |            |
|  +-----------------------------+  +-----------------------------+  +-----------------------------+            |
|                                                                                                               |
|  Batch C (PARALLEL):                                                                                          |
|  +-----------------------------+  +-----------------------------+  +-----------------------------+            |
|  | TASK-1.3.1: packaging rules |  | TASK-1.3.2: lifecycle      |  | TASK-1.3.3: mapping         |            |
|  +-----------------------------+  +-----------------------------+  +-----------------------------+            |
|                                                                                                               |
|  >>> Checkpoint SC_FND_001 <<<                                                                                |
|                                                                                                               |
|  PHASE 2: Agents (EPIC-2)                                                                                     |
|  =========================                                                                                    |
|                                                                                                               |
|  Sequential (orchestrator first):                                                                             |
|  +----------------------------------------------+                                                            |
|  | TASK-2.1.1 + 2.1.2 + 2.1.3: export-maestro   |                                                            |
|  +----------------------------------------------+                                                            |
|                                                                                                               |
|  Batch D (PARALLEL, after orchestrator):                                                                      |
|  +-----------------------------+  +-----------------------------+                                             |
|  | TASK-2.2.1+2: pill-forge    |  | TASK-2.3.1+2: skill-smith  |                                             |
|  +-----------------------------+  +-----------------------------+                                             |
|                                                                                                               |
|  Sequential:                                                                                                  |
|  +-----------------------------+                                                                              |
|  | TASK-2.4.1+2: asteroid-belt |                                                                              |
|  +-----------------------------+                                                                              |
|                                                                                                               |
|  >>> Checkpoint SC_AGT_ALL <<<                                                                                |
|                                                                                                               |
|  PHASE 3: Integration (EPIC-3)                                                                                |
|  ==============================                                                                               |
|                                                                                                               |
|  Batch E (PARALLEL):                                                                                          |
|  +---------------+  +---------------+  +---------------+  +---------------+                                   |
|  | contract-em   |  | contract-pf   |  | contract-ss   |  | contract-ab   |                                   |
|  +---------------+  +---------------+  +---------------+  +---------------+                                   |
|                                                                                                               |
|  Batch F (PARALLEL):                                                                                          |
|  +---------------+  +---------------+  +---------------+  +---------------+                                   |
|  | HO-rm-em      |  | HO-em-tf      |  | GP0           |  | GP1           |                                   |
|  +---------------+  +---------------+  +---------------+  +---------------+                                   |
|                                                                                                               |
|  Batch G (PARALLEL):                                                                                          |
|  +---------------+  +---------------+  +---------------+  +---------------+                                   |
|  | /package      |  | /create-pill  |  | /create-skill |  | /pkg-status   |                                   |
|  +---------------+  +---------------+  +---------------+  +---------------+                                   |
|                                                                                                               |
|  Sequential:                                                                                                  |
|  +------------------------------+  +------------------------------+                                           |
|  | TASK-3.4.1: /refine hook     |  | TASK-3.4.2: config.yaml      |                                           |
|  +------------------------------+  +------------------------------+                                           |
|                                                                                                               |
|  >>> Checkpoint SC_INT_001 <<<                                                                                |
|                                                                                                               |
|  PHASE 4: Documentation + Testing + Validation (EPIC-4)                                                       |
|  ======================================================                                                       |
|                                                                                                               |
|  Sequential (docs):                                                                                           |
|  STATE.yaml --> CLAUDE.md --> _index.md --> config.yaml                                                       |
|                                                                                                               |
|  Sequential (tests):                                                                                          |
|  TC-001 (/refine no regression) --> TC-002 (/create-pill) --> TC-003 (/package)                               |
|                                                                                                               |
|  Final:                                                                                                       |
|  *validate-squad gamma --> metrics report --> mark PRD-008 COMPLETE                                           |
|                                                                                                               |
|  >>> Checkpoint SC_VAL_001 <<<                                                                                |
|                                                                                                               |
+-------------------------------------------------------------------------------------------------------------+
```

---

## Success Metrics

```yaml
metrics:

  before:
    system_version: "3.3.0"
    export_formats: 0
    squads: 6
    agents: 34
    gates: 18
    handoffs: 18
    contracts: 12
    commands: 43
    schemas: 1
    knowledge_files: 10
    packaging_commands: 0

  after:
    system_version: "3.4.0"
    export_formats: 3
    squads: 7
    agents: 38
    gates: 20
    handoffs: 20
    contracts: 16
    commands: 47
    schemas: 4
    knowledge_files: 13
    packaging_commands: 4

  validation:
    squad_gamma_score: ">= 7.0"
    all_agents_pass_sc_agt_001: true
    pipeline_regression: false
    pill_creation_works: true
    batch_packaging_works: true
    no_breaking_changes: true
```

---

## Risk Mitigation

```yaml
risks:

  - id: "R1"
    risk: "Export schemas diverge from pill schema over time"
    probability: MEDIUM
    impact: HIGH
    mitigation: |
      - base-export-schema.yaml enforces shared structure
      - Any schema change must update base first
      - Automated validation checks schema inheritance

  - id: "R2"
    risk: "Packaging creates low-quality exports"
    probability: MEDIUM
    impact: MEDIUM
    mitigation: |
      - GP0 filters non-packageable artifacts
      - GP1 validates all exports against quality gates
      - SC_PILL_001/SC_SKILL_001/SC_AST_001 enforce minimums
      - Confidence inheritance prevents inflation

  - id: "R3"
    risk: "/refine regression from post-hook"
    probability: LOW
    impact: HIGH
    mitigation: |
      - Hook is purely additive (appended after P5)
      - Hook only fires if packaging.enabled == true
      - Hook uses AskUserQuestion (never auto-triggers)
      - TC-001 explicitly tests for regression

  - id: "R4"
    risk: "SKILL naming confusion with Claude Code skills"
    probability: MEDIUM
    impact: LOW
    mitigation: |
      - export-maestro documentation clarifies distinction
      - SKILL exports live in 31-skills/ (different from .claude/commands/)
      - ID pattern SKILL-* vs command pattern /command
      - If confusion persists, rename to PLAYBOOK in PRD-009

  - id: "R5"
    risk: "asteroid-belt insufficient depth for standalone agent"
    probability: MEDIUM
    impact: LOW
    mitigation: |
      - Minimum set at 400 lines (not 800)
      - If cannot fill 400 lines with genuine depth, merge into pill-forge
      - Decision point at TASK-2.4.2 validation

  - id: "R6"
    risk: "Registry files become stale"
    probability: MEDIUM
    impact: MEDIUM
    mitigation: |
      - export-maestro updates registries on every packaging operation
      - /package-status command shows registry state
      - Lifecycle auto-deprecation prevents stale-but-active entries

  - id: "R7"
    risk: "Session context limits prevent completing EPICs"
    probability: HIGH
    impact: MEDIUM
    mitigation: |
      - Tasks are atomic and resumable
      - Each checkpoint creates natural handoff point
      - STATE.yaml updated after each EPIC
      - Handoff files created at session boundaries
```

---

## Rollback Plan

```yaml
rollback:
  strategy: "Delete all new files, revert additions to existing files"
  scope: "100% reversible - no existing files modified destructively"

  steps:
    phase_1_rollback:
      - "rm 00-system/schemas/base-export-schema.yaml"
      - "rm 00-system/schemas/knowledge-skill.schema.yaml"
      - "rm 00-system/schemas/knowledge-asteroid.schema.yaml"
      - "rm -rf 31-skills/ 32-asteroids/"
      - "rm -rf 00-system/knowledge/packaging/"
      - "Note: 30-pills/ pre-existed, only remove new files within it"

    phase_2_rollback:
      - "rm agents/export-maestro.md"
      - "rm agents/pill-forge.md"
      - "rm agents/skill-smith.md"
      - "rm agents/asteroid-belt.md"

    phase_3_rollback:
      - "rm 00-system/contracts/contract-export-maestro.md"
      - "rm 00-system/contracts/contract-pill-forge.md"
      - "rm 00-system/contracts/contract-skill-smith.md"
      - "rm 00-system/contracts/contract-asteroid-belt.md"
      - "Revert additions to handoff-protocol.yaml"
      - "Revert additions to gate-definitions.yaml"
      - "rm .claude/commands/AURUM/tasks/package.md"
      - "rm .claude/commands/AURUM/tasks/create-pill.md"
      - "rm .claude/commands/AURUM/tasks/create-skill.md"
      - "rm .claude/commands/AURUM/tasks/package-status.md"

    phase_4_rollback:
      - "Revert STATE.yaml additions (squad gamma, packaging module)"
      - "Revert CLAUDE.md additions (packaging section)"
      - "Revert agents/_index.md additions (Squad Gamma section)"
      - "Revert config.yaml additions (packaging section)"

  preserved:
    - "All 185 existing artifacts (20-25/)"
    - "Pipeline P0-P5 completely untouched"
    - "All 34 existing agents unchanged"
    - "All 12 existing contracts unchanged"
    - "knowledge-pill.schema.yaml (pre-existed)"
    - "30-pills/_registry.yaml (pre-existed)"
```

---

## Deferred to PRD-009

| Component | Rationale for Deferral |
|-----------|----------------------|
| context-matcher agent | No distribution targets exist |
| distributor agent | No external systems to distribute to |
| P7 (DISTRIBUTE) phase | Requires targets to be configured |
| GX0 gate | Distribution gate without distribution |
| 33-distributions/ | Log directory for non-existent distribution |
| target-registry.yaml | Registry of zero targets |
| matching-rules.yaml | Matching for zero targets |
| HO-pf-dist handoff | Handoff to non-existent distributor |
| HO-dist-lc handoff | Handoff from non-existent distributor |
| Squad Zeta contracts (15) | Tech debt acknowledged, separate effort |
| Tool Discovery Engine | Separate PRD scope |

---

## Appendix: Task Checklist

```markdown
## EPIC-1: Foundation & Schemas (P0)

### STORY-1.1: Directory Structure
- [ ] TASK-1.1.1: Create 30-pills/ subdirectories
- [ ] TASK-1.1.2: Create 31-skills/ with _registry.yaml
- [ ] TASK-1.1.3: Create 32-asteroids/ with _registry.yaml

### STORY-1.2: Export Schemas
- [ ] TASK-1.2.1: Create base-export-schema.yaml
- [ ] TASK-1.2.2: Validate existing pill schema
- [ ] TASK-1.2.3: Create knowledge-skill.schema.yaml
- [ ] TASK-1.2.4: Create knowledge-asteroid.schema.yaml

### STORY-1.3: Knowledge Files & Rules
- [ ] TASK-1.3.1: Create packaging-rules.yaml
- [ ] TASK-1.3.2: Create export-lifecycle.yaml
- [ ] TASK-1.3.3: Create artifact-to-export-mapping.yaml

>>> Checkpoint SC_FND_001 <<<

## EPIC-2: Squad Gamma - Packaging Agents (P0)

### STORY-2.1: export-maestro (Orchestrator)
- [ ] TASK-2.1.1: Design orchestration logic
- [ ] TASK-2.1.2: Implement 7-layer agent (800+ lines)
- [ ] TASK-2.1.3: Validate against SC_AGT_001

### STORY-2.2: pill-forge (Transformer)
- [ ] TASK-2.2.1: Implement 7-layer agent (500+ lines)
- [ ] TASK-2.2.2: Validate against SC_AGT_001

### STORY-2.3: skill-smith (Transformer)
- [ ] TASK-2.3.1: Implement 7-layer agent (500+ lines)
- [ ] TASK-2.3.2: Validate against SC_AGT_001

### STORY-2.4: asteroid-belt (Specialist)
- [ ] TASK-2.4.1: Implement 7-layer agent (400+ lines)
- [ ] TASK-2.4.2: Validate against SC_AGT_001

>>> Checkpoint SC_AGT_ALL <<<

## EPIC-3: Integration & Commands (P1)

### STORY-3.1: Contracts
- [ ] TASK-3.1.1: Create contract-export-maestro.md
- [ ] TASK-3.1.2: Create contract-pill-forge.md
- [ ] TASK-3.1.3: Create contract-skill-smith.md
- [ ] TASK-3.1.4: Create contract-asteroid-belt.md

### STORY-3.2: Handoffs & Gates
- [ ] TASK-3.2.1: Add HO-rm-em handoff
- [ ] TASK-3.2.2: Add HO-em-tf handoff
- [ ] TASK-3.2.3: Add GP0 gate
- [ ] TASK-3.2.4: Add GP1 gate

### STORY-3.3: Commands
- [ ] TASK-3.3.1: Create /package command
- [ ] TASK-3.3.2: Create /create-pill command
- [ ] TASK-3.3.3: Create /create-skill command
- [ ] TASK-3.3.4: Create /package-status command

### STORY-3.4: Pipeline Integration
- [ ] TASK-3.4.1: Add post-hook option in /refine
- [ ] TASK-3.4.2: Add packaging section to config.yaml

>>> Checkpoint SC_INT_001 <<<

## EPIC-4: Documentation, Testing & Validation (P1)

### STORY-4.1: Documentation Updates
- [ ] TASK-4.1.1: Update STATE.yaml (aditivo)
- [ ] TASK-4.1.2: Update CLAUDE.md (slim, 15 lines max)
- [ ] TASK-4.1.3: Update agents/_index.md
- [ ] TASK-4.1.4: Update config.yaml

### STORY-4.2: Testing
- [ ] TASK-4.2.1: TC-001 - /refine no regression
- [ ] TASK-4.2.2: TC-002 - /create-pill from existing INS
- [ ] TASK-4.2.3: TC-003 - /package batch packaging

### STORY-4.3: Final Validation
- [ ] TASK-4.3.1: Run *validate-squad gamma
- [ ] TASK-4.3.2: Generate before/after metrics report
- [ ] TASK-4.3.3: Update PRD-008 status to COMPLETE

>>> Checkpoint SC_VAL_001 <<<
```

---

## Summary

```yaml
prd_008:
  title: "AURUM Intelligence Export Engine"
  version: "2.0 (post-critical-analysis)"
  type: "SYSTEM EVOLUTION"

  scope:
    in: "Packaging layer (P6) with 3 export formats"
    out: "Distribution layer (P7) - deferred to PRD-009"

  epics: 4
  stories: 14
  tasks: 38

  new_components:
    agents: 4  # export-maestro, pill-forge, skill-smith, asteroid-belt
    contracts: 4
    handoffs: 2  # HO-rm-em, HO-em-tf
    gates: 2  # GP0, GP1
    commands: 4  # /package, /create-pill, /create-skill, /package-status
    schemas: 3  # base-export, skill, asteroid
    knowledge_files: 3  # packaging-rules, lifecycle, mapping

  target_version: "3.4.0"
  implementation: "100% ADDITIVE"
  rollback: "100% REVERSIBLE"

  critical_analysis_applied:
    issues_identified: 12
    issues_resolved: 12
    loose_ends: 0
```

---

*PRD-008: Intelligence Export Engine*
*Status: PROPOSED | Priority: HIGH | Type: SYSTEM EVOLUTION*
*4 Epics | 14 Stories | 38 Tasks*
*Post-Critical-Analysis v2.0 - 12 issues identified and resolved*
*"Refine. Package. Export. AURUM becomes a Central Intelligence Hub."*
