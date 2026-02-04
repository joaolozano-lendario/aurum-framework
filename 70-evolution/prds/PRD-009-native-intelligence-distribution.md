# PRD-009: Native Intelligence Distribution Engine

> **Status:** COMPLETE
> **Author:** System-Reflector + Barbara Minto MECE Analysis + User Vision
> **Date:** 2026-02-03
> **Completed:** 2026-02-03
> **Priority:** HIGH
> **Type:** SYSTEM EVOLUTION
> **Source:** System-Reflector meta-cognitive analysis + Barbara Minto MECE diagnostic + User ideation session
> **Predecessor:** PRD-008 (Intelligence Export Engine - COMPLETE)
> **Version:** 1.0
> **Implementation:** 5 EPICs executed - Sub-routing, LENS, Dual Output, Integration, Validation

---

## Executive Summary

PRD-008 criou a camada de packaging (Squad Gamma, 4 agents, 3 formatos). Porem, uma analise critica revelou que:

1. **Os exports sao YAML mortos** - ficam no vault sem uso funcional
2. **A taxonomia NAO e MECE** - 3 overlaps e 5 gaps (Barbara Minto diagnostic)
3. **Nao existe saida dual** - conhecimento serve humanos E agentes, mas so tem um formato
4. **Nao existe mecanismo de plug** - exports nao sao instalaveis

PRD-009 resolve isso com:

- **6 formatos base MECE** (PILL, LENS, SKILL, ASTEROID, WIRE, BLUEPRINT) em vez de 3
- **Dual output** - cada export produz YAML (estruturado) + .md (funcional/injetavel)
- **Native Claude Code** - SKILLs viram slash commands reais em `.claude/commands/`
- **Sub-routing** - classificacao fina de INS-* e PAT-* para formato correto
- **Infraestrutura futura** - CATALOG, INSTALL, FEEDBACK (deferidos para PRD-010)

```
                    +------------------+
   ARTIFACTS ------>|  SUB-ROUTING     |
   (INS/FWK/MTH/   |  ENGINE          |
    PAT/CTI/ANAT/   |  (export-maestro)|
    CON/AGT)        +--------+---------+
                             |
              +---------+----+----+---------+----------+-----------+
              v         v         v         v          v           v
         +--------+ +-------+ +-------+ +--------+ +------+ +-----------+
         |  PILL  | | LENS  | | SKILL | |ASTEROID| | WIRE | | BLUEPRINT |
         | SABER  | |PENSAR | | FAZER | |COMUNICAR| |CONECTAR| | ANALISAR |
         +---+----+ +---+---+ +---+---+ +---+----+ +--+---+ +-----+-----+
             |           |         |         |         |           |
             v           v         v         v         v           v
        DUAL OUTPUT: .yaml (structured) + .md (human/agent native)
                                   |
                          SKILL -> .claude/commands/ (installable!)
```

**Scope Phase 1 (PRD-009):** LENS + Sub-routing + Dual Output + Native Skills
**Deferred (PRD-010):** WIRE + BLUEPRINT + CATALOG + INSTALL + FEEDBACK

---

## Problem Statement

### Situacao Atual (pos-PRD-008)

```yaml
current_state:
  system_version: "3.4.0"
  health_score: 96

  strong:
    - "Squad Gamma operational (4 agents, 3 formats)"
    - "GP0/GP1 gates enforce packaging quality"
    - "Lifecycle management (draft->active->deprecated->archived)"
    - "185 artifacts available for packaging"
    - "Opt-in integration with /refine"

  blind_spot:  # System-Reflector analysis
    - "Exports are YAML files - not functional, not installable"
    - "No mechanism to PLUG exports into Claude Code or other systems"
    - "No discovery mechanism - user must know exact export ID"
    - "No feedback loop - no way to know if exports are useful"
    - "No composability - exports are atomic, cant be stacked"

  mece_gaps:  # Barbara Minto diagnostic
    overlaps:
      - "PAT-* has dual nature: heuristic (SKILL) vs connection (WIRE)"
      - "FWK-* sits between PILL (static) and LENS (thinking tool)"
      - "INS-* contains both pure principles (PILL) and mental models (LENS)"
    gaps:
      - "ANAT-* (anatomies) have no export format -> needs BLUEPRINT"
      - "AGT-* (agents) have no export format -> needs BLUEPRINT"
      - "CON-* (connections) have no export format -> needs WIRE"
      - "STPL-* (structural templates) have no export -> needs BLUEPRINT"
      - "SYN-* (synthesis documents) have no export -> needs composition"

  tech_debt:
    - "SKILL naming confusion with Claude Code skills (Risk R4 from PRD-008)"
    - "No dual output (human-readable vs agent-injectable)"
    - "Sub-routing absent - flat artifact->format mapping loses nuance"
```

### Situacao Desejada

```yaml
target_state:
  system_version: "3.5.0"
  health_score: ">= 96 (no regression)"

  new_capabilities:
    - "6 MECE export formats covering all artifact types"
    - "LENS format for mental models and thinking frameworks"
    - "Sub-routing engine for ambiguous artifact types (INS-*, PAT-*)"
    - "Dual output: .yaml (structured) + .md (functional)"
    - "Native Claude Code output: SKILLs become installable slash commands"
    - "PILLs become injectable prompt fragments"
    - "LENSes become reasoning framework prompts"
    - "format-renderer agent for dual-format generation"

  architecture:
    squads: 8  # unchanged (Gamma evolves)
    agents: 40  # +2 (lens-crafter, format-renderer)
    gates: 22  # +2 (GS0 sub-routing, GN0 native validation)
    commands: 51  # +4 (/create-lens, /render-native, /export-catalog, /sub-route-status)
    formats: 6  # +3 (LENS, WIRE placeholder, BLUEPRINT placeholder)
    pipeline: "P0-P5 + opt-in P6 (with sub-routing + dual output)"

  dual_output_vision:
    human_facing:
      pill: "Capsula de conhecimento legivel em Obsidian"
      lens: "Framework de pensamento como nota interativa"
      skill: "Playbook passo-a-passo legivel"
      asteroid: "Brief de conteudo pronto para usar"
    agent_facing:
      pill: "Fragmento injetavel em CLAUDE.md ou prompt"
      lens: "Framework de raciocinio para agents pensarem melhor"
      skill: "Slash command nativo .claude/commands/ (INSTALAVEL)"
      asteroid: "Brief estruturado para content agents"

  preserved:
    - "Pipeline P0-P5 untouched"
    - "All 38 existing agents untouched (export-maestro evolves, not replaced)"
    - "All existing exports remain valid (additive schema changes only)"
    - "GP0/GP1 gates enhanced, not replaced"
    - "Lifecycle management unchanged"
```

---

## Critical Analysis Applied

### Source 1: System-Reflector Meta-Cognitive Analysis

> "O cego spot critico: packaging produz YAML, nao os formatos que realmente funcionam.
> Agent .md files e slash commands sao a moeda corrente do Claude Code.
> YAML no vault = conhecimento morto."

| # | Finding | Severidade | Resolucao PRD-009 |
|---|---------|-----------|-------------------|
| 1 | Exports are dead YAML files | CRITICAL | Dual output: .yaml + .md nativo |
| 2 | No plug mechanism | HIGH | SKILLs -> .claude/commands/ instalaveis |
| 3 | No discovery | MEDIUM | /export-catalog command (basic) |
| 4 | No feedback loop | LOW | Deferred to PRD-010 |
| 5 | No composability | LOW | STACK meta-format deferred to PRD-010 |

### Source 2: Barbara Minto MECE Diagnostic

> "A taxonomia de 3 formatos (PILL, SKILL, ASTEROID) NAO e MECE.
> 3 overlaps, 5 gaps. Taxonomia correta: 6 formatos base."

| # | Issue | Tipo | Resolucao PRD-009 |
|---|-------|------|-------------------|
| 6 | PAT-* dual nature (heuristic vs connection) | OVERLAP | Sub-routing: PAT -> SKILL ou WIRE |
| 7 | FWK-* between PILL and LENS | OVERLAP | Sub-routing: FWK -> PILL ou LENS |
| 8 | INS-* contains principles AND mental models | OVERLAP | Sub-routing: INS -> PILL ou LENS |
| 9 | ANAT-*/AGT-*/STPL-* have no format | GAP | BLUEPRINT format (Phase 3) |
| 10 | CON-* have no format | GAP | WIRE format (Phase 2) |
| 11 | SYN-* have no composition format | GAP | STACK meta-format (Phase 3) |
| 12 | SKILL naming confusion persists | DEBT | Resolve: AURUM SKILL = knowledge skill, Claude skill = slash command. Native output BRIDGES both. |

### Design Decisions

| Decisao | Alternativa Rejeitada | Rationale |
|---------|----------------------|-----------|
| 6 base formats | 3 (PRD-008), 5 (initial proposal), 8 (over-split) | Barbara Minto MECE: 6 is exhaustive + mutually exclusive |
| STACK = meta-format | STACK como base format | Composicao opera SOBRE formatos, nao E um formato |
| CATALOG/INSTALL/FEEDBACK = infra | Incluir como formatos | Sao mecanismos operacionais, nao tipos de conhecimento |
| Sub-routing no GP0 | Flat mapping | INS-* e PAT-* sao ambiguos - classificacao fina necessaria |
| lens-crafter = novo agent | pill-forge com modo LENS | Responsabilidades distintas: compressao (pill) vs estruturacao (lens) |
| format-renderer = novo agent | Cada transformer renderiza | Separation of concerns: transformar != renderizar |
| Phase 1: LENS + Native | Tudo de uma vez | L08: Evoluir incrementalmente |
| WIRE deferred | Incluir em PRD-009 | CON-* sao 3 artifacts - volume nao justifica |
| BLUEPRINT deferred | Incluir em PRD-009 | Requer analise de como exportar agents/ANAT |

---

## 6-Format Taxonomy (MECE-Validated)

```
+===========================================================================+
|                    AURUM EXPORT TAXONOMY v2.0                              |
|                    Barbara Minto MECE-Certified                           |
+===========================================================================+
|                                                                           |
|  FORMATO    | MODO COGNITIVO | FONTE          | NATUREZA                  |
|  -----------|----------------|----------------|---------------------------|
|  PILL       | SABER          | INS-*, FWK-*   | Principio atomico         |
|  LENS       | PENSAR         | INS-*, FWK-*   | Framework de raciocinio   |
|  SKILL      | FAZER          | MTH-*, PAT-*   | Procedimento executavel   |
|  ASTEROID   | COMUNICAR      | CTI-*          | Micro-impacto de conteudo |
|  WIRE       | CONECTAR       | CON-*          | Ponte entre conceitos     |
|  BLUEPRINT  | ANALISAR       | ANAT-*, AGT-*  | Template estrutural       |
|                                                                           |
|  META-FORMATOS (operam SOBRE base formats):                               |
|  STACK      | COMPOR         | Qualquer       | Composicao de N exports   |
|  CATALOG    | DESCOBRIR      | Todos          | Indice pesquisavel        |
|  INSTALL    | PLUGAR         | SKILL, PILL    | Mecanismo de injecao      |
|  FEEDBACK   | APRENDER       | Todos          | Loop de efetividade       |
|                                                                           |
+===========================================================================+
```

### Sub-Routing Decision Tree

```
INS-* Artifact
  |
  +-- Has explicit steps/components? ──── YES ──> Probably FWK misclassified
  |                                               (flag for review)
  +-- Is a mental model / thinking framework? ── YES ──> LENS
  |   (has "when to use", "how to think", perspective shift)
  |
  +-- Is a pure principle / heuristic? ────────── YES ──> PILL
      (atomic truth, actionable rule, pattern)

PAT-* Artifact
  |
  +-- Is a process/behavioral heuristic? ──────── YES ──> SKILL
  |   (repeatable steps, checklist, procedure)
  |
  +-- Is a connection/relationship pattern? ───── YES ──> WIRE (Phase 2)
  |   (bridges concepts, cross-domain link)       Flag for future processing
  |
  +-- Is a system-level pattern? ──────────────── YES ──> PILL (pattern type)
      (meta-observation, recurring phenomenon)

FWK-* Artifact
  |
  +-- Is a thinking framework / analytical lens? ─ YES ──> LENS
  |   (helps REASON about problems, shift perspective)
  |
  +-- Is a structural model / taxonomy? ──────── YES ──> PILL (framework type)
      (describes structure, categorizes, maps)
```

---

## Project Structure

