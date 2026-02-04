# PRD-006: Deep Mine Module - Autonomous Knowledge Harvesting

> **Status:** IMPLEMENTED
> **Author:** Refinery Maestro
> **Date:** 2026-02-03
> **Priority:** HIGH
> **Type:** NEW MODULE

---

## Executive Summary

Adicionar um novo modulo **DEEP MINER** ao AURUM que permite mineracao autonoma de conhecimento de multiplas fontes (GitHub repos, docs, web) enquanto o usuario dorme. O modulo roda em background, aplica o pipeline de extracao existente, e gera um relatorio consolidado.

---

## Problem Statement

### Situacao Atual
- Usuario precisa estar presente para cada extracao
- Fontes ricas (repos, docs) requerem multiplas sessoes manuais
- Conhecimento sobre ferramentas/frameworks evolui rapidamente
- Nao ha forma de "nutrir" o vault autonomamente

### Situacao Desejada
- Um comando `/AURUM:tasks:deep-mine` que:
  1. Recebe um "Mining Manifest" (lista de targets)
  2. Roda em background enquanto usuario dorme
  3. Aplica pipeline de extracao para cada fonte
  4. Gera relatorio consolidado de descobertas
  5. Atualiza vault com artefatos curados

---

## Proposed Solution

### New Module: DEEP MINER (Squad Zeta)

```yaml
module:
  name: "Deep Miner"
  codename: "ZETA"
  status: "NEW"
  squad: "Zeta"

  pipeline: "DM-P0 → DM-G0 → DM-P1 → DM-G1 → DM-P2(parallel) → DM-G2 → DM-P3 → DM-P4 → DM-G3 → DM-P5"

  new_agents:
    - discovery-scout      # Find and evaluate targets
    - harvest-collector    # Extract content from sources

  reuses_agents:
    - refinery-maestro     # Orchestration
    - source-decoder       # Normalization
    - methodology-distiller
    - framework-crystallizer
    - insight-miner
    - content-alchemist
    - knowledge-weaver
    - vault-engineer
```

---

## Architecture

