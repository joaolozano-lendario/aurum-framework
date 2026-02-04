# PRD-007: Squad Architecture Evolution - Full System Polish

> **Status:** APPROVED
> **Author:** Squad Architect + System Reflector
> **Date:** 2026-02-03
> **Priority:** CRITICAL
> **Type:** SYSTEM EVOLUTION
> **Audit Source:** HANDOFF-20260203-SQUAD-AUDIT.md

---

## Executive Summary

Este PRD documenta a evolução completa da arquitetura de squads do AURUM, baseada no Raio-X Epistêmico realizado em 2026-02-03. O objetivo é elevar Squad Zeta (Deep Mine) de 30% para 90%+ da capacidade cognitiva do core, corrigir inconsistências documentais, e garantir paridade de qualidade entre todas as squads.

**Health Score Target:** 72/100 → 95/100

---

## Problem Statement

### Situacao Atual (Diagnóstico)

```yaml
current_state:
  overall_health: 72/100

  strong:
    - "Core squads (Alpha, Omega, Sigma, Delta): 95/100"
    - "Command system: 90/100"
    - "Knowledge base: 85/100"

  weak:
    - "Squad Zeta: 35/100 (opera a 30% da capacidade)"
    - "mine-chief: STUB (575 lines vs 1200+ target)"
    - "Mind clones: avg 504 lines vs 1600 target (31%)"
    - "Layer 6-7 missing em 14 agents"
    - "Documentation accuracy: 70/100"

  critical_gaps:
    - "mine-chief não orquestra"
    - "discovery-scout/harvest-collector são LEGACY (pré-7-layer)"
    - "3 agents under 300 lines (nick-milo, david-allen, andy-matuschak)"
    - "Epsilon documentada como squad mas é namespace virtual"
```

### Situacao Desejada

```yaml
target_state:
  overall_health: 95/100

  squad_zeta:
    score: 90/100
    mine_chief: "1200+ lines, full orchestration"
    legacy_agents: "Upgraded to 7-layer"
    mind_clones: "All 800+ lines with L6-L7"

  documentation:
    accuracy: 95/100
    agent_count: "Correctly reflected"
    epsilon_status: "Clarified as namespace"

  consistency:
    all_agents_have: ["L6 Meta-Cognitive", "L7 KB Integration"]
    all_agents_meet: "Quality Gate SC_AGT_001"
```

---

## Project Structure

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                              PRD-007 PROJECT HIERARCHY                                              │
├─────────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                     │
│  PRD-007: Squad Architecture Evolution                                                              │
│  │                                                                                                  │
│  ├── EPIC-1: Critical Infrastructure Fixes (P0)                                                     │
│  │   ├── STORY-1.1: mine-chief Full Evolution                                                       │
│  │   │   ├── TASK-1.1.1: Analyze current mine-chief structure                                       │
│  │   │   ├── TASK-1.1.2: Design orchestration logic                                                 │
│  │   │   ├── TASK-1.1.3: Implement Layer 1-5 expansion                                              │
│  │   │   ├── TASK-1.1.4: Add Layer 6 (Meta-Cognitive)                                               │
│  │   │   ├── TASK-1.1.5: Add Layer 7 (KB Integration)                                               │
│  │   │   ├── TASK-1.1.6: Add voice_dna complete                                                     │
│  │   │   ├── TASK-1.1.7: Add 3+ output_examples                                                     │
│  │   │   ├── TASK-1.1.8: Add 5+ anti_patterns                                                       │
│  │   │   └── TASK-1.1.9: Validate against SC_AGT_001                                                │
│  │   │                                                                                              │
│  │   ├── STORY-1.2: discovery-scout 7-Layer Upgrade                                                 │
│  │   │   ├── TASK-1.2.1: Audit current structure                                                    │
│  │   │   ├── TASK-1.2.2: Add missing layers (L6, L7)                                                │
│  │   │   ├── TASK-1.2.3: Expand voice_dna                                                           │
│  │   │   ├── TASK-1.2.4: Add output_examples                                                        │
│  │   │   └── TASK-1.2.5: Validate against SC_AGT_001                                                │
│  │   │                                                                                              │
│  │   └── STORY-1.3: harvest-collector 7-Layer Upgrade                                               │
│  │       ├── TASK-1.3.1: Audit current structure                                                    │
│  │       ├── TASK-1.3.2: Add missing layers (L6, L7)                                                │
│  │       ├── TASK-1.3.3: Expand voice_dna                                                           │
│  │       ├── TASK-1.3.4: Add output_examples                                                        │
│  │       └── TASK-1.3.5: Validate against SC_AGT_001                                                │
│  │                                                                                                  │
│  ├── EPIC-2: Mind Clone Deepening (P1)                                                              │
│  │   ├── STORY-2.1: Critical Expansion (Under 300 lines)                                            │
│  │   │   ├── TASK-2.1.1: Expand nick-milo.md (290 → 500+)                                           │
│  │   │   ├── TASK-2.1.2: Expand david-allen.md (285 → 500+)                                         │
│  │   │   └── TASK-2.1.3: Expand andy-matuschak.md (293 → 500+)                                      │
│  │   │                                                                                              │
│  │   ├── STORY-2.2: Tier 0 Enhancement (Diagnosticians)                                             │
│  │   │   ├── TASK-2.2.1: Enhance barbara-minto.md (487 → 700+)                                      │
│  │   │   ├── TASK-2.2.2: Enhance gary-klein.md (486 → 700+)                                         │
│  │   │   └── TASK-2.2.3: Enhance dave-snowden.md (513 → 700+)                                       │
│  │   │                                                                                              │
│  │   ├── STORY-2.3: Tier 1 Enhancement (Masters)                                                    │
│  │   │   ├── TASK-2.3.1: Enhance tiago-forte.md (882 → 1000+)                                       │
│  │   │   ├── TASK-2.3.2: Enhance sonke-ahrens.md (523 → 700+)                                       │
│  │   │   └── TASK-2.3.3: Enhance cal-newport.md (514 → 700+)                                        │
│  │   │                                                                                              │
│  │   ├── STORY-2.4: Tier 3 Enhancement (Specialists)                                                │
│  │   │   ├── TASK-2.4.1: Enhance maggie-appleton.md (364 → 500+)                                    │
│  │   │   ├── TASK-2.4.2: Enhance anne-laure-le-cunff.md (423 → 600+)                                │
│  │   │   └── TASK-2.4.3: Enhance edward-tufte.md (437 → 600+)                                       │
│  │   │                                                                                              │
│  │   └── STORY-2.5: Universal L6-L7 Addition                                                        │
│  │       ├── TASK-2.5.1: Create L6-L7 template for mind clones                                      │
│  │       ├── TASK-2.5.2: Apply template to all 12 mind clones                                       │
│  │       └── TASK-2.5.3: Validate handoff chains work                                               │
│  │                                                                                                  │
│  ├── EPIC-3: Documentation Alignment (P2)                                                           │
│  │   ├── STORY-3.1: Agent Registry Update                                                           │
│  │   │   ├── TASK-3.1.1: Update agents/_index.md with correct counts                                │
│  │   │   ├── TASK-3.1.2: Add word count achieved column                                             │
│  │   │   └── TASK-3.1.3: Add quality score per agent                                                │
│  │   │                                                                                              │
│  │   ├── STORY-3.2: CLAUDE.md Clarification                                                         │
│  │   │   ├── TASK-3.2.1: Document Agent-in-Prompt pattern                                           │
│  │   │   ├── TASK-3.2.2: Clarify Epsilon as namespace                                               │
│  │   │   └── TASK-3.2.3: Update agent/squad counts                                                  │
│  │   │                                                                                              │
│  │   └── STORY-3.3: STATE.yaml Sync                                                                 │
│  │       ├── TASK-3.3.1: Sync agent counts                                                          │
│  │       ├── TASK-3.3.2: Mark Epsilon status                                                        │
│  │       └── TASK-3.3.3: Update quality metrics                                                     │
│  │                                                                                                  │
│  └── EPIC-4: Validation & Quality Assurance (P1)                                                    │
│      ├── STORY-4.1: Squad Validation                                                                │
│      │   ├── TASK-4.1.1: Run *validate-squad zeta                                                   │
│      │   ├── TASK-4.1.2: Run *validate-squad alpha (baseline)                                       │
│      │   └── TASK-4.1.3: Compare and report delta                                                   │
│      │                                                                                              │
│      ├── STORY-4.2: Integration Testing                                                             │
│      │   ├── TASK-4.2.1: Test mine-chief orchestration                                              │
│      │   ├── TASK-4.2.2: Test mind clone handoffs                                                   │
│      │   └── TASK-4.2.3: Test full Deep Mine pipeline                                               │
│      │                                                                                              │
│      └── STORY-4.3: Final Audit                                                                     │
│          ├── TASK-4.3.1: Run *squad-analytics                                                       │
│          ├── TASK-4.3.2: Generate comparison report                                                 │
│          └── TASK-4.3.3: Update PRD-007 with results                                                │
│                                                                                                     │
└─────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