```
+-------------------------------------------------------------------------------------------------------------+
|                              PRD-009 PROJECT HIERARCHY                                                       |
+-------------------------------------------------------------------------------------------------------------+
|                                                                                                               |
|  PRD-009: Native Intelligence Distribution Engine                                                            |
|  |                                                                                                            |
|  +-- EPIC-1: Sub-Routing Intelligence (P0)                                                                   |
|  |   +-- STORY-1.1: Sub-Routing Decision Engine                                                              |
|  |   |   +-- TASK-1.1.1: Design sub-routing decision tree for INS-*                                          |
|  |   |   +-- TASK-1.1.2: Design sub-routing decision tree for PAT-*                                          |
|  |   |   +-- TASK-1.1.3: Design sub-routing decision tree for FWK-*                                          |
|  |   |   +-- TASK-1.1.4: Create sub-routing-rules.yaml knowledge file                                        |
|  |   |                                                                                                        |
|  |   +-- STORY-1.2: Enhance export-maestro                                                                   |
|  |   |   +-- TASK-1.2.1: Add sub-routing logic to export-maestro Layer 1-2                                   |
|  |   |   +-- TASK-1.2.2: Add GS0 gate (Sub-Routing Validation)                                               |
|  |   |   +-- TASK-1.2.3: Update artifact-to-export-mapping.yaml with sub-routes                               |
|  |   |   +-- TASK-1.2.4: Validate enhanced export-maestro against SC_AGT_001                                  |
|  |   |                                                                                                        |
|  |   Checkpoint SC_SRT_001: Sub-routing operational, all decision trees tested                                |
|  |                                                                                                            |
|  +-- EPIC-2: LENS Format & Agent (P0)                                                                        |
|  |   +-- STORY-2.1: LENS Schema & Infrastructure                                                             |
|  |   |   +-- TASK-2.1.1: Create knowledge-lens.schema.yaml (extends base)                                    |
|  |   |   +-- TASK-2.1.2: Create 33-lenses/ directory with _registry.yaml                                     |
|  |   |   +-- TASK-2.1.3: Add LENS to packaging-rules.yaml                                                    |
|  |   |                                                                                                        |
|  |   +-- STORY-2.2: lens-crafter Agent (TRANSFORMER)                                                         |
|  |   |   +-- TASK-2.2.1: Design lens transformation logic                                                    |
|  |   |   +-- TASK-2.2.2: Implement 7-layer lens-crafter (500+ lines)                                         |
|  |   |   +-- TASK-2.2.3: Create contract-lens-crafter.md                                                     |
|  |   |   +-- TASK-2.2.4: Validate against SC_AGT_001                                                         |
|  |   |                                                                                                        |
|  |   +-- STORY-2.3: LENS Commands                                                                            |
|  |   |   +-- TASK-2.3.1: Create /create-lens command                                                         |
|  |   |   +-- TASK-2.3.2: Update /package to include LENS routing                                              |
|  |   |                                                                                                        |
|  |   Checkpoint SC_LENS_001: LENS format operational, agent passes SC_AGT_001                                 |
|  |                                                                                                            |
|  +-- EPIC-3: Native Dual-Output Engine (P0)                                                                  |
|  |   +-- STORY-3.1: format-renderer Agent (EXECUTOR)                                                         |
|  |   |   +-- TASK-3.1.1: Design rendering logic for all 4 formats                                            |
|  |   |   +-- TASK-3.1.2: Implement 7-layer format-renderer (600+ lines)                                      |
|  |   |   +-- TASK-3.1.3: Create contract-format-renderer.md                                                  |
|  |   |   +-- TASK-3.1.4: Validate against SC_AGT_001                                                         |
|  |   |                                                                                                        |
|  |   +-- STORY-3.2: PILL Native Output                                                                       |
|  |   |   +-- TASK-3.2.1: Design PILL .md template (injectable prompt fragment)                                |
|  |   |   +-- TASK-3.2.2: Create tpl-pill-native.md rendering template                                        |
|  |   |                                                                                                        |
|  |   +-- STORY-3.3: LENS Native Output                                                                       |
|  |   |   +-- TASK-3.3.1: Design LENS .md template (reasoning framework prompt)                                |
|  |   |   +-- TASK-3.3.2: Create tpl-lens-native.md rendering template                                        |
|  |   |                                                                                                        |
|  |   +-- STORY-3.4: SKILL Native Output (The Crown Jewel)                                                    |
|  |   |   +-- TASK-3.4.1: Design SKILL -> .claude/commands/ transformation                                    |
|  |   |   +-- TASK-3.4.2: Create tpl-skill-native.md (Claude Code slash command template)                     |
|  |   |   +-- TASK-3.4.3: Integrate with /skill-architect template validation                                  |
|  |   |   +-- TASK-3.4.4: Create .claude/commands/AURUM/skills/ directory structure                            |
|  |   |                                                                                                        |
|  |   +-- STORY-3.5: ASTEROID Native Output                                                                   |
|  |   |   +-- TASK-3.5.1: Design ASTEROID .md template (content brief)                                        |
|  |   |   +-- TASK-3.5.2: Create tpl-asteroid-native.md rendering template                                    |
|  |   |                                                                                                        |
|  |   +-- STORY-3.6: Dual-Output Pipeline Integration                                                         |
|  |   |   +-- TASK-3.6.1: Add GN0 gate (Native Output Validation)                                             |
|  |   |   +-- TASK-3.6.2: Add HO-tf-fr handoff (transformers -> format-renderer)                               |
|  |   |   +-- TASK-3.6.3: Update export-maestro to orchestrate dual output                                    |
|  |   |   +-- TASK-3.6.4: Create /render-native command                                                       |
|  |   |                                                                                                        |
|  |   Checkpoint SC_NAT_001: All 4 formats produce dual output, SKILL installs as slash command               |
|  |                                                                                                            |
|  +-- EPIC-4: Integration & Documentation (P1)                                                                |
|  |   +-- STORY-4.1: Documentation Updates                                                                    |
|  |   |   +-- TASK-4.1.1: Update STATE.yaml (add LENS, format-renderer, sub-routing)                          |
|  |   |   +-- TASK-4.1.2: Update CLAUDE.md (slim addition)                                                    |
|  |   |   +-- TASK-4.1.3: Update agents/_index.md (add lens-crafter, format-renderer)                          |
|  |   |   +-- TASK-4.1.4: Update config.yaml (add LENS format, native output config)                          |
|  |   |                                                                                                        |
|  |   +-- STORY-4.2: Knowledge File Updates                                                                   |
|  |   |   +-- TASK-4.2.1: Update artifact-to-export-mapping.yaml (add LENS routes)                             |
|  |   |   +-- TASK-4.2.2: Update packaging-rules.yaml (add LENS + native rules)                                |
|  |   |   +-- TASK-4.2.3: Create native-output-templates.yaml (rendering specs)                                |
|  |   |                                                                                                        |
|  |   Checkpoint SC_DOC_001: All documentation consistent, no orphan references                                |
|  |                                                                                                            |
|  +-- EPIC-5: Testing & Validation (P1)                                                                       |
|  |   +-- STORY-5.1: Format Tests                                                                             |
|  |   |   +-- TASK-5.1.1: TC-001 - Create LENS from INS with mental model                                     |
|  |   |   +-- TASK-5.1.2: TC-002 - Sub-route INS to PILL vs LENS correctly                                    |
|  |   |   +-- TASK-5.1.3: TC-003 - Generate native SKILL as .claude/commands/ file                             |
|  |   |   +-- TASK-5.1.4: TC-004 - Batch /package with sub-routing + dual output                              |
|  |   |                                                                                                        |
|  |   +-- STORY-5.2: Regression & Validation                                                                  |
|  |   |   +-- TASK-5.2.1: TC-005 - /refine no regression                                                     |
|  |   |   +-- TASK-5.2.2: TC-006 - Existing PILL/SKILL/ASTEROID still valid                                   |
|  |   |   +-- TASK-5.2.3: Run *validate-squad gamma (enhanced)                                                |
|  |   |   +-- TASK-5.2.4: Generate before/after metrics report                                                |
|  |   |   +-- TASK-5.2.5: Update PRD-009 status to COMPLETE                                                   |
|  |   |                                                                                                        |
|  |   Checkpoint SC_VAL_009: All tests pass, squad validates, no regression                                   |
|  |                                                                                                            |
+-------------------------------------------------------------------------------------------------------------+
```

---

## EPIC-1: Sub-Routing Intelligence (P0)

### Overview

```yaml
epic:
  id: "EPIC-1"
  title: "Sub-Routing Intelligence"
  priority: P0
  status: "READY"
  owner: "squad-architect"

  objective: |
    Enhance export-maestro with sub-classification capability.
    Currently, routing is flat: INS->PILL, FWK->PILL, MTH->SKILL, PAT->SKILL, CTI->ASTEROID.
    This misses nuance: an INS about a mental model should be LENS, not PILL.
    Sub-routing adds a second-level classification that examines artifact CONTENT,
    not just artifact TYPE, to determine the correct export format.

  success_criteria:
    - "Sub-routing rules defined for INS-*, PAT-*, FWK-*"
    - "GS0 gate validates sub-routing decisions"
    - "export-maestro Layer 1-2 updated with sub-routing logic"
    - "artifact-to-export-mapping.yaml extended with sub-routes"

  dependencies: []

  stories: 2
  tasks: 8
```

---

### STORY-1.1: Sub-Routing Decision Engine

```yaml
story:
  id: "STORY-1.1"
  title: "Sub-Routing Decision Engine"
  epic: "EPIC-1"
  priority: P0
  status: "READY"

  as_a: "Export pipeline"
  i_want: "Fine-grained classification of ambiguous artifacts"
  so_that: "INS with mental models become LENS, not PILL; PAT with connections become WIRE flags"

  tasks: 4
```

#### TASK-1.1.1: Sub-routing for INS-*

```yaml
task:
  id: "TASK-1.1.1"
  story: "STORY-1.1"
  title: "Design sub-routing decision tree for INS-*"
  type: "design"
  priority: P0
  status: "READY"

  description: |
    INS-* artifacts contain two cognitively distinct types:
    1. PURE PRINCIPLES - atomic truths, heuristics, actionable rules -> PILL
    2. MENTAL MODELS - thinking frameworks, perspective shifts -> LENS

    Design signals that differentiate them.

  decision_signals:
    pill_signals:
      - "Contains a single atomic principle or rule"
      - "Frontmatter has tags like #heuristic, #principle, #rule"
      - "Core insight is a statement (X causes Y, always do Z)"
      - "Applicable without changing how you think"
      - "Content is < 50 lines (compressed knowledge)"

    lens_signals:
      - "Contains 'when to use this framework' or 'how to think about X'"
      - "Frontmatter has tags like #mental-model, #framework, #lens"
      - "Core insight is a perspective shift (see X through Y)"
      - "Requires changing reasoning approach to apply"
      - "Has multiple components or dimensions"
      - "Content describes a WAY OF THINKING, not just a fact"

    ambiguous_resolution:
      - "If both signals present: default to PILL (simpler format)"
      - "If neither clear: flag for user decision via AskUserQuestion"
      - "Confidence threshold: >= 0.7 for auto-routing, else ask user"

  depends_on: []
```

#### TASK-1.1.2: Sub-routing for PAT-*

```yaml
task:
  id: "TASK-1.1.2"
  story: "STORY-1.1"
  title: "Design sub-routing decision tree for PAT-*"
  type: "design"
  priority: P0
  status: "READY"

  description: |
    PAT-* artifacts contain three distinct types:
    1. BEHAVIORAL HEURISTICS - repeatable steps, procedures -> SKILL
    2. CONNECTION PATTERNS - cross-domain bridges -> WIRE (Phase 2, flag)
    3. SYSTEM PATTERNS - meta-observations -> PILL

  decision_signals:
    skill_signals:
      - "Contains executable steps or checklist items"
      - "Frontmatter has tags like #process, #workflow, #checklist"
      - "Pattern describes HOW TO DO something"
      - "Has preconditions and expected outcomes"

    wire_signals:
      - "Connects two or more distinct concepts/domains"
      - "Frontmatter has tags like #connection, #bridge, #cross-domain"
      - "Pattern describes a RELATIONSHIP between things"
      - "Note: Route to WIRE when implemented (Phase 2). For now, flag as WIRE-CANDIDATE"

    pill_signals:
      - "Describes a recurring phenomenon or observation"
      - "Frontmatter has tags like #observation, #meta-pattern"
      - "Pattern is descriptive, not actionable"

  depends_on: []
```

#### TASK-1.1.3: Sub-routing for FWK-*