### Pipeline Visual

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    DEEP MINE PIPELINE (DM-*)                                │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   INPUT: Mining Manifest                                                    │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ manifest:                                                           │   │
│   │   batch_id: "DM-20260203-001"                                       │   │
│   │   targets:                                                          │   │
│   │     - type: github_repo                                             │   │
│   │       url: "anthropics/claude-code"                                 │   │
│   │       depth: deep                                                   │   │
│   │       priority: 1                                                   │   │
│   │     - type: github_repo                                             │   │
│   │       url: "glittercowboy/get-shit-done"                            │   │
│   │       depth: deep                                                   │   │
│   │       priority: 2                                                   │   │
│   │     - type: topic_search                                            │   │
│   │       query: "Ralph Loop AI agent 2026"                             │   │
│   │       max_sources: 5                                                │   │
│   │   settings:                                                         │   │
│   │     run_mode: background                                            │   │
│   │     max_runtime_hours: 6                                            │   │
│   │     throttle_seconds: 30                                            │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│     │                                                                       │
│     ▼                                                                       │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ DM-P0: MANIFEST PARSE                    Agent: refinery-maestro    │   │
│   │   - Validate manifest structure                                     │   │
│   │   - Resolve GitHub URLs to API endpoints                            │   │
│   │   - Estimate total mining time                                      │   │
│   │   - Create mining session in STATE.yaml                             │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│     │                                                                       │
│     ▼                                                                       │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ DM-G0: MANIFEST APPROVAL                                            │   │
│   │   - Show targets, estimated time, depth                             │   │
│   │   - User approves or adjusts                                        │   │
│   │   - CRITICAL: This is the LAST user interaction before background  │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│     │                                                                       │
│     ▼                                                                       │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ DM-P1: DISCOVERY                         Agent: discovery-scout     │   │
│   │   For each target:                                                  │   │
│   │   - GitHub: Fetch repo metadata, README, tree structure             │   │
│   │   - Topic: WebSearch → top 5 URLs                                   │   │
│   │   - Evaluate density potential (1-10)                               │   │
│   │   - Create target_list.yaml with ordered queue                      │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│     │                                                                       │
│     ▼                                                                       │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ DM-G1: DISCOVERY CHECKPOINT                                         │   │
│   │   - Log discovery results to STATE.yaml                             │   │
│   │   - Skip targets with density < 3                                   │   │
│   │   - Continue autonomously (no user prompt)                          │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│     │                                                                       │
│     ▼                                                                       │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ DM-P2: HARVEST (parallel per target)     Agent: harvest-collector   │   │
│   │   For each approved target (parallel Task tools):                   │   │
│   │                                                                     │   │
│   │   GitHub Depth Levels:                                              │   │
│   │   ┌─────────────────────────────────────────────────────────────┐   │   │
│   │   │ QUICK:    README.md only                                    │   │   │
│   │   │ STANDARD: README + docs/*.md + CHANGELOG                    │   │   │
│   │   │ DEEP:     + examples/ + src/ structure + issues + discussions   │   │
│   │   └─────────────────────────────────────────────────────────────┘   │   │
│   │                                                                     │   │
│   │   Web Depth Levels:                                                 │   │
│   │   ┌─────────────────────────────────────────────────────────────┐   │   │
│   │   │ QUICK:    Main page only                                    │   │   │
│   │   │ STANDARD: + linked docs pages                               │   │   │
│   │   │ DEEP:     + examples + API reference + blog posts           │   │   │
│   │   └─────────────────────────────────────────────────────────────┘   │   │
│   │                                                                     │   │
│   │   Output: raw_content/{target_slug}/*.md                            │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│     │                                                                       │
│     ▼                                                                       │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ DM-G2: HARVEST VALIDATION                                           │   │
│   │   - Verify content was fetched successfully                         │   │
│   │   - Log failed targets for retry                                    │   │
│   │   - Continue with successful targets                                │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│     │                                                                       │
│     ▼                                                                       │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ DM-P3: REFINE (sequential per source)    Agents: Full Alpha Squad   │   │
│   │   For each harvested source:                                        │   │
│   │   ┌─────────────────────────────────────────────────────────────┐   │   │
│   │   │ 1. source-decoder: Normalize raw content                    │   │   │
│   │   │ 2. refinery-maestro: Route to lenses                        │   │   │
│   │   │ 3. 4 lenses (parallel): Extract artifacts                   │   │   │
│   │   │ 4. knowledge-weaver: Connect artifacts                      │   │   │
│   │   │ 5. vault-engineer: Crystallize to vault                     │   │   │
│   │   └─────────────────────────────────────────────────────────────┘   │   │
│   │                                                                     │   │
│   │   Throttle: 30s between sources (rate limit protection)            │   │
│   │   Checkpoint: Update STATE.yaml after each source                  │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│     │                                                                       │
│     ▼                                                                       │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ DM-P4: SYNTHESIZE                        Agent: knowledge-weaver    │   │
│   │   - Cross-source pattern detection                                  │   │
│   │   - Create synthesis artifact (SYN-{batch_id}.md)                   │   │
│   │   - Identify knowledge gaps                                         │   │
│   │   - Generate follow-up mining suggestions                           │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│     │                                                                       │
│     ▼                                                                       │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ DM-G3: FINAL VALIDATION                                             │   │
│   │   - Verify all artifacts created successfully                       │   │
│   │   - Check vault health post-mining                                  │   │
│   │   - Calculate mining yield metrics                                  │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│     │                                                                       │
│     ▼                                                                       │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ DM-P5: REPORT                            Agent: refinery-maestro    │   │
│   │   - Generate mining report (MINE-{batch_id}-REPORT.md)              │   │
│   │   - Update STATE.yaml with final metrics                            │   │
│   │   - Log to 40-meta/mining-log.md                                    │   │
│   │   - Optionally: Send notification (hook)                            │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│     │                                                                       │
│     ▼                                                                       │
│   OUTPUT:                                                                   │
│   ├── 00-inbox/deep-mine/{batch_id}/raw/     # Raw harvested content       │
│   ├── 20-24-*/                                # Extracted artifacts         │
│   ├── 40-meta/mining-reports/MINE-*-REPORT.md                              │
│   └── STATE.yaml                              # Updated metrics             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## New Agents

### 1. discovery-scout

```yaml
agent:
  name: "Discovery Scout"
  slug: "discovery-scout"
  cognitive_type: "EXECUTOR"
  role: "Target Discovery & Evaluation"
  icon: "🔭"

  capabilities:
    - "GitHub API integration (gh CLI)"
    - "WebSearch for topic discovery"
    - "Density scoring for sources"
    - "Rate limit awareness"

  tools:
    - Bash (gh)
    - WebSearch
    - WebFetch
    - Read
    - Write

  heuristics:
    - "Prioritize repos with > 1k stars"
    - "Prefer repos with /docs folder"
    - "Skip archived/unmaintained repos"
    - "Evaluate README length as quality signal"
```

### 2. harvest-collector