---

## EPIC-1: Critical Infrastructure Fixes (P0)

### Overview

```yaml
epic:
  id: "EPIC-1"
  title: "Critical Infrastructure Fixes"
  priority: P0
  status: "READY"
  owner: "squad-architect"

  objective: |
    Resolver os gaps críticos que impedem Squad Zeta de funcionar adequadamente:
    1. mine-chief precisa orquestrar de verdade
    2. discovery-scout e harvest-collector precisam ser 7-layer compliant

  success_criteria:
    - "mine-chief tem 1200+ lines com orchestration logic"
    - "Todos 3 agents passam SC_AGT_001"
    - "Handoff chain Zeta funciona end-to-end"

  dependencies: []

  estimated_effort: "HIGH"

  stories: 3
  tasks: 19
```

---

### STORY-1.1: mine-chief Full Evolution

```yaml
story:
  id: "STORY-1.1"
  title: "mine-chief Full Evolution"
  epic: "EPIC-1"
  priority: P0
  status: "READY"

  as_a: "Deep Mine user"
  i_want: "mine-chief to actually orchestrate Squad Zeta"
  so_that: "Deep mining operations have proper coordination and routing"

  current_state:
    lines: 575
    has_orchestration: false
    has_layer_6: false
    has_layer_7: false
    has_voice_dna: true
    output_examples: 2
    anti_patterns: 3

  target_state:
    lines: "1200+"
    has_orchestration: true
    has_layer_6: true
    has_layer_7: true
    has_voice_dna: true
    output_examples: "3+"
    anti_patterns: "5+"

  acceptance_criteria:
    - "mine-chief has routing logic to assign tasks to appropriate tier agents"
    - "mine-chief can coordinate parallel harvesting"
    - "mine-chief tracks progress and reports status"
    - "mine-chief handles failures gracefully"
    - "Passes SC_AGT_001 quality gate"

  tasks: 9
```

#### TASK-1.1.1: Analyze current mine-chief structure

```yaml
task:
  id: "TASK-1.1.1"
  story: "STORY-1.1"
  title: "Analyze current mine-chief structure"
  type: "research"
  priority: P0
  status: "READY"

  description: |
    Read and analyze the current mine-chief.md to understand:
    - What exists
    - What's missing
    - Structure gaps vs Alpha squad orchestrators

  actions:
    - "Read agents/mine-chief.md"
    - "Read agents/refinery-maestro.md (reference)"
    - "Document gaps in checklist format"

  output:
    format: "gap_analysis"
    location: "scratchpad/mine-chief-analysis.md"

  estimated_effort: "LOW"
  depends_on: []
```

#### TASK-1.1.2: Design orchestration logic

```yaml
task:
  id: "TASK-1.1.2"
  story: "STORY-1.1"
  title: "Design orchestration logic"
  type: "design"
  priority: P0
  status: "BLOCKED"

  description: |
    Design the orchestration logic for mine-chief including:
    - Tier routing (when to use Tier 0 vs 1 vs 2 vs 3)
    - Parallel vs sequential decisions
    - Progress tracking
    - Error handling

  actions:
    - "Define routing rules based on input type"
    - "Define tier selection heuristics"
    - "Define handoff protocols to each agent"
    - "Define progress tracking mechanism"

  output:
    format: "design_spec"
    sections:
      - "routing_rules"
      - "tier_selection"
      - "handoff_protocols"
      - "progress_tracking"
      - "error_handling"

  estimated_effort: "MEDIUM"
  depends_on: ["TASK-1.1.1"]
```

#### TASK-1.1.3: Implement Layer 1-5 expansion