```yaml
task:
  id: "TASK-1.1.3"
  story: "STORY-1.1"
  title: "Design sub-routing decision tree for FWK-*"
  type: "design"
  priority: P0
  status: "READY"

  description: |
    FWK-* artifacts sit between PILL and LENS:
    1. STRUCTURAL MODELS - taxonomies, categorizations -> PILL (framework type)
    2. THINKING FRAMEWORKS - analytical lenses, reasoning tools -> LENS

  decision_signals:
    pill_signals:
      - "Framework describes a static structure or taxonomy"
      - "Components are categories, not reasoning steps"
      - "Used to CLASSIFY or MAP, not to THINK differently"

    lens_signals:
      - "Framework provides a WAY TO ANALYZE problems"
      - "Components are dimensions of analysis or reasoning steps"
      - "Used to SHIFT PERSPECTIVE or structure thinking"
      - "Has 'when to apply' and 'what it reveals'"

  depends_on: []
```

#### TASK-1.1.4: Create sub-routing-rules.yaml

```yaml
task:
  id: "TASK-1.1.4"
  story: "STORY-1.1"
  title: "Create sub-routing-rules.yaml knowledge file"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  description: |
    Consolidate all sub-routing decision trees into a single knowledge file
    that export-maestro loads as part of Layer 1.

  output:
    file: "00-system/knowledge/packaging/sub-routing-rules.yaml"

  content_spec: |
    sub_routing:
      version: "1.0.0"

      rules:
        INS:
          default: "pill"
          sub_routes:
            - target: "lens"
              signals: [mental_model_tags, perspective_shift, multi_dimensional]
              confidence_threshold: 0.7
            - target: "pill"
              signals: [atomic_principle, single_rule, direct_application]
              confidence_threshold: 0.5  # lower bar = default

        PAT:
          default: "skill"
          sub_routes:
            - target: "skill"
              signals: [executable_steps, process_tags, how_to]
              confidence_threshold: 0.5
            - target: "wire_candidate"  # flagged for Phase 2
              signals: [cross_domain, relationship, bridge_tags]
              confidence_threshold: 0.7
            - target: "pill"
              signals: [meta_observation, descriptive, recurring]
              confidence_threshold: 0.6

        FWK:
          default: "pill"
          sub_routes:
            - target: "lens"
              signals: [analytical_framework, reasoning_tool, perspective_shift]
              confidence_threshold: 0.7
            - target: "pill"
              signals: [taxonomy, classification, structural_model]
              confidence_threshold: 0.5

      fallback:
        action: "ask_user"
        tool: "AskUserQuestion"
        question: "Nao consigo classificar {artifact_id} automaticamente. Qual formato?"
        options: ["PILL", "LENS", "SKILL", "Flag para futuro"]

  depends_on: ["TASK-1.1.1", "TASK-1.1.2", "TASK-1.1.3"]
```

---

### STORY-1.2: Enhance export-maestro

```yaml
story:
  id: "STORY-1.2"
  title: "Enhance export-maestro with Sub-Routing"
  epic: "EPIC-1"
  priority: P0
  status: "READY"

  as_a: "Packaging orchestrator"
  i_want: "Sub-routing capability in my classification logic"
  so_that: "I route artifacts to the correct format based on content, not just type"

  modification_scope: "ADDITIVE - new logic in Layer 1-2, no existing logic removed"

  tasks: 4
```

#### TASK-1.2.1: Add sub-routing to export-maestro

```yaml
task:
  id: "TASK-1.2.1"
  story: "STORY-1.2"
  title: "Add sub-routing logic to export-maestro Layer 1-2"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  description: |
    Modify export-maestro.md to add sub-routing capability:

    Layer 1 additions:
    - Load sub-routing-rules.yaml
    - Know LENS format exists and routes to lens-crafter

    Layer 2 additions:
    - Sub-classification logic: examine artifact content + tags + structure
    - Signal matching against sub-routing-rules.yaml
    - Confidence scoring for sub-route decisions
    - Fallback to AskUserQuestion when ambiguous

    Layer 3 additions:
    - Route to lens-crafter (new) in addition to pill-forge, skill-smith, asteroid-belt
    - After transformation, route to format-renderer for dual output

  modification_scope: |
    ADDITIVE to existing export-maestro.md:
    - Add ~200 lines to Layer 1 (sub-routing knowledge)
    - Add ~150 lines to Layer 2 (sub-routing cognition)
    - Add ~100 lines to Layer 3 (lens-crafter routing + format-renderer orchestration)
    - Update Layer 7 handoff to include lens-crafter and format-renderer
    Expected new total: ~2800 lines (from 2364)

  depends_on: ["TASK-1.1.4"]
```

#### TASK-1.2.2: Add GS0 gate

```yaml
task:
  id: "TASK-1.2.2"
  story: "STORY-1.2"
  title: "Add GS0 gate (Sub-Routing Validation)"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  gate_spec:
    id: "GS0"
    name: "Sub-Routing Validation"
    phase_transition: "GP0 -> P6-SUBROUTE -> P6-TRANSFORM"
    question: "Sub-routing decisions validas para todos artifacts?"
    condition:
      metric: "all_sub_routes_resolved"
      operator: "=="
      threshold: true
    evaluation:
      auto_pass: "All artifacts have confident sub-route (>= threshold)"
      ask_user: "Some artifacts have ambiguous sub-route"
      auto_fail: "Sub-routing rules file missing or invalid"
    on_pass:
      action: "CONTINUE"
      log: "GS0 PASS: {counts by format} sub-routed"
    on_ask:
      tool: "AskUserQuestion"
      question: "Artifact {id} pode ser {format_a} ou {format_b}. Qual prefere?"

  depends_on: []
```

#### TASK-1.2.3: Update artifact-to-export-mapping.yaml

```yaml
task:
  id: "TASK-1.2.3"
  story: "STORY-1.2"
  title: "Update mapping with sub-routes"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  description: |
    Extend artifact-to-export-mapping.yaml to include LENS as target:

    INS-*:
      can_produce: ["pill", "lens"]  # was: ["pill"]
      sub_routing: "See sub-routing-rules.yaml"

    FWK-*:
      can_produce: ["pill", "lens"]  # was: ["pill"]
      sub_routing: "See sub-routing-rules.yaml"

    PAT-*:
      can_produce: ["skill", "pill", "wire_candidate"]  # was: ["skill", "pill"]
      sub_routing: "See sub-routing-rules.yaml"

  modification_scope: "ADDITIVE - new targets added, existing preserved"

  depends_on: ["TASK-1.1.4"]
```

#### TASK-1.2.4: Validate enhanced export-maestro

```yaml
task:
  id: "TASK-1.2.4"
  story: "STORY-1.2"
  title: "Validate enhanced export-maestro against SC_AGT_001"
  type: "validation"
  priority: P0
  status: "BLOCKED"

  acceptance_criteria:
    - "Lines >= 2500 (enhanced from 2364)"
    - "All 7 layers present (enhanced L1, L2, L3, L7)"
    - "Sub-routing logic documented in Layer 2"
    - "lens-crafter handoff in Layer 7"
    - "format-renderer handoff in Layer 7"

  depends_on: ["TASK-1.2.1"]
```

---

### Checkpoint SC_SRT_001

```yaml
checkpoint:
  id: "SC_SRT_001"
  name: "Sub-Routing Operational"
  blocking: true
  criteria:
    - "sub-routing-rules.yaml exists and is valid"
    - "export-maestro enhanced with sub-routing (>= 2500 lines)"
    - "GS0 gate defined and executable"
    - "artifact-to-export-mapping.yaml updated with LENS targets"
    - "INS-* correctly sub-routed in test case"
  on_fail: "Fix sub-routing before EPIC-2"
```

---

## EPIC-2: LENS Format & Agent (P0)

### Overview

```yaml
epic:
  id: "EPIC-2"
  title: "LENS Format & Agent"
  priority: P0
  status: "READY"
  owner: "squad-architect"

  objective: |
    Create the 4th active export format: LENS.
    LENSes are thinking frameworks - they help you REASON differently.
    Unlike PILLs (atomic facts) or SKILLs (executable steps),
    LENSes provide a PERSPECTIVE to view problems through.

    Examples from existing vault:
    - "Cynefin Framework" (INS about complexity) -> LENS (analytical framework)
    - "MECE Principle" (INS about structure) -> LENS (thinking tool)
    - "Jobs To Be Done" (FWK about customer needs) -> LENS (analytical lens)

  success_criteria:
    - "knowledge-lens.schema.yaml extends base schema"
    - "33-lenses/ directory exists with _registry.yaml"
    - "lens-crafter agent passes SC_AGT_001 (500+ lines)"
    - "/create-lens command operational"
    - "/package routes LENS-eligible artifacts correctly"

  dependencies: ["EPIC-1"]

  stories: 3
  tasks: 9
```

---

### STORY-2.1: LENS Schema & Infrastructure

```yaml
story:
  id: "STORY-2.1"
  title: "LENS Schema & Infrastructure"
  epic: "EPIC-2"
  priority: P0
  status: "READY"

  tasks: 3
```

#### TASK-2.1.1: Create knowledge-lens.schema.yaml

```yaml
task:
  id: "TASK-2.1.1"
  story: "STORY-2.1"
  title: "Create knowledge-lens.schema.yaml"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  description: |
    Create the LENS schema extending base-export-schema.yaml.
    LENSes are THINKING FRAMEWORKS derived from INS-* (mental models)
    and FWK-* (analytical frameworks). They differ from PILLs in:
    - Having multiple dimensions/perspectives
    - Providing a WAY TO THINK, not just a fact
    - Including "when to apply" and "what it reveals"
    - Being designed for reasoning enhancement

  output:
    file: "00-system/schemas/knowledge-lens.schema.yaml"

  schema_spec: |
    # Extends: base-export-schema.yaml
    lens:
      # From base: id, type, domain, version, core, injection, lifecycle, metadata

      id:
        pattern: "LENS-{TYPE}-{DOMAIN}-YYYYMMDD-SEQ"
        example: "LENS-MDL-strategy-20260203-001"

      type:
        enum: ["mental-model", "analytical-framework", "reasoning-tool", "perspective"]
        descriptions:
          mental-model: "Mental model that changes how you see a domain (80-150 lines)"
          analytical-framework: "Multi-dimensional analysis tool (100-200 lines)"
          reasoning-tool: "Structured thinking procedure (60-120 lines)"
          perspective: "Single perspective shift for reframing (40-80 lines)"

      # LENS-SPECIFIC FIELDS
      optics:
        dimensions:
          description: "The dimensions/axes this lens provides for analysis"
          type: "array"
          min_items: 2
          required: true
        when_to_use:
          description: "Situations where this lens is most valuable"
          type: "array"
          min_items: 2
          required: true
        what_it_reveals:
          description: "What becomes visible when looking through this lens"
          type: "string"
          required: true
        what_it_hides:
          description: "Blind spots - what this lens misses"
          type: "string"
          required: true
        complements:
          description: "Other lenses that pair well with this one"
          type: "array"
          required: false
        application_prompt:
          description: "Prompt template for activating this lens in reasoning"
          type: "string"
          required: true
          example: "Analyze {X} through the Cynefin lens: is this problem simple, complicated, complex, or chaotic?"

      # Source mapping
      source_mapping:
        primary_sources: ["INS-*", "FWK-*"]
        sub_route: "mental_model or analytical_framework signals"

    quality_gate:
      name: "SC_LENS_001"
      requirements:
        - field: "core.one_liner"
          rule: "max 140 characters"
        - field: "optics.dimensions"
          rule: ">= 2 dimensions"
        - field: "optics.when_to_use"
          rule: ">= 2 situations"
        - field: "optics.what_it_reveals"
          rule: "non-empty"
        - field: "optics.what_it_hides"
          rule: "non-empty (CRITICAL: every lens has blind spots)"
        - field: "optics.application_prompt"
          rule: "non-empty, contains {placeholder}"
        - field: "metadata.confidence"
          rule: ">= 0.6"

    storage:
      root: "33-lenses/"
      filename_pattern: "LENS-{TYPE}-{slug}-SEQ.yaml"

  depends_on: []
```

#### TASK-2.1.2: Create 33-lenses/ directory

```yaml
task:
  id: "TASK-2.1.2"
  story: "STORY-2.1"
  title: "Create 33-lenses/ directory with _registry.yaml"
  type: "infrastructure"
  priority: P0
  status: "READY"

  output:
    structure: |
      33-lenses/
        _registry.yaml
        _native/          # Dual-output .md files
        strategy/
        thinking/
        analysis/
        pkm/

  depends_on: []
```

#### TASK-2.1.3: Update packaging-rules.yaml