```yaml
agent:
  name: "Harvest Collector"
  slug: "harvest-collector"
  cognitive_type: "EXECUTOR"
  role: "Content Extraction from Sources"
  icon: "🌾"

  capabilities:
    - "GitHub content fetching (gh api)"
    - "Web page scraping (WebFetch)"
    - "Smart depth control"
    - "Rate limit throttling"

  tools:
    - Bash (gh)
    - WebFetch
    - Read
    - Write

  depth_strategies:
    github:
      quick:
        - README.md
      standard:
        - README.md
        - docs/*.md
        - CHANGELOG.md
        - CONTRIBUTING.md
      deep:
        - All standard files
        - examples/**/*.md
        - src/ structure analysis
        - Top 10 recent issues
        - Top 5 discussions

    web:
      quick:
        - Main page content
      standard:
        - Main page
        - Linked /docs pages
      deep:
        - All standard
        - /api reference
        - /examples
        - /blog recent posts
```

---

## New Command

### /AURUM:tasks:deep-mine

```markdown
# Deep Mine - Autonomous Knowledge Harvesting

> **ESTE COMANDO EXECUTA EM BACKGROUND. RODA ENQUANTO VOCE DORME.**

## EXECUTION MODE

Este comando:
1. Valida o manifest de mineracao
2. Pede aprovacao UNICA do usuario (DM-G0)
3. Roda em background (Task com run_in_background: true)
4. Atualiza STATE.yaml em cada checkpoint
5. Gera relatorio final quando completo

## USAGE

### Interactive Mode
```
/AURUM:tasks:deep-mine
```
Abre wizard para criar manifest interativamente.

### Manifest Mode
```
/AURUM:tasks:deep-mine --manifest mining-manifest.yaml
```
Usa manifest pre-definido.

### Quick Mode
```
/AURUM:tasks:deep-mine --targets "anthropics/claude-code,glittercowboy/get-shit-done" --depth deep
```
Lista rapida de targets.

## MANIFEST SCHEMA

```yaml
# mining-manifest.yaml
version: "1.0"
batch_id: "DM-20260203-001"

targets:
  # GitHub repos
  - type: github_repo
    url: "anthropics/claude-code"
    depth: deep
    priority: 1
    focus: ["CHANGELOG", "docs/", "examples/"]

  - type: github_repo
    url: "glittercowboy/get-shit-done"
    depth: deep
    priority: 2

  - type: github_repo
    url: "SynkraAI/aios-core"
    depth: standard
    priority: 3

  - type: github_repo
    url: "essamamdani/openclaw-coolify"
    depth: deep
    priority: 1

  # Topic searches
  - type: topic_search
    query: "Ralph Loop AI agent feedback 2026"
    max_sources: 5
    depth: standard
    priority: 2

  - type: topic_search
    query: "information architecture PKM 2026"
    max_sources: 3
    depth: standard
    priority: 3

settings:
  run_mode: background
  max_runtime_hours: 6
  throttle_seconds: 30
  parallel_harvests: 3
  skip_if_density_below: 3

notifications:
  on_complete: false  # Future: webhook/email
  checkpoint_interval: 30  # minutes
```

## OUTPUT

### Mining Report (40-meta/mining-reports/)

```markdown
# Mining Report: DM-20260203-001
> Generated: 2026-02-04 06:30 UTC

## Summary
- **Duration:** 4h 23m
- **Targets Processed:** 8/9 (1 failed)
- **Artifacts Extracted:** 47
- **Vault Health Post-Mining:** 87/100 (A)

## Per-Target Results

| Target | Type | Density | Artifacts | Status |
|--------|------|---------|-----------|--------|
| anthropics/claude-code | github | 9 | 12 | SUCCESS |
| glittercowboy/get-shit-done | github | 8 | 8 | SUCCESS |
| SynkraAI/aios-core | github | 6 | 4 | SUCCESS |
| essamamdani/openclaw-coolify | github | 8 | 9 | SUCCESS |
| Ralph Loop (5 sources) | topic | 7 avg | 11 | SUCCESS |
| Information Architecture | topic | 5 avg | 3 | PARTIAL |

## Top Discoveries

### Methodologies (12)
1. MTH-20260204-001: MCP Tool Search Lazy Loading
2. MTH-20260204-002: Ralph Loop Iteration Pattern
3. ...

### Frameworks (9)
1. FWK-20260204-001: GSD Spec-Driven Development
2. FWK-20260204-002: OpenClaw Skill Architecture
3. ...

### Insights (15)
1. INS-20260204-001: "Define success criteria upfront, let agent iterate"
2. INS-20260204-002: "Verification beats confidence"
3. ...

## Cross-Source Patterns Detected

### PAT-RALPH-VERIFICATION
Multiple sources converge on verification-first paradigm:
- GSD uses spec validation
- Ralph Loop uses external verification
- OpenClaw uses MCP skill contracts