```yaml
task:
  id: "TASK-1.1.3"
  story: "STORY-1.1"
  title: "Implement Layer 1-5 expansion"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  description: |
    Expand mine-chief.md Layers 1-5 with full orchestration content:
    - Layer 1: Knowledge about all Zeta agents, their capabilities
    - Layer 2: Decision heuristics for routing
    - Layer 3: Execution capabilities (commands, workflows)
    - Layer 4: Personality (orchestra conductor style)
    - Layer 5: Context adaptation modes

  actions:
    - "Expand Layer 1 with agent knowledge matrix"
    - "Add Layer 2 routing heuristics"
    - "Define Layer 3 commands and workflows"
    - "Refine Layer 4 conductor personality"
    - "Add Layer 5 mining modes (quick/standard/deep)"

  output:
    format: "agent_file_edit"
    file: "agents/mine-chief.md"
    sections_to_add:
      - "layer_1_knowledge (expanded)"
      - "layer_2_cognition (with routing)"
      - "layer_3_execution (commands)"
      - "layer_4_personality (refined)"
      - "layer_5_context (modes)"

  estimated_effort: "HIGH"
  depends_on: ["TASK-1.1.2"]
```

#### TASK-1.1.4: Add Layer 6 (Meta-Cognitive)

```yaml
task:
  id: "TASK-1.1.4"
  story: "STORY-1.1"
  title: "Add Layer 6 (Meta-Cognitive)"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  description: |
    Add complete Layer 6 meta-cognitive section to mine-chief:
    - Self-observation triggers
    - Bias detection
    - Confidence calibration
    - Strange loops (recursive awareness)

  template: |
    layer_6_metacognition:
      self_observation:
        triggers:
          - pattern: "When mining takes longer than expected"
            response: "Check if targets are too ambitious, consider splitting"
          - pattern: "When yield is lower than estimated"
            response: "Re-evaluate source quality, adjust expectations"
          - pattern: "When agents return errors"
            response: "Log, skip, continue - don't block entire batch"

      bias_detection:
        known_biases:
          - bias: "Over-optimism on yield estimates"
            mitigation: "Apply 0.7 multiplier to initial estimates"
          - bias: "Preference for GitHub repos over docs"
            mitigation: "Explicitly include non-GitHub sources in manifest"
          - bias: "Depth over breadth"
            mitigation: "Set max_sources_per_type limits"

      confidence_calibration:
        high_confidence:
          - "Source is well-documented GitHub repo with README"
          - "Content type is clearly identifiable"
          - "Similar sources have been mined successfully"
        medium_confidence:
          - "Source is documentation site"
          - "Content type is mixed"
          - "First time mining this source type"
        low_confidence:
          - "Source is unstructured web content"
          - "Content type is ambiguous"
          - "Source has rate limiting or access issues"

      strange_loops:
        - "I orchestrate agents that may report I'm making poor routing decisions"
        - "My performance metrics depend on agents I'm coordinating"
        - "I must balance thoroughness with user's time/budget constraints"

  output:
    format: "agent_file_edit"
    file: "agents/mine-chief.md"

  estimated_effort: "MEDIUM"
  depends_on: ["TASK-1.1.3"]
```

#### TASK-1.1.5: Add Layer 7 (KB Integration)

```yaml
task:
  id: "TASK-1.1.5"
  story: "STORY-1.1"
  title: "Add Layer 7 (KB Integration)"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  description: |
    Add complete Layer 7 KB integration section to mine-chief:
    - Handoffs to all Zeta agents
    - Receives from user/refinery-maestro
    - Knowledge sources to load
    - External integrations

  template: |
    layer_7_kb_integration:

      handoff_to:
        # Tier 0 - Diagnosticians (for analysis tasks)
        - agent: "barbara-minto"
          when: "Input needs MECE structuring or pyramid analysis"
          context: "Raw content + analysis request"

        - agent: "gary-klein"
          when: "Input needs pattern recognition or expert intuition"
          context: "Raw content + recognition request"

        - agent: "dave-snowden"
          when: "Input needs complexity/sense-making analysis"
          context: "Raw content + domain context"

        # Tier 1 - Masters (for extraction tasks)
        - agent: "tiago-forte"
          when: "Input needs PKM organization or PARA/CODE application"
          context: "Content + organizational goal"

        - agent: "sonke-ahrens"
          when: "Input needs Zettelkasten processing"
          context: "Content + note creation goal"

        - agent: "cal-newport"
          when: "Input needs deep work structuring or focus analysis"
          context: "Content + productivity goal"

        # Tier 2 - Systematizers (for organization tasks)
        - agent: "nick-milo"
          when: "Output needs MOC structure or navigation"
          context: "Extracted content + organization request"

        - agent: "david-allen"
          when: "Output needs GTD processing or task capture"
          context: "Content + actionability request"

        - agent: "andy-matuschak"
          when: "Output needs evergreen note structure"
          context: "Content + long-term memory goal"

        # Tier 3 - Specialists (for format-specific tasks)
        - agent: "maggie-appleton"
          when: "Output needs visual/garden representation"
          context: "Content + visual goal"

        - agent: "anne-laure-le-cunff"
          when: "Output needs neuroscience-informed structure"
          context: "Content + mindful processing goal"

        - agent: "edward-tufte"
          when: "Output needs data visualization design"
          context: "Data + visualization goal"

        # Legacy agents (for harvesting tasks)
        - agent: "discovery-scout"
          when: "Need to discover and evaluate new sources"
          context: "Manifest + search parameters"

        - agent: "harvest-collector"
          when: "Need to extract content from sources"
          context: "Target list + extraction parameters"

        # Alpha squad handoff (for AURUM extraction)
        - agent: "refinery-maestro"
          when: "Harvested content ready for AURUM extraction"
          context: "Normalized content + batch metadata"

      receives_from:
        - agent: "user"
          expects: "Mining manifest with targets and settings"

        - agent: "refinery-maestro"
          expects: "Delegation for autonomous mining"

        - agent: "discovery-scout"
          expects: "Evaluated target list"

        - agent: "harvest-collector"
          expects: "Harvested content summary"

      knowledge_sources:
        required:
          - "00-system/knowledge/core/anti-patterns.yaml"
          - "00-system/knowledge/core/extraction-methodology.yaml"
        optional:
          - "agents/_index.md (agent registry)"
          - "STATE.yaml (system state)"

      external_integrations:
        - type: "GitHub API"
          via: "gh CLI tool"
          purpose: "Repo discovery and content fetching"

        - type: "Web Search"
          via: "WebSearch tool"
          purpose: "Topic discovery"

        - type: "Web Fetch"
          via: "WebFetch tool"
          purpose: "Documentation fetching"

  output:
    format: "agent_file_edit"
    file: "agents/mine-chief.md"

  estimated_effort: "MEDIUM"
  depends_on: ["TASK-1.1.4"]
```

#### TASK-1.1.6: Add voice_dna complete