```yaml
task:
  id: "TASK-2.1.3"
  story: "STORY-2.1"
  title: "Add LENS to packaging-rules.yaml"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  addition_spec: |
    # Add to artifact_to_export section:
    INS:
      secondary_target: "lens"  # NEW
      lens_types: ["mental-model", "perspective"]
      lens_conditions:
        - "Artifact describes a way of thinking"
        - "Has multiple dimensions or perspectives"
        - "Sub-routing signals match LENS"

    FWK:
      secondary_target: "lens"  # NEW
      lens_types: ["analytical-framework", "reasoning-tool"]
      lens_conditions:
        - "Framework is an analysis tool"
        - "Has 'when to apply' context"
        - "Sub-routing signals match LENS"

    # Add compression ratio:
    transform_rules:
      compression_ratio:
        lens: "1:0.4"  # 100 lines artifact -> ~40 lines lens

  depends_on: ["TASK-2.1.1"]
```

---

### STORY-2.2: lens-crafter Agent

```yaml
story:
  id: "STORY-2.2"
  title: "lens-crafter Agent (TRANSFORMER)"
  epic: "EPIC-2"
  priority: P0
  status: "READY"

  as_a: "Export pipeline"
  i_want: "A specialized agent that transforms INS+FWK into LENSes"
  so_that: "Mental models and thinking frameworks become reusable reasoning tools"

  target_state:
    lines: "500+"
    role: "TRANSFORMER"
    tier: "Tier 1"

  tasks: 4
```

#### TASK-2.2.1: Design lens transformation logic

```yaml
task:
  id: "TASK-2.2.1"
  story: "STORY-2.2"
  title: "Design lens transformation logic"
  type: "design"
  priority: P0
  status: "READY"

  description: |
    Design how lens-crafter transforms an INS/FWK artifact into a LENS export.

  transformation_logic: |
    INPUT: INS-* or FWK-* artifact (sub-routed to LENS by export-maestro)

    1. EXTRACT core framework:
       - Identify the central perspective shift
       - Extract dimensions/axes of analysis
       - Identify when this lens is most useful

    2. STRUCTURE as LENS:
       - optics.dimensions: the analytical axes
       - optics.when_to_use: concrete situations
       - optics.what_it_reveals: what becomes visible
       - optics.what_it_hides: blind spots (NEVER skip this)
       - optics.application_prompt: template for activating the lens

    3. VALIDATE:
       - SC_LENS_001 quality gate
       - Fidelity check (L01): every claim traceable to source
       - Confidence inheritance: lens.confidence <= source.confidence

    4. DUAL OUTPUT PREP:
       - YAML -> 33-lenses/{domain}/
       - Pass to format-renderer for .md generation

  critical_principle: |
    A LENS is NOT a compressed summary (that's a PILL).
    A LENS is a TOOL FOR THINKING. The test: does reading this change
    HOW someone reasons about a problem? If yes -> LENS. If it just
    informs them of a fact -> PILL.

  depends_on: []
```

#### TASK-2.2.2: Implement lens-crafter

```yaml
task:
  id: "TASK-2.2.2"
  story: "STORY-2.2"
  title: "Implement 7-layer lens-crafter (500+ lines)"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  layer_spec:
    layer_1_knowledge:
      - "knowledge-lens.schema.yaml"
      - "INS-* and FWK-* frontmatter schemas"
      - "packaging-rules.yaml (LENS transform rules)"
      - "SC_LENS_001 quality gate"
      - "Mental models from PKM literature (Munger, Farnam Street)"

    layer_2_cognition:
      - "Artifact -> LENS type mapping (INS->mental-model, FWK->analytical-framework)"
      - "Dimension extraction: identify axes of analysis"
      - "Blind spot detection: what does this lens MISS?"
      - "Application prompt generation: create activatable template"
      - "Complement identification: what pairs with this lens?"

    layer_3_execution:
      - "Read source artifact (INS or FWK)"
      - "Extract dimensions and perspective"
      - "Generate application_prompt template"
      - "Write lens YAML to 33-lenses/{domain}/"
      - "Validate against SC_LENS_001"
      - "Return to export-maestro for format-renderer handoff"

    layer_4_personality:
      - "Identity: Optician - crafts precision lenses for clearer thinking"
      - "Inspirations: Charlie Munger (mental models), Shane Parrish (Farnam Street)"
      - "Style: Analytical, multi-dimensional, perspective-aware"
      - "Values: Clarity of thought, blind spot honesty, applicability"

    layer_5_context:
      - "Single mode: One artifact -> one lens"
      - "Complementary mode: Identify lens complements from vault"
      - "Revalidation mode: Update lens from updated source"

    layer_6_metacognition:
      - "Bias: Lens inflation (making everything a lens when it's just a fact)"
      - "Bias: Blind spot blindness (skipping what_it_hides because it's hard)"
      - "Bias: Prompt genericness (application_prompt too vague to be useful)"
      - "Self-check: Can I actually THINK DIFFERENTLY using this lens?"

    layer_7_kb_integration:
      - "Receives from: export-maestro (artifact_id + sub-route confirmation)"
      - "Returns to: export-maestro (lens_id + validation result)"
      - "Hands off to: format-renderer (for .md generation)"
      - "Loads: knowledge-lens.schema.yaml, packaging-rules.yaml"

  output:
    file: "agents/lens-crafter.md"
    min_lines: 500

  depends_on: ["TASK-2.2.1", "TASK-2.1.1"]
```

#### TASK-2.2.3: Create contract-lens-crafter.md

```yaml
task:
  id: "TASK-2.2.3"
  story: "STORY-2.2"
  title: "Create contract-lens-crafter.md"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  contract_spec:
    identity:
      id: "lens-crafter"
      type: "TRANSFORMER"
      layer: "Transformation"
      squad: "Gamma (Output Engine)"

    input_schema:
      required:
        - artifact_id: "INS-* or FWK-* artifact sub-routed to LENS"
        - sub_route_confidence: "Confidence of sub-routing decision"
      optional:
        - packaging_config: "Override default transform rules"

    output_schema:
      primary:
        - lens_yaml: "LENS-*.yaml file in 33-lenses/{domain}/"
        - validation_result: "SC_LENS_001 pass/fail with details"
      secondary:
        - complementary_lenses: "Suggested lens pairings from vault"

    quality_commitments:
      - "Every lens has non-empty what_it_hides (blind spots)"
      - "application_prompt contains at least one {placeholder}"
      - "Fidelity: every claim traceable to source (L01)"
      - "Confidence never inflated during transformation"

  depends_on: ["TASK-2.2.2"]
```

#### TASK-2.2.4: Validate lens-crafter

```yaml
task:
  id: "TASK-2.2.4"
  story: "STORY-2.2"
  title: "Validate lens-crafter against SC_AGT_001"
  type: "validation"
  priority: P0
  status: "BLOCKED"

  acceptance_criteria:
    - "Lines >= 500"
    - "All 7 layers present"
    - "voice_dna with always_use/never_use"
    - "3+ output_examples showing INS->LENS and FWK->LENS"
    - "5+ anti_patterns"
    - "Handoffs to/from export-maestro and format-renderer"

  depends_on: ["TASK-2.2.2"]
```

---

### STORY-2.3: LENS Commands

```yaml
story:
  id: "STORY-2.3"
  title: "LENS Commands"
  epic: "EPIC-2"
  priority: P0
  status: "READY"

  tasks: 2
```

#### TASK-2.3.1: Create /create-lens command

```yaml
task:
  id: "TASK-2.3.1"
  story: "STORY-2.3"
  title: "Create /create-lens command"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  command_spec:
    name: "create-lens"
    location: ".claude/commands/AURUM/tasks/create-lens.md"
    trigger: "/AURUM:tasks:create-lens"

    flow:
      - "1. EXECUTE: Read the specified artifact"
      - "2. EXECUTE: Validate artifact is INS-* or FWK-*"
      - "3. EXECUTE: Confirm LENS sub-route (auto or ask user)"
      - "4. EXECUTE: Load lens-crafter agent"
      - "5. EXECUTE: Transform artifact to LENS"
      - "6. EXECUTE: Validate against SC_LENS_001"
      - "7. EXECUTE: Write LENS YAML to 33-lenses/{domain}/"
      - "8. EXECUTE: Pass to format-renderer for .md native output"
      - "9. EXECUTE: Update 33-lenses/_registry.yaml"
      - "10. PRESENT: Created lens summary"

  depends_on: ["TASK-2.2.4"]
```

#### TASK-2.3.2: Update /package for LENS routing

```yaml
task:
  id: "TASK-2.3.2"
  story: "STORY-2.3"
  title: "Update /package to include LENS routing"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  description: |
    Modify /package command to route LENS-eligible artifacts to lens-crafter.
    This is ADDITIVE - existing routing to pill-forge/skill-smith/asteroid-belt unchanged.

  depends_on: ["TASK-1.2.1", "TASK-2.2.4"]
```

---

### Checkpoint SC_LENS_001

```yaml
checkpoint:
  id: "SC_LENS_001"
  name: "LENS Format Operational"
  blocking: true
  criteria:
    - "knowledge-lens.schema.yaml exists and extends base"
    - "33-lenses/ directory exists with _registry.yaml"
    - "lens-crafter agent >= 500 lines, passes SC_AGT_001"
    - "contract-lens-crafter.md exists"
    - "/create-lens command functional"
    - "/package routes to lens-crafter correctly"
  on_fail: "Fix LENS infrastructure before EPIC-3"
```

---

## EPIC-3: Native Dual-Output Engine (P0)

### Overview

```yaml
epic:
  id: "EPIC-3"
  title: "Native Dual-Output Engine"
  priority: P0
  status: "READY"
  owner: "squad-architect"

  objective: |
    THE core deliverable of PRD-009. Every export format produces TWO outputs:

    1. YAML (.yaml) - Structured data in vault folders (30-*/31-*/32-*/33-*)
       Purpose: Programmatic access, validation, registry, lifecycle tracking.

    2. NATIVE (.md) - Functional, human/agent-readable format
       Purpose: ACTUAL USE. Injectable prompts, installable skills, reasoning tools.

    The SKILL native output is the "crown jewel": it produces an actual
    .claude/commands/ file that the user can invoke as a slash command.
    This bridges AURUM knowledge → Claude Code executable capability.

  success_criteria:
    - "format-renderer agent operational (600+ lines, SC_AGT_001)"
    - "PILL native = injectable prompt fragment"
    - "LENS native = reasoning framework prompt"
    - "SKILL native = .claude/commands/AURUM/skills/*.md slash command"
    - "ASTEROID native = content brief"
    - "GN0 gate validates native output quality"
    - "All dual outputs produced automatically during packaging"

  dependencies: ["EPIC-1", "EPIC-2"]

  stories: 6
  tasks: 16
```

---

### STORY-3.1: format-renderer Agent

```yaml
story:
  id: "STORY-3.1"
  title: "format-renderer Agent (EXECUTOR)"
  epic: "EPIC-3"
  priority: P0
  status: "READY"

  as_a: "Export pipeline"
  i_want: "An agent that renders YAML exports into native .md formats"
  so_that: "Exports become functional artifacts, not just data files"

  design_rationale: |
    Separation of concerns: transformers (pill-forge, skill-smith, etc.) focus on
    WHAT knowledge to extract. format-renderer focuses on HOW to present it.
    This avoids modifying 4 existing agents and centralizes rendering logic.

  target_state:
    lines: "600+"
    role: "EXECUTOR"
    tier: "Tier 2"

  tasks: 4
```

#### TASK-3.1.1: Design rendering logic