### PAT-MCP-ECOSYSTEM
All modern agent frameworks use Model Context Protocol:
- Claude Code native MCP
- OpenClaw 100+ MCP skills
- GSD MCP integration

## Suggested Follow-Up Mining
1. Deep dive into MCP specification
2. Explore CrewAI vs GSD comparison
3. Research Moltbook (AI social network)

## Failed Targets
- SomeRepo/project: Rate limited, retry in 1h
```

---

## Implementation Plan

### Phase 1: Foundation (1-2 hours)
1. Create command stub `/AURUM:tasks:deep-mine`
2. Create agent stubs (discovery-scout, harvest-collector)
3. Create manifest schema validation
4. Create folder structure (40-meta/mining-reports/)

### Phase 2: Discovery Pipeline (2-3 hours)
1. Implement DM-P0 (manifest parse)
2. Implement DM-G0 (approval gate)
3. Implement DM-P1 (discovery with gh + WebSearch)
4. Implement DM-G1 (checkpoint)

### Phase 3: Harvest Pipeline (3-4 hours)
1. Implement DM-P2 (parallel harvest)
2. Implement depth strategies
3. Implement rate limiting
4. Implement DM-G2 (validation)

### Phase 4: Refine Integration (2-3 hours)
1. Implement DM-P3 (reuse existing refine pipeline)
2. Add per-source checkpointing
3. Implement DM-P4 (cross-source synthesis)

### Phase 5: Reporting (1-2 hours)
1. Implement DM-G3 (final validation)
2. Implement DM-P5 (report generation)
3. Update STATE.yaml schema for mining

---

## Integration with Existing System

### STATE.yaml Additions

```yaml
# Add to modules section
deep_miner:
  status: "ACTIVE"
  squad: "Zeta"
  agents: 2  # + reuses Alpha squad
  commands: 3  # deep-mine, mine-status, mine-resume
  pipeline: "DM-P0→DM-G0→DM-P1→DM-G1→DM-P2→DM-G2→DM-P3→DM-P4→DM-G3→DM-P5"

# Add to metrics section
mining:
  total_runs: 0
  last_batch: null
  total_sources_mined: 0
  total_artifacts_from_mining: 0
  active_session: null
```

### New Folders

```
40-meta/
  mining-reports/       # MINE-{batch}-REPORT.md
  mining-log.md         # Append-only log

00-inbox/
  deep-mine/            # Raw harvested content
    {batch_id}/
      raw/
        {target_slug}/
```

---

## Ralph Loop Integration (Future Enhancement)

O Ralph Loop pode ser integrado no DM-P3 para extracoes mais robustas:

```yaml
ralph_loop_config:
  enabled: false  # Start without, add later
  max_iterations: 5
  success_criteria:
    min_artifacts: 3
    min_confidence: 70
  verification:
    method: "schema + connections + density"
```

---

## Risk Assessment

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Rate limiting | HIGH | MEDIUM | Throttle 30s, retry logic |
| Context overflow | MEDIUM | HIGH | Chunk per source, summarize |
| Poor quality sources | MEDIUM | LOW | Density gate, skip low |
| Long runtime | LOW | MEDIUM | Max 6h limit, checkpoints |
| GitHub API changes | LOW | HIGH | Use gh CLI, graceful fallback |

---

## Success Criteria

1. User can start mining and go sleep
2. Mining completes without intervention
3. Report is waiting when user returns
4. Artifacts are in vault, connected
5. STATE.yaml reflects accurate metrics

---

## Appendix: First Mining Session Targets

Para a primeira execucao (proposta do usuario):

```yaml
targets:
  - type: github_repo
    url: "anthropics/claude-code"
    depth: deep
    focus: ["CHANGELOG.md", "docs/", "src/"]
    priority: 1

  - type: github_repo
    url: "essamamdani/openclaw-coolify"
    depth: deep
    focus: ["README.md", "docs/", "skills/"]
    priority: 1

  - type: github_repo
    url: "SynkraAI/aios-core"
    depth: standard
    priority: 2

  - type: github_repo
    url: "glittercowboy/get-shit-done"
    depth: deep
    focus: ["README.md", "GSD-STYLE.md", "agents/"]
    priority: 1

  - type: topic_search
    query: "Ralph Loop AI agent feedback verification 2026"
    max_sources: 5
    priority: 1

  - type: topic_search
    query: "information architecture second brain PKM"
    max_sources: 3
    priority: 3
```

---

**PRD-006: Deep Mine Module**
*Status: DRAFT*
*Author: Refinery Maestro*
*Date: 2026-02-03*