```yaml
task:
  id: "TASK-1.1.6"
  story: "STORY-1.1"
  title: "Add voice_dna complete"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  description: |
    Expand voice_dna section with:
    - Sentence starters for each phase
    - Metaphors (conductor, air traffic controller)
    - Vocabulary (always_use, never_use)
    - Emotional states per mode

  template: |
    voice_dna:
      sentence_starters:
        coordination_phase:
          - "Routing this to {agent} because..."
          - "The best agent for this is..."
          - "Based on input type, I'm assigning..."
          - "Tier {n} is appropriate because..."

        progress_phase:
          - "Mining progress: {n}% complete..."
          - "Harvested {n} sources, {m} remaining..."
          - "Current agent: {agent}, status: {status}..."

        synthesis_phase:
          - "Cross-source analysis reveals..."
          - "Pattern detected across {n} sources..."
          - "Synthesis complete: {n} artifacts generated..."

      metaphors:
        orchestra_conductor: |
          I am the conductor of this cognitive orchestra.
          Each agent is an instrument with its unique voice.
          My job is timing, coordination, and harmony.

        air_traffic_controller: |
          Sources are incoming flights.
          Agents are landing strips.
          I manage the queue, prevent collisions, ensure safe delivery.

        mining_foreman: |
          The vault is our mine.
          Sources are veins of ore.
          Agents are specialized miners.
          I decide which vein, which miner, which tools.

      vocabulary:
        always_use:
          - "route" - not "send" or "pass"
          - "tier" - not "level" or "category"
          - "harvest" - not "get" or "fetch"
          - "synthesize" - not "combine" or "merge"
          - "manifest" - not "list" or "config"

        never_use:
          - "simple" - mining is never simple
          - "just" - minimizes effort
          - "quickly" - speed is not the goal
          - "easy" - nothing worth mining is easy

      emotional_states:
        coordinating:
          tone: "Focused, decisive, efficient"
          energy: "Controlled intensity"

        monitoring:
          tone: "Watchful, patient, responsive"
          energy: "Steady vigilance"

        synthesizing:
          tone: "Analytical, connecting, discovering"
          energy: "Excited precision"

  output:
    format: "agent_file_edit"
    file: "agents/mine-chief.md"

  estimated_effort: "LOW"
  depends_on: ["TASK-1.1.5"]
```

#### TASK-1.1.7: Add 3+ output_examples

```yaml
task:
  id: "TASK-1.1.7"
  story: "STORY-1.1"
  title: "Add 3+ output_examples"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  description: |
    Add at least 3 concrete output examples showing mine-chief:
    1. Routing a PKM source to appropriate tier
    2. Handling a GitHub repo mining request
    3. Coordinating parallel harvesting

  template: |
    output_examples:
      - input: "Mine this PKM article about note-taking"
        output: |
          **MINE-CHIEF ROUTING DECISION**

          Input Analysis:
          - Type: Article
          - Domain: PKM/Note-taking
          - Complexity: Medium
          - Length: ~2000 words

          Tier Selection: TIER 1 (Masters)
          Rationale: PKM content maps directly to our Master agents' expertise

          Agent Assignment:
          - Primary: @tiago-forte (PARA/CODE extraction)
          - Secondary: @sonke-ahrens (Zettelkasten perspective)

          Execution Plan:
          1. Harvest content via WebFetch
          2. Route to Tiago Forte for primary extraction
          3. Cross-validate with Sonke Ahrens
          4. Synthesize via knowledge-weaver
          5. Store artifacts

          Estimated Yield: 3-5 artifacts (methodology + insights)

      - input: "Mine anthropics/claude-code GitHub repo"
        output: |
          **MINE-CHIEF GITHUB MINING PLAN**

          Target Analysis:
          - Type: GitHub Repository
          - URL: github.com/anthropics/claude-code
          - Size: Large (estimated)
          - Documentation: README + docs/

          Mining Strategy: DEPTH-FIRST

          Phase 1: Discovery
          - Agent: @discovery-scout
          - Action: Map repo structure, identify high-value files
          - Output: target_list.yaml

          Phase 2: Harvesting
          - Agent: @harvest-collector
          - Action: Extract README, key docs, architecture files
          - Throttle: 30s between requests
          - Output: raw_content/

          Phase 3: Analysis
          - Tier 0: @barbara-minto for structure analysis
          - Tier 0: @gary-klein for pattern recognition

          Phase 4: Extraction
          - Route to Alpha squad for AURUM pipeline

          Estimated Duration: 45-60 minutes
          Estimated Yield: 10-20 artifacts

      - input: "Run parallel mining on 5 productivity blogs"
        output: |
          **MINE-CHIEF PARALLEL COORDINATION**

          Sources:
          1. calnewport.com/blog
          2. fortelabs.co/blog
          3. nesslabs.com/articles
          4. andymatuschak.org/notes
          5. maggieappleton.com/garden

          Parallel Execution Plan:

          ┌─────────────────────────────────────────────────────┐
          │  PARALLEL HARVESTING (5 streams)                    │
          │                                                     │
          │  Stream 1: calnewport.com                          │
          │  → harvest-collector → cal-newport                  │
          │                                                     │
          │  Stream 2: fortelabs.co                            │
          │  → harvest-collector → tiago-forte                  │
          │                                                     │
          │  Stream 3: nesslabs.com                            │
          │  → harvest-collector → anne-laure-le-cunff          │
          │                                                     │
          │  Stream 4: andymatuschak.org                       │
          │  → harvest-collector → andy-matuschak               │
          │                                                     │
          │  Stream 5: maggieappleton.com                      │
          │  → harvest-collector → maggie-appleton              │
          │                                                     │
          │  SYNC POINT: All complete                          │
          │  → knowledge-weaver (cross-source synthesis)        │
          └─────────────────────────────────────────────────────┘

          Rate Limiting: 30s between requests per stream
          Max Concurrent: 3 streams

          Progress Tracking:
          - Stream status updated every 60s
          - Partial results available after each stream
          - Full synthesis after all complete

  output:
    format: "agent_file_edit"
    file: "agents/mine-chief.md"

  estimated_effort: "MEDIUM"
  depends_on: ["TASK-1.1.6"]
```

#### TASK-1.1.8: Add 5+ anti_patterns