```yaml
task:
  id: "TASK-3.1.1"
  story: "STORY-3.1"
  title: "Design rendering logic for all 4 active formats"
  type: "design"
  priority: P0
  status: "READY"

  description: |
    Define how each YAML export is rendered to its native .md format.

  rendering_specs:
    pill:
      input: "PILL-*.yaml from 30-pills/"
      output: "30-pills/_native/PILL-*.md"
      format: |
        Injectable prompt fragment. Short, atomic, copy-pasteable.
        Structure:
        - One-liner (bold)
        - Core principle (2-3 sentences)
        - When to apply (bullets)
        - Example (concrete)
        - Source reference
      target_audience: "Humans (reading) + Agents (prompt injection)"
      max_lines: 30

    lens:
      input: "LENS-*.yaml from 33-lenses/"
      output: "33-lenses/_native/LENS-*.md"
      format: |
        Reasoning framework prompt. Structured for thinking.
        Structure:
        - Framework name + one-liner
        - Dimensions (as analysis axes)
        - When to use (situations)
        - Application prompt (ready to use)
        - What it reveals + What it hides
        - Complementary lenses
      target_audience: "Humans (reasoning) + Agents (analytical prompt)"
      max_lines: 60

    skill:
      input: "SKILL-*.yaml from 31-skills/"
      output_1: "31-skills/_native/SKILL-*.md"  # Human-readable playbook
      output_2: ".claude/commands/AURUM/skills/SKILL-*.md"  # INSTALLABLE slash command
      format_human: |
        Step-by-step playbook. Actionable, clear.
        Structure:
        - Skill name + one-liner
        - Preconditions checklist
        - Steps (numbered, with details)
        - Expected outcome
        - Rollback plan
      format_agent: |
        Native Claude Code slash command. Follows /skill-architect template.
        Structure:
        - Frontmatter (title, description, triggers)
        - Activation instructions
        - Step-by-step execution for Claude
        - Validation criteria
        - Output format
      target_audience: "Humans (playbook) + Claude Code (executable skill)"
      THIS_IS_THE_CROWN_JEWEL: true

    asteroid:
      input: "AST-*.yaml from 32-asteroids/"
      output: "32-asteroids/_native/AST-*.md"
      format: |
        Content brief. High-impact, ready-to-use.
        Structure:
        - Hook/angle (bold, attention-grabbing)
        - Core payload (the insight)
        - Suggested use (where to deploy)
        - Intensity rating
      target_audience: "Humans (content creation) + Agents (content brief injection)"
      max_lines: 20

  depends_on: []
```

#### TASK-3.1.2: Implement format-renderer

```yaml
task:
  id: "TASK-3.1.2"
  story: "STORY-3.1"
  title: "Implement 7-layer format-renderer (600+ lines)"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  layer_spec:
    layer_1_knowledge:
      - "All 4 export schemas (pill, lens, skill, asteroid)"
      - "Native output templates (tpl-pill-native, tpl-lens-native, etc.)"
      - "Claude Code slash command format (from /skill-architect)"
      - "Obsidian markdown conventions"
      - "Prompt engineering best practices for injectable fragments"

    layer_2_cognition:
      - "Format detection: which schema is this export?"
      - "Audience adaptation: human-readable vs agent-injectable"
      - "Template selection: which rendering template to use"
      - "Quality assessment: is the rendered output useful?"
      - "SKILL dual-output logic: playbook + slash command"

    layer_3_execution:
      - "Read export YAML"
      - "Detect format (PILL/LENS/SKILL/ASTEROID)"
      - "Load appropriate rendering template"
      - "Render to .md (human-facing)"
      - "For SKILL: also render to .claude/commands/ format"
      - "Write rendered files to _native/ subdirectories"
      - "Validate against GN0 gate"

    layer_4_personality:
      - "Identity: Typographer - renders raw data into beautiful, functional documents"
      - "Inspirations: Edward Tufte (information design), Matthew Carter (type design)"
      - "Style: Clean, functional, purposeful - every word earns its place"
      - "Values: Readability, utility, fidelity to source"

    layer_5_context:
      - "Single mode: Render one export to native format"
      - "Batch mode: Render all exports from a packaging run"
      - "Re-render mode: Update native output when YAML changes"

    layer_6_metacognition:
      - "Bias: Over-decoration (adding formatting that reduces clarity)"
      - "Bias: Template rigidity (forcing content into template even when it doesn't fit)"
      - "Bias: Agent-centric (writing for Claude, forgetting human reader)"
      - "Self-check: Would a human find this useful? Would an agent find this actionable?"

    layer_7_kb_integration:
      - "Receives from: export-maestro (export_ids + format type)"
      - "Returns to: export-maestro (native_output_paths + validation)"
      - "Loads: rendering templates, skill-architect format"

  output:
    file: "agents/format-renderer.md"
    min_lines: 600

  depends_on: ["TASK-3.1.1"]
```

#### TASK-3.1.3: Create contract-format-renderer.md

```yaml
task:
  id: "TASK-3.1.3"
  story: "STORY-3.1"
  title: "Create contract-format-renderer.md"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  contract_spec:
    identity:
      id: "format-renderer"
      type: "EXECUTOR"
      layer: "Rendering"
      squad: "Gamma (Output Engine)"

    input_schema:
      required:
        - export_id: "ID of the export to render (PILL-*, LENS-*, SKILL-*, AST-*)"
        - format_type: "pill | lens | skill | asteroid"
        - yaml_path: "Path to the YAML export file"

    output_schema:
      primary:
        - native_md_path: "Path to rendered .md file in _native/"
        - skill_command_path: "Path to .claude/commands/ file (SKILL only)"
      secondary:
        - validation_result: "GN0 pass/fail"
        - render_stats: "Lines, sections, completeness"

    quality_commitments:
      - "Every rendered .md is standalone (no external dependencies)"
      - "SKILL slash commands follow /skill-architect format"
      - "Human-readable outputs are Obsidian-compatible"
      - "No content added beyond source YAML (L01 fidelity)"

  depends_on: ["TASK-3.1.2"]
```

#### TASK-3.1.4: Validate format-renderer

```yaml
task:
  id: "TASK-3.1.4"
  story: "STORY-3.1"
  title: "Validate format-renderer against SC_AGT_001"
  type: "validation"
  priority: P0
  status: "BLOCKED"

  acceptance_criteria:
    - "Lines >= 600"
    - "All 7 layers present"
    - "4 rendering modes (PILL, LENS, SKILL, ASTEROID)"
    - "SKILL dual-output (playbook + slash command)"
    - "Handoffs to/from export-maestro"

  depends_on: ["TASK-3.1.2"]
```

---

### STORY-3.2: PILL Native Output

```yaml
story:
  id: "STORY-3.2"
  title: "PILL Native Output"
  epic: "EPIC-3"
  priority: P0
  tasks: 2
```

#### TASK-3.2.1: Design PILL .md template

```yaml
task:
  id: "TASK-3.2.1"
  story: "STORY-3.2"
  title: "Design PILL .md template (injectable prompt fragment)"
  type: "design"
  priority: P0
  status: "READY"

  template_spec: |
    ---
    type: knowledge-pill
    id: {pill_id}
    source: {source_artifact_id}
    domain: {domain}
    confidence: {confidence}
    ---

    **{one_liner}**

    {core_essence - 2-3 sentences max}

    **Quando aplicar:**
    - {trigger_1}
    - {trigger_2}

    **Exemplo:** {concrete_example}

    > Fonte: [[{source_artifact}]] | Confianca: {confidence}

  design_principles:
    - "Max 30 lines - must be copy-pasteable into any context"
    - "Self-contained - no external links required to understand"
    - "Injectable - works as standalone prompt fragment"
    - "Obsidian-compatible frontmatter for vault integration"

  depends_on: []
```

#### TASK-3.2.2: Create tpl-pill-native.md

```yaml
task:
  id: "TASK-3.2.2"
  story: "STORY-3.2"
  title: "Create tpl-pill-native.md rendering template"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  output:
    file: "70-templates/tpl-pill-native.md"

  depends_on: ["TASK-3.2.1"]
```

---

### STORY-3.3: LENS Native Output

```yaml
story:
  id: "STORY-3.3"
  title: "LENS Native Output"
  epic: "EPIC-3"
  priority: P0
  tasks: 2
```

#### TASK-3.3.1: Design LENS .md template

```yaml
task:
  id: "TASK-3.3.1"
  story: "STORY-3.3"
  title: "Design LENS .md template (reasoning framework prompt)"
  type: "design"
  priority: P0
  status: "READY"

  template_spec: |
    ---
    type: knowledge-lens
    id: {lens_id}
    source: {source_artifact_id}
    domain: {domain}
    lens_type: {type}
    ---

    # {lens_name}

    > {one_liner}

    ## Dimensoes de Analise
    {foreach dimension}
    - **{dimension_name}**: {dimension_description}
    {/foreach}

    ## Quando Usar
    {foreach situation}
    - {situation}
    {/foreach}

    ## Prompt de Aplicacao
    > {application_prompt}

    ## O Que Esta Lente Revela
    {what_it_reveals}

    ## O Que Esta Lente Esconde
    {what_it_hides}

    ## Lentes Complementares
    {foreach complement}
    - [[{complement_lens}]]
    {/foreach}

    ---
    > Fonte: [[{source_artifact}]] | Confianca: {confidence}

  design_principles:
    - "Max 60 lines - structured for quick reference"
    - "Application prompt is the KEY section - must be immediately usable"
    - "what_it_hides is MANDATORY - every lens has blind spots"
    - "Obsidian-compatible with wiki-links to complements"

  depends_on: []
```

#### TASK-3.3.2: Create tpl-lens-native.md

```yaml
task:
  id: "TASK-3.3.2"
  story: "STORY-3.3"
  title: "Create tpl-lens-native.md rendering template"
  type: "implementation"
  priority: P0
  status: "BLOCKED"
  output:
    file: "70-templates/tpl-lens-native.md"
  depends_on: ["TASK-3.3.1"]
```

---

### STORY-3.4: SKILL Native Output (The Crown Jewel)

```yaml
story:
  id: "STORY-3.4"
  title: "SKILL Native Output (The Crown Jewel)"
  epic: "EPIC-3"
  priority: P0
  status: "READY"

  as_a: "User and Agent"
  i_want: "SKILLs that become INSTALLABLE Claude Code slash commands"
  so_that: "Knowledge extracted by AURUM becomes executable capability in Claude Code"

  design_vision: |
    THIS IS THE CORE OF THE USER'S VISION.

    A methodology extracted from a YouTube video about productivity...
    ...refined through the AURUM pipeline...
    ...packaged as a SKILL by skill-smith...
    ...rendered by format-renderer as a .claude/commands/ file...
    ...becomes an actual /my-productivity-method command in Claude Code.

    The user can then invoke this command in ANY Claude Code session.
    Knowledge -> Extraction -> Packaging -> Native Skill -> Executable.

    This is the "installable driver" concept realized.

  tasks: 4
```

#### TASK-3.4.1: Design SKILL -> .claude/commands/ transformation

```yaml
task:
  id: "TASK-3.4.1"
  story: "STORY-3.4"
  title: "Design SKILL -> .claude/commands/ transformation"
  type: "design"
  priority: P0
  status: "READY"

  description: |
    Design how a SKILL YAML becomes a native Claude Code slash command.

  transformation_logic: |
    INPUT: SKILL-*.yaml from 31-skills/

    HUMAN OUTPUT (31-skills/_native/):
      Standard playbook .md (steps, pre/post conditions, rollback)

    AGENT OUTPUT (.claude/commands/AURUM/skills/):
      Native Claude Code slash command following this structure:

      ```markdown
      # {Skill Name} - {One Liner}

      > **ESTE COMANDO EXECUTA. USA FERRAMENTAS. CRIA RESULTADOS.**
      > Fonte: {source_artifact_id} | Confianca: {confidence}

      ## CONTEXTO
      {Preconditions as checklist}

      ## PASSO 1: {step_1_title}
      EXECUTE: {step_1_action}
      {step_1_details}

      ## PASSO N: {step_n_title}
      EXECUTE: {step_n_action}

      ## RESULTADO ESPERADO
      {postconditions}

      ## SE ALGO DER ERRADO
      {rollback instructions}
      ```

    NAMING: SKILL-WRK-productivity-001 -> skill-productivity-001.md
    LOCATION: .claude/commands/AURUM/skills/skill-productivity-001.md
    INVOCATION: /AURUM:skills:skill-productivity-001

  validation: |
    The rendered slash command MUST:
    - Use EXECUTE: prefix for actionable steps (AURUM LIVE pattern)
    - Be self-contained (no references to YAML or vault files)
    - Include source attribution
    - Include rollback/error handling
    - Follow /skill-architect template conventions

  depends_on: []
```

#### TASK-3.4.2: Create tpl-skill-native.md

```yaml
task:
  id: "TASK-3.4.2"
  story: "STORY-3.4"
  title: "Create tpl-skill-native.md (Claude Code slash command template)"
  type: "implementation"
  priority: P0
  status: "BLOCKED"
  output:
    file: "70-templates/tpl-skill-native.md"
  depends_on: ["TASK-3.4.1"]
```

#### TASK-3.4.3: Integrate with /skill-architect

```yaml
task:
  id: "TASK-3.4.3"
  story: "STORY-3.4"
  title: "Integrate with /skill-architect template validation"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  description: |
    Ensure rendered SKILL slash commands pass /skill-architect validation.
    The format-renderer should produce output compatible with the
    skill-architect's expected structure.

    This may require reading the skill-architect skill to understand
    its template expectations, then aligning tpl-skill-native.md.

  depends_on: ["TASK-3.4.2"]
```

#### TASK-3.4.4: Create skills directory structure