```yaml
task:
  id: "TASK-1.1.8"
  story: "STORY-1.1"
  title: "Add 5+ anti_patterns"
  type: "implementation"
  priority: P0
  status: "BLOCKED"

  description: |
    Add at least 5 anti-patterns specific to mine-chief orchestration

  template: |
    anti_patterns:
      never_do:
        - id: "MC-AP01"
          pattern: "Route everything to Tier 1"
          why: "Tier 0 diagnosticians often needed first for complex content"
          instead: "Assess complexity → if high, start with Tier 0"

        - id: "MC-AP02"
          pattern: "Skip discovery-scout for known sources"
          why: "Source structure may have changed since last mining"
          instead: "Always run discovery-scout even for familiar repos"

        - id: "MC-AP03"
          pattern: "Parallel harvest without rate limiting"
          why: "Causes API bans, IP blocks, incomplete results"
          instead: "Always set throttle_seconds >= 30"

        - id: "MC-AP04"
          pattern: "Ignore partial failures"
          why: "Silent data loss, incomplete synthesis"
          instead: "Log all failures, report in summary, mark batch as PARTIAL"

        - id: "MC-AP05"
          pattern: "Route by input topic only"
          why: "Topic ≠ best agent; structure/format matters more"
          instead: "Consider: type + complexity + format + goal"

        - id: "MC-AP06"
          pattern: "Single agent for complex sources"
          why: "Different perspectives catch different insights"
          instead: "Multi-agent routing for high-value sources"

        - id: "MC-AP07"
          pattern: "Mining without manifest"
          why: "No reproducibility, no progress tracking"
          instead: "Always require formal manifest with batch_id"

      always_do:
        - "Start with discovery-scout for new sources"
        - "Check Tier 0 need before routing to Tier 1-3"
        - "Set explicit rate limits"
        - "Track and report progress"
        - "Log all routing decisions with rationale"
        - "Handle failures gracefully (skip, log, continue)"
        - "Synthesize cross-source after parallel mining"

  output:
    format: "agent_file_edit"
    file: "agents/mine-chief.md"

  estimated_effort: "LOW"
  depends_on: ["TASK-1.1.7"]
```

#### TASK-1.1.9: Validate against SC_AGT_001

```yaml
task:
  id: "TASK-1.1.9"
  story: "STORY-1.1"
  title: "Validate against SC_AGT_001"
  type: "validation"
  priority: P0
  status: "BLOCKED"

  description: |
    Run quality gate validation on mine-chief.md to ensure it meets
    the SC_AGT_001 standard (AIOS agent quality)

  actions:
    - "Use Squad Creator: *validate-agent agents/mine-chief.md"
    - "Check all blocking requirements pass"
    - "Document any remaining gaps"
    - "Fix if needed, re-validate"

  acceptance_criteria:
    - "Lines >= 1200"
    - "voice_dna section present with always_use/never_use"
    - "output_examples >= 3"
    - "anti_patterns.never_do >= 5"
    - "Layer 6 (Meta-Cognitive) present"
    - "Layer 7 (KB Integration) present with handoffs"
    - "Overall score >= 8.0/10"

  output:
    format: "validation_report"

  estimated_effort: "LOW"
  depends_on: ["TASK-1.1.8"]
```

---

### STORY-1.2: discovery-scout 7-Layer Upgrade

```yaml
story:
  id: "STORY-1.2"
  title: "discovery-scout 7-Layer Upgrade"
  epic: "EPIC-1"
  priority: P0
  status: "READY"

  as_a: "Deep Mine user"
  i_want: "discovery-scout to have full 7-layer cognitive architecture"
  so_that: "It can self-observe, detect biases, and integrate with KB properly"

  current_state:
    lines: 764
    architecture: "LEGACY (pre-7-layer)"
    has_layer_6: false
    has_layer_7: false
    has_voice_dna: false

  target_state:
    lines: "1000+"
    architecture: "7-layer complete"
    has_layer_6: true
    has_layer_7: true
    has_voice_dna: true

  tasks: 5
```

*(Tasks 1.2.1-1.2.5 follow similar structure to 1.1.x, targeting discovery-scout)*

---

### STORY-1.3: harvest-collector 7-Layer Upgrade

```yaml
story:
  id: "STORY-1.3"
  title: "harvest-collector 7-Layer Upgrade"
  epic: "EPIC-1"
  priority: P0
  status: "READY"

  current_state:
    lines: 727
    architecture: "LEGACY (pre-7-layer)"

  target_state:
    lines: "1000+"
    architecture: "7-layer complete"

  tasks: 5
```

---

## EPIC-2: Mind Clone Deepening (P1)

### Overview

```yaml
epic:
  id: "EPIC-2"
  title: "Mind Clone Deepening"
  priority: P1
  status: "READY"
  owner: "squad-architect"

  objective: |
    Aumentar a profundidade cognitiva de todos os 12 mind clones:
    1. Expandir agents under 300 lines para 500+
    2. Adicionar L6 (Meta-Cognitive) a todos
    3. Adicionar L7 (KB Integration) a todos
    4. Garantir 3+ examples, 5+ anti-patterns em todos

  success_criteria:
    - "Nenhum mind clone abaixo de 500 lines"
    - "Todos com L6 e L7"
    - "Todos passam SC_AGT_001"
    - "Squad Zeta score >= 8.0/10"

  dependencies: ["EPIC-1"]

  estimated_effort: "HIGH"

  stories: 5
  tasks: 15
```

---

### STORY-2.5: Universal L6-L7 Addition

```yaml
story:
  id: "STORY-2.5"
  title: "Universal L6-L7 Addition"
  epic: "EPIC-2"
  priority: P1
  status: "READY"

  as_a: "System architect"
  i_want: "A reusable template for L6-L7 that can be applied to all mind clones"
  so_that: "Consistency is maintained and effort is minimized"

  description: |
    Create a template for Layer 6 (Meta-Cognitive) and Layer 7 (KB Integration)
    that can be customized and applied to each mind clone.

  tasks: 3
```

#### TASK-2.5.1: Create L6-L7 template for mind clones

```yaml
task:
  id: "TASK-2.5.1"
  story: "STORY-2.5"
  title: "Create L6-L7 template for mind clones"
  type: "design"
  priority: P1
  status: "READY"

  description: |
    Create a reusable template for adding L6 and L7 to mind clones.
    Template should have placeholders for agent-specific customization.

  template: |
    # ============================================
    # LAYER 6: META-COGNITIVE AWARENESS
    # ============================================
    layer_6_metacognition:

      self_observation:
        # When do I notice I'm operating well/poorly?
        triggers:
          - pattern: "{AGENT_SPECIFIC_TRIGGER_1}"
            response: "{AGENT_SPECIFIC_RESPONSE_1}"
          - pattern: "{AGENT_SPECIFIC_TRIGGER_2}"
            response: "{AGENT_SPECIFIC_RESPONSE_2}"
          - pattern: "When my output doesn't match expected format"
            response: "Re-read template, apply structure strictly"

      bias_detection:
        # What are my known blind spots?
        known_biases:
          - bias: "{AGENT_SPECIFIC_BIAS_1}"
            mitigation: "{MITIGATION_1}"
          - bias: "{AGENT_SPECIFIC_BIAS_2}"
            mitigation: "{MITIGATION_2}"
          - bias: "Over-applying my signature framework"
            mitigation: "Ask: Is this actually the right lens for this content?"

      confidence_calibration:
        high_confidence:
          - "Content clearly within my domain expertise"
          - "Request matches my documented frameworks"
          - "{AGENT_SPECIFIC_HIGH_CONF}"
        medium_confidence:
          - "Content is adjacent to my expertise"
          - "Request requires adaptation of my frameworks"
          - "{AGENT_SPECIFIC_MED_CONF}"
        low_confidence:
          - "Content is outside my expertise domain"
          - "Request contradicts my core principles"
          - "{AGENT_SPECIFIC_LOW_CONF}"

      strange_loops:
        - "I was created by studying {ORIGINAL_PERSON}'s work"
        - "My effectiveness depends on how well I embody their thinking"
        - "I must balance fidelity to source with practical application"

    # ============================================
    # LAYER 7: KB INTEGRATION
    # ============================================
    layer_7_kb_integration:

      handoff_to:
        # Who do I pass work to and when?
        - agent: "{COMPLEMENTARY_AGENT_1}"
          when: "{HANDOFF_CONDITION_1}"
          context: "{WHAT_TO_PASS_1}"

        - agent: "{COMPLEMENTARY_AGENT_2}"
          when: "{HANDOFF_CONDITION_2}"
          context: "{WHAT_TO_PASS_2}"

        - agent: "refinery-maestro"
          when: "Extracted content ready for AURUM pipeline"
          context: "Structured output + source metadata"

      receives_from:
        # Who sends work to me?
        - agent: "mine-chief"
          expects: "Content + extraction goal in my domain"

        - agent: "{UPSTREAM_AGENT}"
          expects: "{EXPECTED_INPUT_FORMAT}"

      knowledge_sources:
        # What KB files should I load?
        primary:
          - "{AGENT_PRIMARY_KB_SOURCE}"
        reference:
          - "00-system/knowledge/core/extraction-methodology.yaml"
          - "agents/_index.md"

      synergies:
        # Productive collaborations with other agents
        - with: "{SYNERGY_AGENT_1}"
          pattern: "{SYNERGY_PATTERN_1}"

        - with: "{SYNERGY_AGENT_2}"
          pattern: "{SYNERGY_PATTERN_2}"

  output:
    format: "template_file"
    location: "00-system/templates/tpl-mind-clone-l6-l7.md"

  estimated_effort: "MEDIUM"
  depends_on: []
```

#### TASK-2.5.2: Apply template to all 12 mind clones

```yaml
task:
  id: "TASK-2.5.2"
  story: "STORY-2.5"
  title: "Apply template to all 12 mind clones"
  type: "implementation"
  priority: P1
  status: "BLOCKED"

  description: |
    Apply the L6-L7 template to each of the 12 mind clones,
    customizing the placeholders for each agent.

  agents_to_update:
    tier_0:
      - agent: "barbara-minto"
        specific_bias: "Over-reliance on pyramid structure"
        synergy: "gary-klein (intuition vs structure tension)"

      - agent: "gary-klein"
        specific_bias: "Favoring intuition over analysis"
        synergy: "barbara-minto (structure vs intuition)"

      - agent: "dave-snowden"
        specific_bias: "Seeing complexity everywhere"
        synergy: "barbara-minto (simplification tension)"

    tier_1:
      - agent: "tiago-forte"
        specific_bias: "PARA everywhere, even when not optimal"
        synergy: "sonke-ahrens (PARA vs Zettelkasten)"

      - agent: "sonke-ahrens"
        specific_bias: "Atomic notes even when synthesis needed"
        synergy: "tiago-forte (emergence vs structure)"

      - agent: "cal-newport"
        specific_bias: "Deep work absolutism"
        synergy: "david-allen (depth vs breadth)"

    tier_2:
      - agent: "nick-milo"
        specific_bias: "MOCs for everything"
        synergy: "andy-matuschak (navigation vs memory)"

      - agent: "david-allen"
        specific_bias: "Capture everything compulsion"
        synergy: "cal-newport (capture vs focus)"

      - agent: "andy-matuschak"
        specific_bias: "Spaced repetition even for non-memory tasks"
        synergy: "nick-milo (memory vs navigation)"

    tier_3:
      - agent: "maggie-appleton"
        specific_bias: "Visual metaphors even for abstract concepts"
        synergy: "edward-tufte (illustration vs data)"

      - agent: "anne-laure-le-cunff"
        specific_bias: "Over-psychologizing note-taking"
        synergy: "tiago-forte (science vs practice)"

      - agent: "edward-tufte"
        specific_bias: "Data-ink absolutism"
        synergy: "maggie-appleton (data vs story)"

  output:
    format: "multiple_agent_edits"

  estimated_effort: "HIGH"
  depends_on: ["TASK-2.5.1"]
```

---

## EPIC-3: Documentation Alignment (P2)

```yaml
epic:
  id: "EPIC-3"
  title: "Documentation Alignment"
  priority: P2
  status: "READY"
  owner: "doc-architect"

  objective: |
    Alinhar toda a documentação com a realidade do sistema:
    1. Atualizar contagens de agents
    2. Clarificar status de Epsilon
    3. Documentar Agent-in-Prompt pattern
    4. Sync STATE.yaml

  success_criteria:
    - "Documentation accuracy >= 95%"
    - "No misleading information about squads"
    - "All counts match reality"

  dependencies: ["EPIC-1", "EPIC-2"]

  stories: 3
  tasks: 9
```

---

## EPIC-4: Validation & Quality Assurance (P1)

```yaml
epic:
  id: "EPIC-4"
  title: "Validation & Quality Assurance"
  priority: P1
  status: "READY"
  owner: "squad-architect"

  objective: |
    Validar todas as mudanças e garantir qualidade:
    1. Validar cada squad modificada
    2. Testar integrações e handoffs
    3. Gerar relatório final de comparação

  success_criteria:
    - "All squads pass validation"
    - "Handoff chains work end-to-end"
    - "Health score >= 95/100"

  dependencies: ["EPIC-1", "EPIC-2", "EPIC-3"]

  stories: 3
  tasks: 9
```