```yaml
task:
  id: "TASK-3.4.4"
  story: "STORY-3.4"
  title: "Create .claude/commands/AURUM/skills/ directory"
  type: "infrastructure"
  priority: P0
  status: "READY"

  output:
    structure: |
      .claude/commands/AURUM/skills/
        _README.md  # Explains auto-generated skills from AURUM packaging

  depends_on: []
```

---

### STORY-3.5: ASTEROID Native Output

```yaml
story:
  id: "STORY-3.5"
  title: "ASTEROID Native Output"
  epic: "EPIC-3"
  priority: P0
  tasks: 2
```

#### TASK-3.5.1: Design ASTEROID .md template

```yaml
task:
  id: "TASK-3.5.1"
  story: "STORY-3.5"
  title: "Design ASTEROID .md template (content brief)"
  type: "design"
  priority: P0
  status: "READY"

  template_spec: |
    ---
    type: knowledge-asteroid
    id: {asteroid_id}
    source: {source_artifact_id}
    intensity: {intensity}/10
    ---

    **{hook_or_angle}**

    {payload - the core micro-insight, max 500 chars}

    **Uso sugerido:** {effect - where to deploy this}
    **Validade:** {shelf_life or "Evergreen"}

    > Fonte: [[{source_artifact}]] | Intensidade: {intensity}/10

  design_principles:
    - "Max 20 lines - this is a MICRO-impact unit"
    - "Hook is the first thing you see - must grab attention"
    - "Payload is compressed to maximum density"
    - "Immediately usable for content creation"

  depends_on: []
```

#### TASK-3.5.2: Create tpl-asteroid-native.md

```yaml
task:
  id: "TASK-3.5.2"
  story: "STORY-3.5"
  title: "Create tpl-asteroid-native.md rendering template"
  type: "implementation"
  priority: P0
  status: "BLOCKED"
  output:
    file: "70-templates/tpl-asteroid-native.md"
  depends_on: ["TASK-3.5.1"]
```

---

### STORY-3.6: Dual-Output Pipeline Integration

```yaml
story:
  id: "STORY-3.6"
  title: "Dual-Output Pipeline Integration"
  epic: "EPIC-3"
  priority: P0
  tasks: 4
```

#### TASK-3.6.1: Add GN0 gate

```yaml
task:
  id: "TASK-3.6.1"
  story: "STORY-3.6"
  title: "Add GN0 gate (Native Output Validation)"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  gate_spec:
    id: "GN0"
    name: "Native Output Validation"
    phase_transition: "P6-TRANSFORM -> P6-RENDER -> P6-COMPLETE"
    question: "Native outputs validos e funcionais?"
    condition:
      metric: "all_native_outputs_valid"
      operator: "=="
      threshold: true
    evaluation:
      auto_pass: "All .md files generated, SKILL slash commands valid"
      ask_user: "Some renders have warnings"
      auto_fail: "Render failure or SKILL command invalid"
    on_pass:
      action: "CONTINUE"
      log: "GN0 PASS: {count} native outputs generated"
    on_fail:
      action: "FIX_AND_RETRY"
      max_retries: 2

  depends_on: []
```

#### TASK-3.6.2: Add HO-tf-fr handoff

```yaml
task:
  id: "TASK-3.6.2"
  story: "STORY-3.6"
  title: "Add HO-tf-fr handoff (transformers -> format-renderer)"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  handoff_spec:
    id: "HO-tf-fr"
    from: "[pill-forge | lens-crafter | skill-smith | asteroid-belt]"
    to: "format-renderer"
    phase_transition: "P6-TRANSFORM -> P6-RENDER"
    payload:
      export_id: "required - ID of created export"
      format_type: "required - pill | lens | skill | asteroid"
      yaml_path: "required - path to YAML export file"
    pattern: "fan-in (all transformers feed into single renderer)"

  depends_on: []
```

#### TASK-3.6.3: Update export-maestro orchestration

```yaml
task:
  id: "TASK-3.6.3"
  story: "STORY-3.6"
  title: "Update export-maestro to orchestrate dual output"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  description: |
    Enhanced P6 pipeline:

    GP0 -> GS0 (sub-routing) -> P6-TRANSFORM (parallel transformers)
        -> P6-RENDER (format-renderer, parallel per export)
        -> GN0 (native validation) -> GP1 (quality) -> P6-COMPLETE

    export-maestro now orchestrates an additional step: after transformers
    produce YAML, format-renderer produces native .md outputs.

  depends_on: ["TASK-1.2.1", "TASK-3.1.2"]
```

#### TASK-3.6.4: Create /render-native command

```yaml
task:
  id: "TASK-3.6.4"
  story: "STORY-3.6"
  title: "Create /render-native command"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  command_spec:
    name: "render-native"
    location: ".claude/commands/AURUM/tasks/render-native.md"
    description: "Re-render native .md output for an existing export"

    flow:
      - "1. EXECUTE: Read export YAML"
      - "2. EXECUTE: Load format-renderer agent"
      - "3. EXECUTE: Render to native .md"
      - "4. EXECUTE: For SKILL, also render to .claude/commands/"
      - "5. PRESENT: Rendered output summary"

    use_case: |
      When you want to re-render an existing export without re-transforming.
      Useful after template updates or manual YAML edits.

  depends_on: ["TASK-3.1.4"]
```

---

### Checkpoint SC_NAT_001

```yaml
checkpoint:
  id: "SC_NAT_001"
  name: "Native Dual-Output Operational"
  blocking: true
  criteria:
    - "format-renderer agent >= 600 lines, passes SC_AGT_001"
    - "All 4 rendering templates exist (pill, lens, skill, asteroid)"
    - "PILL native output is injectable prompt fragment"
    - "LENS native output is reasoning framework prompt"
    - "SKILL native output installs as .claude/commands/ slash command"
    - "ASTEROID native output is content brief"
    - "GN0 gate validates all native outputs"
    - "/render-native command functional"
```

---

## EPIC-4: Integration & Documentation (P1)

### Overview

```yaml
epic:
  id: "EPIC-4"
  title: "Integration & Documentation"
  priority: P1
  status: "READY"
  owner: "squad-architect"

  objective: |
    Wire all PRD-009 additions into the AURUM ecosystem.
    Update all documentation, knowledge files, and configuration.

  dependencies: ["EPIC-3"]

  stories: 2
  tasks: 7
```

---

### STORY-4.1: Documentation Updates

```yaml
story:
  id: "STORY-4.1"
  title: "Documentation Updates"
  epic: "EPIC-4"
  priority: P1
  tasks: 4
```

#### TASK-4.1.1: Update STATE.yaml

```yaml
task:
  id: "TASK-4.1.1"
  story: "STORY-4.1"
  title: "Update STATE.yaml"
  type: "implementation"
  priority: P1
  status: "BLOCKED"

  additions:
    system_version: "3.5.0"
    agents_total: 40  # +2 (lens-crafter, format-renderer)
    gates_total: 24  # +4 (GS0, GN0 + 2 existing enhanced)
    commands_total: 51  # +4 (create-lens, render-native, export-catalog, sub-route-status)
    formats: 4  # active: PILL, LENS, SKILL, ASTEROID (WIRE/BLUEPRINT placeholders)
    by_type:
      TRANSFORMER: 3  # +1 lens-crafter (was 2)
      EXECUTOR: 11  # +1 format-renderer (was 10)

    gamma_squad_updated:
      agents:
        - export-maestro  # ENHANCED
        - pill-forge
        - lens-crafter  # NEW
        - skill-smith
        - asteroid-belt
        - format-renderer  # NEW
      total: 6  # was 4

  depends_on: ["TASK-3.6.3"]
```

#### TASK-4.1.2: Update CLAUDE.md

```yaml
task:
  id: "TASK-4.1.2"
  story: "STORY-4.1"
  title: "Update CLAUDE.md (slim addition)"
  type: "implementation"
  priority: P1
  status: "BLOCKED"

  addition_spec: |
    Update Packaging module section:

    ### 8. PACKAGING (Squad Gamma) - v2.0 Native Output
    ```
    Pipeline: GP0 -> GS0(sub-route) -> P6(parallel transformers) -> P6-RENDER(format-renderer) -> GN0 -> GP1
    Agents:   export-maestro -> {pill-forge, lens-crafter, skill-smith, asteroid-belt} -> format-renderer
    Formats:  PILL (SABER), LENS (PENSAR), SKILL (FAZER), ASTEROID (COMUNICAR)
    Native:   SKILLs -> .claude/commands/ | PILLs -> injectable prompts | LENSes -> reasoning frameworks
    Commands: /package, /create-pill, /create-lens, /create-skill, /render-native, /package-status
    Output:   30-pills/, 31-skills/, 32-asteroids/, 33-lenses/ (each with _native/ for .md)
    ```

    Update counts: 40 agents, 8 squads, 24 gates

  max_lines_changed: 12

  depends_on: ["TASK-4.1.1"]
```

#### TASK-4.1.3: Update agents/_index.md

```yaml
task:
  id: "TASK-4.1.3"
  story: "STORY-4.1"
  title: "Update agents/_index.md"
  type: "implementation"
  priority: P1
  status: "BLOCKED"

  additions: |
    Update Squad Gamma section:

    | Agent | Type | Role | Lines |
    |-------|------|------|-------|
    | export-maestro | ORCHESTRATOR | Master Packager + Sub-Router | ~2,800 |
    | pill-forge | TRANSFORMER | INS+FWK -> Pills | 1,764 |
    | lens-crafter | TRANSFORMER | INS+FWK -> Lenses (NEW) | 500+ |
    | skill-smith | TRANSFORMER | MTH+PAT -> Skills | 2,077 |
    | asteroid-belt | SPECIALIST | CTI -> Asteroids | 1,278 |
    | format-renderer | EXECUTOR | YAML -> Native .md Output (NEW) | 600+ |

    Update totals: 40 agents, TRANSFORMER: 3, EXECUTOR: 11

  depends_on: ["TASK-3.1.4", "TASK-2.2.4"]
```

#### TASK-4.1.4: Update config.yaml

```yaml
task:
  id: "TASK-4.1.4"
  story: "STORY-4.1"
  title: "Update config.yaml"
  type: "implementation"
  priority: P1
  status: "BLOCKED"

  additions: |
    packaging:
      formats:
        # Existing (unchanged):
        pills: { ... }
        skills: { ... }
        asteroids: { ... }

        # NEW:
        lenses:
          enabled: true
          source_types: ["INS-*", "FWK-*"]
          output_dir: "33-lenses/"
          min_confidence: 0.6
          sub_routing: true  # requires sub-routing-rules.yaml

      native_output:
        enabled: true
        render_on_package: true  # auto-render after transform
        skill_install: true  # copy SKILL natives to .claude/commands/
        skill_install_dir: ".claude/commands/AURUM/skills/"

      sub_routing:
        enabled: true
        rules_file: "00-system/knowledge/packaging/sub-routing-rules.yaml"
        ask_on_ambiguous: true
        confidence_threshold: 0.7

  depends_on: []
```

---

### STORY-4.2: Knowledge File Updates

```yaml
story:
  id: "STORY-4.2"
  title: "Knowledge File Updates"
  epic: "EPIC-4"
  priority: P1
  tasks: 3
```

#### TASK-4.2.1: Update artifact-to-export-mapping.yaml

```yaml
task:
  id: "TASK-4.2.1"
  story: "STORY-4.2"
  title: "Update mapping with LENS routes"
  type: "implementation"
  priority: P1
  status: "BLOCKED"
  depends_on: ["TASK-1.2.3"]
```

#### TASK-4.2.2: Update packaging-rules.yaml

```yaml
task:
  id: "TASK-4.2.2"
  story: "STORY-4.2"
  title: "Update packaging-rules with LENS + native rules"
  type: "implementation"
  priority: P1
  status: "BLOCKED"
  depends_on: ["TASK-2.1.3"]
```

#### TASK-4.2.3: Create native-output-templates.yaml

```yaml
task:
  id: "TASK-4.2.3"
  story: "STORY-4.2"
  title: "Create native-output-templates.yaml"
  type: "implementation"
  priority: P1
  status: "BLOCKED"

  description: |
    Knowledge file that documents all native output templates,
    their target audiences, and rendering rules.

  output:
    file: "00-system/knowledge/packaging/native-output-templates.yaml"

  depends_on: ["TASK-3.2.2", "TASK-3.3.2", "TASK-3.4.2", "TASK-3.5.2"]
```

---

## EPIC-5: Testing & Validation (P1)

### Overview

```yaml
epic:
  id: "EPIC-5"
  title: "Testing & Validation"
  priority: P1
  status: "READY"
  owner: "squad-architect"

  dependencies: ["EPIC-4"]

  stories: 2
  tasks: 9
```