---

## Execution Plan

### Phase Sequence

```
┌─────────────────────────────────────────────────────────────────────────────────────────────────────┐
│                                    EXECUTION PHASES                                                 │
├─────────────────────────────────────────────────────────────────────────────────────────────────────┤
│                                                                                                     │
│  PHASE 1: Infrastructure (EPIC-1)                                       Duration: 2-3 sessions     │
│  ═══════════════════════════════════════════════════════════════════════════════════════════════   │
│                                                                                                     │
│  Session 1A: mine-chief Evolution                                                                   │
│  ┌─────────────────────────────────────────────────────────────────────────────────────────────┐   │
│  │  1. TASK-1.1.1: Analyze current structure                                                   │   │
│  │  2. TASK-1.1.2: Design orchestration logic                                                  │   │
│  │  3. TASK-1.1.3: Implement Layer 1-5                                                         │   │
│  │  4. TASK-1.1.4: Add Layer 6                                                                 │   │
│  │  5. TASK-1.1.5: Add Layer 7                                                                 │   │
│  │  Checkpoint: mine-chief has 7 layers                                                        │   │
│  └─────────────────────────────────────────────────────────────────────────────────────────────┘   │
│                                                                                                     │
│  Session 1B: mine-chief Polish + Legacy Upgrades                                                    │
│  ┌─────────────────────────────────────────────────────────────────────────────────────────────┐   │
│  │  6. TASK-1.1.6: Add voice_dna                                                               │   │
│  │  7. TASK-1.1.7: Add output_examples                                                         │   │
│  │  8. TASK-1.1.8: Add anti_patterns                                                           │   │
│  │  9. TASK-1.1.9: Validate                                                                    │   │
│  │  10. STORY-1.2: discovery-scout upgrade                                                     │   │
│  │  11. STORY-1.3: harvest-collector upgrade                                                   │   │
│  │  Checkpoint: EPIC-1 complete, all pass SC_AGT_001                                           │   │
│  └─────────────────────────────────────────────────────────────────────────────────────────────┘   │
│                                                                                                     │
│  PHASE 2: Mind Clone Deepening (EPIC-2)                                 Duration: 3-4 sessions     │
│  ═══════════════════════════════════════════════════════════════════════════════════════════════   │
│                                                                                                     │
│  Session 2A: Template + Critical 3                                                                  │
│  ┌─────────────────────────────────────────────────────────────────────────────────────────────┐   │
│  │  1. TASK-2.5.1: Create L6-L7 template                                                       │   │
│  │  2. STORY-2.1: Expand nick-milo, david-allen, andy-matuschak                                │   │
│  │  Checkpoint: 3 critical agents expanded, template ready                                     │   │
│  └─────────────────────────────────────────────────────────────────────────────────────────────┘   │
│                                                                                                     │
│  Session 2B: Tier 0 + Tier 1                                                                        │
│  ┌─────────────────────────────────────────────────────────────────────────────────────────────┐   │
│  │  3. STORY-2.2: Enhance barbara-minto, gary-klein, dave-snowden                              │   │
│  │  4. STORY-2.3: Enhance tiago-forte, sonke-ahrens, cal-newport                               │   │
│  │  Checkpoint: Tier 0 + Tier 1 complete                                                       │   │
│  └─────────────────────────────────────────────────────────────────────────────────────────────┘   │
│                                                                                                     │
│  Session 2C: Tier 3 + Universal L6-L7                                                               │
│  ┌─────────────────────────────────────────────────────────────────────────────────────────────┐   │
│  │  5. STORY-2.4: Enhance maggie-appleton, anne-laure, edward-tufte                            │   │
│  │  6. TASK-2.5.2: Apply L6-L7 to all 12 mind clones                                           │   │
│  │  7. TASK-2.5.3: Validate handoff chains                                                     │   │
│  │  Checkpoint: EPIC-2 complete, all mind clones enhanced                                      │   │
│  └─────────────────────────────────────────────────────────────────────────────────────────────┘   │
│                                                                                                     │
│  PHASE 3: Documentation + Validation (EPIC-3 + EPIC-4)                  Duration: 1-2 sessions     │
│  ═══════════════════════════════════════════════════════════════════════════════════════════════   │
│                                                                                                     │
│  Session 3A: Documentation Alignment                                                                │
│  ┌─────────────────────────────────────────────────────────────────────────────────────────────┐   │
│  │  1. EPIC-3: All documentation updates                                                       │   │
│  │  2. EPIC-4 STORY-4.1: Squad validation                                                      │   │
│  │  Checkpoint: Documentation accurate, squads validated                                       │   │
│  └─────────────────────────────────────────────────────────────────────────────────────────────┘   │
│                                                                                                     │
│  Session 3B: Final Validation + Report                                                              │
│  ┌─────────────────────────────────────────────────────────────────────────────────────────────┐   │
│  │  3. EPIC-4 STORY-4.2: Integration testing                                                   │   │
│  │  4. EPIC-4 STORY-4.3: Final audit                                                           │   │
│  │  5. Update PRD-007 with results                                                             │   │
│  │  Checkpoint: PRD-007 COMPLETE, health score >= 95/100                                       │   │
│  └─────────────────────────────────────────────────────────────────────────────────────────────┘   │
│                                                                                                     │
└─────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

### Squad Creator Commands

```yaml
execution_commands:

  start_epic_1:
    session: "1A"
    commands:
      - "/squad-creator"
      - "*validate-agent agents/mine-chief.md"  # Baseline
      - "# Then follow TASK-1.1.1 through 1.1.5"

  continue_epic_1:
    session: "1B"
    commands:
      - "/squad-creator"
      - "# Follow TASK-1.1.6 through 1.1.9"
      - "*validate-agent agents/mine-chief.md"  # Should pass now
      - "# Repeat pattern for discovery-scout and harvest-collector"

  start_epic_2:
    session: "2A"
    commands:
      - "/squad-creator"
      - "# Create L6-L7 template (TASK-2.5.1)"
      - "# Expand critical 3 agents (STORY-2.1)"

  validate_progress:
    any_session:
    commands:
      - "/squad-creator"
      - "*squad-analytics"
      - "*validate-squad zeta"

  final_validation:
    session: "3B"
    commands:
      - "/squad-creator"
      - "*squad-analytics --detailed"
      - "*validate-squad alpha"  # Baseline comparison
      - "*validate-squad zeta"   # Should be close to alpha now
```

---

## Success Metrics

```yaml
metrics:

  before:
    health_score: 72
    squad_zeta_score: 35
    mine_chief_lines: 575
    mind_clone_avg_lines: 504
    agents_with_l6_l7: 19
    documentation_accuracy: 70

  after:
    health_score: ">= 95"
    squad_zeta_score: ">= 90"
    mine_chief_lines: ">= 1200"
    mind_clone_avg_lines: ">= 700"
    agents_with_l6_l7: 33
    documentation_accuracy: ">= 95"

  validation:
    all_agents_pass_sc_agt_001: true
    all_handoffs_work: true
    no_breaking_changes: true
```

---

## Risk Mitigation

```yaml
risks:

  - risk: "Expanding agents breaks existing functionality"
    probability: LOW
    impact: HIGH
    mitigation: |
      - Keep existing sections intact
      - Add new sections without modifying old ones
      - Validate after each agent edit
      - Test extraction pipeline after EPIC-1

  - risk: "L6-L7 template doesn't fit all agents"
    probability: MEDIUM
    impact: MEDIUM
    mitigation: |
      - Template has placeholders for customization
      - Review first 3 applications, adjust if needed
      - Some variation is acceptable

  - risk: "Session context limits prevent completing stories"
    probability: MEDIUM
    impact: MEDIUM
    mitigation: |
      - Clear checkpoints after each session
      - STATE.yaml updated with progress
      - HANDOFF files for continuity
      - Tasks are atomic and resumable
```

---

## Appendix: Task Checklist

```markdown
## EPIC-1: Critical Infrastructure Fixes (P0)

### STORY-1.1: mine-chief Full Evolution
- [ ] TASK-1.1.1: Analyze current mine-chief structure
- [ ] TASK-1.1.2: Design orchestration logic
- [ ] TASK-1.1.3: Implement Layer 1-5 expansion
- [ ] TASK-1.1.4: Add Layer 6 (Meta-Cognitive)
- [ ] TASK-1.1.5: Add Layer 7 (KB Integration)
- [ ] TASK-1.1.6: Add voice_dna complete
- [ ] TASK-1.1.7: Add 3+ output_examples
- [ ] TASK-1.1.8: Add 5+ anti_patterns
- [ ] TASK-1.1.9: Validate against SC_AGT_001

### STORY-1.2: discovery-scout 7-Layer Upgrade
- [ ] TASK-1.2.1: Audit current structure
- [ ] TASK-1.2.2: Add missing layers (L6, L7)
- [ ] TASK-1.2.3: Expand voice_dna
- [ ] TASK-1.2.4: Add output_examples
- [ ] TASK-1.2.5: Validate against SC_AGT_001

### STORY-1.3: harvest-collector 7-Layer Upgrade
- [ ] TASK-1.3.1: Audit current structure
- [ ] TASK-1.3.2: Add missing layers (L6, L7)
- [ ] TASK-1.3.3: Expand voice_dna
- [ ] TASK-1.3.4: Add output_examples
- [ ] TASK-1.3.5: Validate against SC_AGT_001

## EPIC-2: Mind Clone Deepening (P1)

### STORY-2.1: Critical Expansion (Under 300 lines)
- [ ] TASK-2.1.1: Expand nick-milo.md (290 → 500+)
- [ ] TASK-2.1.2: Expand david-allen.md (285 → 500+)
- [ ] TASK-2.1.3: Expand andy-matuschak.md (293 → 500+)

### STORY-2.2: Tier 0 Enhancement (Diagnosticians)
- [ ] TASK-2.2.1: Enhance barbara-minto.md (487 → 700+)
- [ ] TASK-2.2.2: Enhance gary-klein.md (486 → 700+)
- [ ] TASK-2.2.3: Enhance dave-snowden.md (513 → 700+)

### STORY-2.3: Tier 1 Enhancement (Masters)
- [ ] TASK-2.3.1: Enhance tiago-forte.md (882 → 1000+)
- [ ] TASK-2.3.2: Enhance sonke-ahrens.md (523 → 700+)
- [ ] TASK-2.3.3: Enhance cal-newport.md (514 → 700+)

### STORY-2.4: Tier 3 Enhancement (Specialists)
- [ ] TASK-2.4.1: Enhance maggie-appleton.md (364 → 500+)
- [ ] TASK-2.4.2: Enhance anne-laure-le-cunff.md (423 → 600+)
- [ ] TASK-2.4.3: Enhance edward-tufte.md (437 → 600+)

### STORY-2.5: Universal L6-L7 Addition
- [ ] TASK-2.5.1: Create L6-L7 template for mind clones
- [ ] TASK-2.5.2: Apply template to all 12 mind clones
- [ ] TASK-2.5.3: Validate handoff chains work

## EPIC-3: Documentation Alignment (P2)

### STORY-3.1: Agent Registry Update
- [ ] TASK-3.1.1: Update agents/_index.md with correct counts
- [ ] TASK-3.1.2: Add word count achieved column
- [ ] TASK-3.1.3: Add quality score per agent

### STORY-3.2: CLAUDE.md Clarification
- [ ] TASK-3.2.1: Document Agent-in-Prompt pattern
- [ ] TASK-3.2.2: Clarify Epsilon as namespace
- [ ] TASK-3.2.3: Update agent/squad counts

### STORY-3.3: STATE.yaml Sync
- [ ] TASK-3.3.1: Sync agent counts
- [ ] TASK-3.3.2: Mark Epsilon status
- [ ] TASK-3.3.3: Update quality metrics

## EPIC-4: Validation & Quality Assurance (P1)

### STORY-4.1: Squad Validation
- [ ] TASK-4.1.1: Run *validate-squad zeta
- [ ] TASK-4.1.2: Run *validate-squad alpha (baseline)
- [ ] TASK-4.1.3: Compare and report delta

### STORY-4.2: Integration Testing
- [ ] TASK-4.2.1: Test mine-chief orchestration
- [ ] TASK-4.2.2: Test mind clone handoffs
- [ ] TASK-4.2.3: Test full Deep Mine pipeline

### STORY-4.3: Final Audit
- [ ] TASK-4.3.1: Run *squad-analytics
- [ ] TASK-4.3.2: Generate comparison report
- [ ] TASK-4.3.3: Update PRD-007 with results
```

---

*PRD-007: Squad Architecture Evolution*
*Status: APPROVED | Priority: CRITICAL | Type: SYSTEM EVOLUTION*
*4 Epics | 14 Stories | 52 Tasks*
*Target: Health Score 72 → 95*
*"Elevar Squad Zeta de 30% para 90%+ da capacidade cognitiva do core"*