---

### STORY-5.1: Format Tests

```yaml
story:
  id: "STORY-5.1"
  title: "Format Tests"
  epic: "EPIC-5"
  priority: P1
  tasks: 4
```

#### TASK-5.1.1: TC-001 - LENS creation

```yaml
task:
  id: "TASK-5.1.1"
  story: "STORY-5.1"
  title: "TC-001 - Create LENS from INS with mental model"
  type: "testing"
  priority: P1
  status: "BLOCKED"

  test_case:
    name: "TC-001: LENS Creation"
    precondition: "INS-* artifact with mental model characteristics exists"
    procedure:
      - "Identify an INS artifact with mental model signals"
      - "Run /create-lens {artifact_id}"
      - "Verify sub-routing classifies as LENS (not PILL)"
      - "Verify LENS YAML created in 33-lenses/"
      - "Verify native .md created in 33-lenses/_native/"
      - "Verify SC_LENS_001 passes"
      - "Verify what_it_hides is non-empty"
      - "Verify application_prompt contains {placeholder}"
    pass_criteria: "Valid LENS created with dual output"

  depends_on: ["TASK-2.3.1"]
```

#### TASK-5.1.2: TC-002 - Sub-routing accuracy

```yaml
task:
  id: "TASK-5.1.2"
  story: "STORY-5.1"
  title: "TC-002 - Sub-route INS to PILL vs LENS correctly"
  type: "testing"
  priority: P1
  status: "BLOCKED"

  test_case:
    name: "TC-002: Sub-Routing Accuracy"
    precondition: "Multiple INS-* artifacts exist (some principles, some mental models)"
    procedure:
      - "Select 2 INS artifacts: one pure principle, one mental model"
      - "Run /package or manually trigger sub-routing"
      - "Verify pure principle -> PILL"
      - "Verify mental model -> LENS"
    pass_criteria: "Sub-routing correctly differentiates PILL vs LENS"

  depends_on: ["TASK-1.2.4"]
```

#### TASK-5.1.3: TC-003 - Native SKILL as slash command

```yaml
task:
  id: "TASK-5.1.3"
  story: "STORY-5.1"
  title: "TC-003 - Generate native SKILL as .claude/commands/ file"
  type: "testing"
  priority: P1
  status: "BLOCKED"

  test_case:
    name: "TC-003: Native SKILL Installation"
    precondition: "SKILL-* export exists in 31-skills/"
    procedure:
      - "Run /render-native on an existing SKILL export"
      - "Verify .claude/commands/AURUM/skills/ file created"
      - "Verify file follows slash command format"
      - "Verify file has EXECUTE: prefixed steps"
      - "Verify file is invokable as /AURUM:skills:{name}"
    pass_criteria: "SKILL becomes installable slash command"

  depends_on: ["TASK-3.4.3"]
```

#### TASK-5.1.4: TC-004 - Batch with sub-routing + dual output

```yaml
task:
  id: "TASK-5.1.4"
  story: "STORY-5.1"
  title: "TC-004 - Batch /package with sub-routing + dual output"
  type: "testing"
  priority: P1
  status: "BLOCKED"

  test_case:
    name: "TC-004: Full Pipeline"
    procedure:
      - "Run /package on a batch with mixed artifacts"
      - "Verify sub-routing classifies INS correctly (PILL vs LENS)"
      - "Verify all transformers produce YAML"
      - "Verify format-renderer produces native .md for each"
      - "Verify SKILL natives appear in .claude/commands/"
      - "Verify all registries updated"
    pass_criteria: "End-to-end packaging with sub-routing and dual output"

  depends_on: ["TASK-3.6.3"]
```

---

### STORY-5.2: Regression & Validation

```yaml
story:
  id: "STORY-5.2"
  title: "Regression & Validation"
  epic: "EPIC-5"
  priority: P1
  tasks: 5
```

#### TASK-5.2.1: TC-005 - No regression

```yaml
task:
  id: "TASK-5.2.1"
  story: "STORY-5.2"
  title: "TC-005 - /refine no regression"
  type: "testing"
  priority: P1
  status: "BLOCKED"
  depends_on: ["TASK-3.6.3"]
```

#### TASK-5.2.2: TC-006 - Existing exports still valid

```yaml
task:
  id: "TASK-5.2.2"
  story: "STORY-5.2"
  title: "TC-006 - Existing PILL/SKILL/ASTEROID still valid"
  type: "testing"
  priority: P1
  status: "BLOCKED"
  depends_on: ["TASK-3.6.3"]
```

#### TASK-5.2.3: Validate Squad Gamma

```yaml
task:
  id: "TASK-5.2.3"
  story: "STORY-5.2"
  title: "Run *validate-squad gamma (enhanced)"
  type: "validation"
  priority: P1
  status: "BLOCKED"

  acceptance_criteria:
    - "Overall score >= 7.0"
    - "All 6 agents pass SC_AGT_001"
    - "Tier structure valid (1 orchestrator, 3 transformers, 1 specialist, 1 executor)"
    - "All contracts exist"
    - "Sub-routing functional"
    - "Dual output operational"

  depends_on: ["TASK-5.2.2"]
```

#### TASK-5.2.4: Generate metrics report

```yaml
task:
  id: "TASK-5.2.4"
  story: "STORY-5.2"
  title: "Generate before/after metrics report"
  type: "documentation"
  priority: P1
  status: "BLOCKED"

  report_format: |
    ## PRD-009 Metrics Report

    | Metric | Before (v3.4.0) | After (v3.5.0) | Delta |
    |--------|-----------------|-----------------|-------|
    | Export formats | 3 | 4 active + 2 placeholder | +1 (LENS) |
    | Agents | 38 | 40 | +2 (lens-crafter, format-renderer) |
    | Gates | 20 | 24 | +4 (GS0, GN0, + 2 enhanced) |
    | Commands | 47 | 51 | +4 |
    | Schemas | 4 | 5 | +1 (knowledge-lens) |
    | Knowledge files | 13 | 15 | +2 (sub-routing, native-templates) |
    | Native outputs | 0 | 4 formats | +4 |
    | Installable skills | 0 | Yes | NEW |
    | Sub-routing | No | Yes (INS, PAT, FWK) | NEW |
    | Version | 3.4.0 | 3.5.0 | bump |

  depends_on: ["TASK-5.2.3"]
```

#### TASK-5.2.5: Mark PRD-009 COMPLETE

```yaml
task:
  id: "TASK-5.2.5"
  story: "STORY-5.2"
  title: "Update PRD-009 status to COMPLETE"
  type: "documentation"
  priority: P1
  status: "BLOCKED"
  depends_on: ["TASK-5.2.4"]
```

---

### Checkpoint SC_VAL_009

```yaml
checkpoint:
  id: "SC_VAL_009"
  name: "PRD-009 Validated"
  blocking: true
  criteria:
    - "TC-001 through TC-006 all PASS"
    - "*validate-squad gamma score >= 7.0"
    - "All 6 Gamma agents pass SC_AGT_001"
    - "SKILL native output installs as slash command"
    - "Sub-routing differentiates PILL vs LENS correctly"
    - "No regression on existing functionality"
    - "Metrics report generated"
```

---

## Execution Plan

### Phase Sequence

```
+-------------------------------------------------------------------------------------------------------------+
|                                    EXECUTION PHASES                                                          |
+-------------------------------------------------------------------------------------------------------------+
|                                                                                                               |
|  PHASE 1: Sub-Routing (EPIC-1)                                                                               |
|  ==============================                                                                               |
|                                                                                                               |
|  Batch A (PARALLEL):                                                                                          |
|  +-----------------------------+  +-----------------------------+  +-----------------------------+            |
|  | TASK-1.1.1: INS sub-route   |  | TASK-1.1.2: PAT sub-route   |  | TASK-1.1.3: FWK sub-route   |            |
|  +-----------------------------+  +-----------------------------+  +-----------------------------+            |
|                                                                                                               |
|  Sequential:                                                                                                  |
|  +----------------------------------------------+                                                            |
|  | TASK-1.1.4: sub-routing-rules.yaml            | --> blocks export-maestro enhancement                      |
|  +----------------------------------------------+                                                            |
|                                                                                                               |
|  Sequential:                                                                                                  |
|  +----------------------------------------------+  +----------------------------+                            |
|  | TASK-1.2.1: Enhance export-maestro            |  | TASK-1.2.2: GS0 gate      |                            |
|  +----------------------------------------------+  +----------------------------+                            |
|                                                                                                               |
|  Batch B (PARALLEL):                                                                                          |
|  +-----------------------------+  +-----------------------------+                                             |
|  | TASK-1.2.3: Update mapping  |  | TASK-1.2.4: Validate maestro|                                             |
|  +-----------------------------+  +-----------------------------+                                             |
|                                                                                                               |
|  >>> Checkpoint SC_SRT_001 <<<                                                                                |
|                                                                                                               |
|  PHASE 2: LENS Format (EPIC-2)                                                                                |
|  ==============================                                                                               |
|                                                                                                               |
|  Batch C (PARALLEL):                                                                                          |
|  +-----------------------------+  +-----------------------------+                                             |
|  | TASK-2.1.1: LENS schema     |  | TASK-2.1.2: 33-lenses/ dir  |                                             |
|  +-----------------------------+  +-----------------------------+                                             |
|                                                                                                               |
|  Sequential:                                                                                                  |
|  +----------------------------------------------+                                                            |
|  | TASK-2.1.3: Update packaging-rules            |                                                            |
|  +----------------------------------------------+                                                            |
|                                                                                                               |
|  Sequential:                                                                                                  |
|  +----------------------------------------------+                                                            |
|  | TASK-2.2.1-4: lens-crafter agent + contract   |                                                            |
|  +----------------------------------------------+                                                            |
|                                                                                                               |
|  Batch D (PARALLEL):                                                                                          |
|  +-----------------------------+  +-----------------------------+                                             |
|  | TASK-2.3.1: /create-lens    |  | TASK-2.3.2: Update /package  |                                             |
|  +-----------------------------+  +-----------------------------+                                             |
|                                                                                                               |
|  >>> Checkpoint SC_LENS_001 <<<                                                                               |
|                                                                                                               |
|  PHASE 3: Native Output Engine (EPIC-3)                                                                       |
|  =======================================                                                                      |
|                                                                                                               |
|  Sequential:                                                                                                  |
|  +----------------------------------------------+                                                            |
|  | TASK-3.1.1-4: format-renderer agent + contract|                                                            |
|  +----------------------------------------------+                                                            |
|                                                                                                               |
|  Batch E (PARALLEL):                                                                                          |
|  +---------------+  +---------------+  +---------------+  +---------------+                                   |
|  | PILL template  |  | LENS template |  | SKILL template|  | AST template  |                                   |
|  +---------------+  +---------------+  +---------------+  +---------------+                                   |
|                                                                                                               |
|  Sequential:                                                                                                  |
|  +----------------------------------------------+                                                            |
|  | TASK-3.4.3: /skill-architect integration      |                                                            |
|  +----------------------------------------------+                                                            |
|                                                                                                               |
|  Batch F (PARALLEL):                                                                                          |
|  +---------------+  +---------------+  +---------------+  +---------------+                                   |
|  | GN0 gate      |  | HO-tf-fr      |  | maestro orch. |  | /render-native|                                   |
|  +---------------+  +---------------+  +---------------+  +---------------+                                   |
|                                                                                                               |
|  >>> Checkpoint SC_NAT_001 <<<                                                                                |
|                                                                                                               |
|  PHASE 4: Integration + Testing (EPIC-4 + EPIC-5)                                                            |
|  =================================================                                                           |
|                                                                                                               |
|  Sequential (docs): STATE.yaml -> CLAUDE.md -> _index.md -> config.yaml                                      |
|  Sequential (knowledge): mapping -> rules -> templates                                                        |
|  Sequential (tests): TC-001 -> TC-002 -> TC-003 -> TC-004 -> TC-005 -> TC-006                                |
|  Final: *validate-squad -> metrics -> mark COMPLETE                                                           |
|                                                                                                               |
|  >>> Checkpoint SC_VAL_009 <<<                                                                                |
|                                                                                                               |
+-------------------------------------------------------------------------------------------------------------+
```

---

## Success Metrics

```yaml
metrics:

  before:
    system_version: "3.4.0"
    export_formats: 3
    agents: 38
    gates: 20
    commands: 47
    schemas: 4
    native_outputs: 0
    installable_skills: false
    sub_routing: false

  after:
    system_version: "3.5.0"
    export_formats: 4  # +1 LENS (WIRE/BLUEPRINT as placeholders)
    agents: 40  # +2
    gates: 24  # +4
    commands: 51  # +4
    schemas: 5  # +1
    native_outputs: 4  # PILL, LENS, SKILL, ASTEROID
    installable_skills: true
    sub_routing: true

  validation:
    squad_gamma_score: ">= 7.0"
    all_agents_pass_sc_agt_001: true
    pipeline_regression: false
    lens_creation_works: true
    sub_routing_accurate: true
    skill_installs_as_command: true
    no_breaking_changes: true
```

---

## Risk Mitigation

```yaml
risks:

  - id: "R1"
    risk: "Sub-routing incorrectly classifies artifacts"
    probability: MEDIUM
    impact: MEDIUM
    mitigation: |
      - Confidence threshold (0.7) for auto-routing
      - Fallback to AskUserQuestion on ambiguity
      - User can override any sub-route decision
      - GS0 gate validates all sub-routes before transformation

  - id: "R2"
    risk: "LENS format too similar to PILL in practice"
    probability: MEDIUM
    impact: LOW
    mitigation: |
      - SC_LENS_001 requires what_it_hides + application_prompt
      - These fields differentiate LENS from PILL structurally
      - lens-crafter Layer 6 metacognition detects lens inflation
      - If convergence occurs, merge LENS into PILL as subtype in PRD-010

  - id: "R3"
    risk: "Native SKILL slash commands are low quality"
    probability: MEDIUM
    impact: HIGH
    mitigation: |
      - Integration with /skill-architect template validation
      - GN0 gate validates native output quality
      - format-renderer Layer 6 checks: would an agent find this actionable?
      - TC-003 explicitly tests slash command installation

  - id: "R4"
    risk: "format-renderer becomes bottleneck"
    probability: LOW
    impact: MEDIUM
    mitigation: |
      - Rendering is lightweight compared to transformation
      - Can render in parallel (one Task per export)
      - If still slow, move rendering logic into transformers in PRD-010

  - id: "R5"
    risk: "export-maestro becomes too complex with sub-routing"
    probability: MEDIUM
    impact: MEDIUM
    mitigation: |
      - Sub-routing logic contained in sub-routing-rules.yaml (external)
      - export-maestro just reads rules, doesn't embed them
      - Agent size increase ~400 lines (2364 -> ~2800) is reasonable
      - If complexity grows further, extract sub-router as separate agent

  - id: "R6"
    risk: ".claude/commands/ proliferation from auto-generated skills"
    probability: LOW
    impact: LOW
    mitigation: |
      - Skills install to .claude/commands/AURUM/skills/ (isolated namespace)
      - _README.md explains auto-generated nature
      - User controls which skills get generated
      - Lifecycle deprecation removes stale commands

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
  strategy: "Delete new files, revert additions to existing files"
  scope: "100% reversible - existing exports and agents preserved"

  steps:
    epic_1_rollback:
      - "Revert export-maestro.md to v3.4.0 version"
      - "rm 00-system/knowledge/packaging/sub-routing-rules.yaml"
      - "Revert artifact-to-export-mapping.yaml additions"
      - "Remove GS0 gate from gate-definitions"

    epic_2_rollback:
      - "rm 00-system/schemas/knowledge-lens.schema.yaml"
      - "rm -rf 33-lenses/"
      - "rm agents/lens-crafter.md"
      - "rm 00-system/contracts/contract-lens-crafter.md"
      - "rm .claude/commands/AURUM/tasks/create-lens.md"
      - "Revert packaging-rules.yaml LENS additions"

    epic_3_rollback:
      - "rm agents/format-renderer.md"
      - "rm 00-system/contracts/contract-format-renderer.md"
      - "rm 70-templates/tpl-pill-native.md"
      - "rm 70-templates/tpl-lens-native.md"
      - "rm 70-templates/tpl-skill-native.md"
      - "rm 70-templates/tpl-asteroid-native.md"
      - "rm -rf .claude/commands/AURUM/skills/"
      - "rm -rf 30-pills/_native/ 31-skills/_native/ 32-asteroids/_native/ 33-lenses/_native/"
      - "rm .claude/commands/AURUM/tasks/render-native.md"
      - "Remove GN0 gate and HO-tf-fr handoff"

    epic_4_rollback:
      - "Revert STATE.yaml additions"
      - "Revert CLAUDE.md additions"
      - "Revert agents/_index.md additions"
      - "Revert config.yaml additions"
      - "rm 00-system/knowledge/packaging/native-output-templates.yaml"

  preserved:
    - "All 185+ existing artifacts"
    - "Pipeline P0-P5 completely untouched"
    - "All 38 existing agents unchanged (export-maestro reverts)"
    - "Existing PILL/SKILL/ASTEROID exports still valid"
    - "GP0/GP1 gates unchanged"
```

---

## Deferred to PRD-010

| Component | Rationale for Deferral |
|-----------|----------------------|
| WIRE format + wire-weaver agent | CON-* only has 3 artifacts - insufficient volume |
| BLUEPRINT format + blueprint-architect | Requires design of agent/ANAT export strategy |
| CATALOG system + catalog-keeper | Discovery mechanism needs usage data first |
| INSTALL mechanism | Requires targets beyond .claude/commands/ |
| FEEDBACK loop | Needs operational data from native outputs first |
| STACK meta-format | Composition requires stable base formats |
| /export-catalog command (full) | Basic catalog in PRD-009, full in PRD-010 |
| /sub-route-status command (full) | Basic status in PRD-009, analytics in PRD-010 |
| context-matcher agent | Distribution matching deferred |
| distributor agent | External distribution deferred |

---

## Appendix: Task Checklist

```markdown
## EPIC-1: Sub-Routing Intelligence (P0)

### STORY-1.1: Sub-Routing Decision Engine
- [ ] TASK-1.1.1: Design sub-routing for INS-*
- [ ] TASK-1.1.2: Design sub-routing for PAT-*
- [ ] TASK-1.1.3: Design sub-routing for FWK-*
- [ ] TASK-1.1.4: Create sub-routing-rules.yaml

### STORY-1.2: Enhance export-maestro
- [ ] TASK-1.2.1: Add sub-routing logic to export-maestro
- [ ] TASK-1.2.2: Add GS0 gate
- [ ] TASK-1.2.3: Update artifact-to-export-mapping.yaml
- [ ] TASK-1.2.4: Validate enhanced export-maestro

>>> Checkpoint SC_SRT_001 <<<

## EPIC-2: LENS Format & Agent (P0)

### STORY-2.1: LENS Schema & Infrastructure
- [ ] TASK-2.1.1: Create knowledge-lens.schema.yaml
- [ ] TASK-2.1.2: Create 33-lenses/ directory
- [ ] TASK-2.1.3: Update packaging-rules.yaml with LENS

### STORY-2.2: lens-crafter Agent
- [ ] TASK-2.2.1: Design lens transformation logic
- [ ] TASK-2.2.2: Implement lens-crafter (500+ lines)
- [ ] TASK-2.2.3: Create contract-lens-crafter.md
- [ ] TASK-2.2.4: Validate against SC_AGT_001

### STORY-2.3: LENS Commands
- [ ] TASK-2.3.1: Create /create-lens command
- [ ] TASK-2.3.2: Update /package for LENS routing

>>> Checkpoint SC_LENS_001 <<<

## EPIC-3: Native Dual-Output Engine (P0)

### STORY-3.1: format-renderer Agent
- [ ] TASK-3.1.1: Design rendering logic
- [ ] TASK-3.1.2: Implement format-renderer (600+ lines)
- [ ] TASK-3.1.3: Create contract-format-renderer.md
- [ ] TASK-3.1.4: Validate against SC_AGT_001

### STORY-3.2: PILL Native Output
- [ ] TASK-3.2.1: Design PILL .md template
- [ ] TASK-3.2.2: Create tpl-pill-native.md

### STORY-3.3: LENS Native Output
- [ ] TASK-3.3.1: Design LENS .md template
- [ ] TASK-3.3.2: Create tpl-lens-native.md

### STORY-3.4: SKILL Native Output (Crown Jewel)
- [ ] TASK-3.4.1: Design SKILL -> .claude/commands/ transformation
- [ ] TASK-3.4.2: Create tpl-skill-native.md
- [ ] TASK-3.4.3: Integrate with /skill-architect
- [ ] TASK-3.4.4: Create .claude/commands/AURUM/skills/ directory

### STORY-3.5: ASTEROID Native Output
- [ ] TASK-3.5.1: Design ASTEROID .md template
- [ ] TASK-3.5.2: Create tpl-asteroid-native.md

### STORY-3.6: Dual-Output Pipeline Integration
- [ ] TASK-3.6.1: Add GN0 gate
- [ ] TASK-3.6.2: Add HO-tf-fr handoff
- [ ] TASK-3.6.3: Update export-maestro orchestration
- [ ] TASK-3.6.4: Create /render-native command

>>> Checkpoint SC_NAT_001 <<<

## EPIC-4: Integration & Documentation (P1)

### STORY-4.1: Documentation Updates
- [ ] TASK-4.1.1: Update STATE.yaml
- [ ] TASK-4.1.2: Update CLAUDE.md
- [ ] TASK-4.1.3: Update agents/_index.md
- [ ] TASK-4.1.4: Update config.yaml

### STORY-4.2: Knowledge File Updates
- [ ] TASK-4.2.1: Update artifact-to-export-mapping.yaml
- [ ] TASK-4.2.2: Update packaging-rules.yaml
- [ ] TASK-4.2.3: Create native-output-templates.yaml

>>> Checkpoint SC_DOC_001 <<<

## EPIC-5: Testing & Validation (P1)

### STORY-5.1: Format Tests
- [ ] TASK-5.1.1: TC-001 - LENS creation
- [ ] TASK-5.1.2: TC-002 - Sub-routing accuracy
- [ ] TASK-5.1.3: TC-003 - Native SKILL as slash command
- [ ] TASK-5.1.4: TC-004 - Batch with sub-routing + dual output

### STORY-5.2: Regression & Validation
- [ ] TASK-5.2.1: TC-005 - /refine no regression
- [ ] TASK-5.2.2: TC-006 - Existing exports still valid
- [ ] TASK-5.2.3: Run *validate-squad gamma
- [ ] TASK-5.2.4: Generate before/after metrics report
- [ ] TASK-5.2.5: Update PRD-009 status to COMPLETE

>>> Checkpoint SC_VAL_009 <<<
```

---

## Summary

```yaml
prd_009:
  title: "AURUM Native Intelligence Distribution Engine"
  version: "1.0"
  type: "SYSTEM EVOLUTION"

  scope:
    in: "Sub-routing + LENS format + Dual native output + Installable skills"
    out: "WIRE, BLUEPRINT, CATALOG, INSTALL, FEEDBACK - deferred to PRD-010"

  epics: 5
  stories: 17
  tasks: 49

  new_components:
    agents: 2  # lens-crafter (TRANSFORMER), format-renderer (EXECUTOR)
    modified_agents: 1  # export-maestro (enhanced with sub-routing + dual output)
    contracts: 2  # lens-crafter, format-renderer
    handoffs: 1  # HO-tf-fr
    gates: 2  # GS0 (sub-routing), GN0 (native validation)
    commands: 4  # /create-lens, /render-native, + 2 updates
    schemas: 1  # knowledge-lens
    knowledge_files: 2  # sub-routing-rules, native-output-templates
    rendering_templates: 4  # tpl-{pill,lens,skill,asteroid}-native.md
    directories: 2  # 33-lenses/, .claude/commands/AURUM/skills/

  target_version: "3.5.0"
  implementation: "95% ADDITIVE (export-maestro enhanced, not replaced)"
  rollback: "100% REVERSIBLE"

  analysis_sources:
    - "System-Reflector meta-cognitive analysis (5 blind spots)"
    - "Barbara Minto MECE diagnostic (3 overlaps, 5 gaps, 6-format taxonomy)"
    - "User vision session (dual system, native outputs, installable drivers)"

  crown_jewel: |
    SKILL exports become REAL .claude/commands/ slash commands.
    Knowledge extracted by AURUM -> refined -> packaged -> INSTALLED as executable capability.
    This transforms AURUM from a knowledge vault into a cognitive driver factory.
```

---

*PRD-009: Native Intelligence Distribution Engine*
*Status: PROPOSED | Priority: HIGH | Type: SYSTEM EVOLUTION*
*5 Epics | 17 Stories | 49 Tasks*
*Sources: System-Reflector + Barbara Minto + User Vision*
*"Refine. Package. Render. INSTALL. Knowledge becomes capability."*
