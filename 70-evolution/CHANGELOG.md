# AURUM Changelog

> All notable changes to the AURUM Cognitive Refinery system.

Format based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)

---

## [3.1.0] - 2026-01-29 - "Native Integration Edition"

### Added

#### ANATOMISTA Integration (PRD-004)
- **G-MODE Gate**: Novo passo no pipeline para escolher FULL (com ANATOMISTA) ou LITE mode
- **Structural Context**: Propagacao de contexto estrutural quando FULL mode selecionado
- **6-Layer Analysis**: Analise estrutural completa antes da extracao (quando FULL)
- **Anatomies KB**: `25-anatomies/` com 2 anatomias importadas + MOC

#### Output Configuration
- **config.yaml output section**: Configuracao centralizada de idioma, tom, estilo
- **PT-BR default**: Todos outputs em portugues brasileiro por padrao
- **CONFIG_CONTEXT propagation**: Contexto de config passado via handoffs

#### Native Integration
- **Config loading (PASSO 1.2)**: refine.md agora carrega config.yaml no inicio
- **Handoff payloads**: Incluem config_context e structural_context
- **output-awareness.yaml**: Protocolo centralizado para agents respeitarem config

#### New Folders
- `25-anatomies/` - Anatomias estruturais (ANAT-*)
- `26-structural-templates/` - Templates estruturais (futuro)

#### New Files
- `knowledge/core/output-awareness.yaml` - Protocolo de output awareness
- `.claude/commands/AURUM/tasks/dissect.md` - Comando de dissecacao
- `40-meta/baseline-metrics-20260129.md` - Metricas baseline pre-ANATOMISTA
- `25-anatomies/EXTERNAL-VERSION.md` - Tracking de versao externa

### Changed
- **refine.md**: Agora com 12 passos (era 11), incluindo G-MODE gate
- **Pipeline**: `P0 → G-MODE → P0 → G0 → ...` (G-MODE antes de P0)
- **config.yaml**: Adicionada secao `anatomista` com configuracoes

### Improved
- **User choice**: Usuario pode escolher FULL ou LITE mode a cada extracao
- **Consistency**: Config propagada para todos agents via handoff
- **Traceability**: Baseline metrics para validar melhorias futuras

### Technical Details
- PRD-004: Approved with conditions by Dream Team
- 5 phases of native integration implemented
- New pipeline step count: 12 (was 11)

---

## [3.0.0] - 2026-01-28 - "Dream Team Engine Upgrade"

### Added

#### 7-Layer Cognitive Architecture
- **Layer 1**: Knowledge Substrate - What agents KNOW (domains, heuristics, patterns)
- **Layer 2**: Cognitive Processing - HOW agents THINK (reasoning, flags, causality)
- **Layer 3**: Execution Capabilities - HOW agents ACT (decisions, tools, outputs)
- **Layer 4**: Personality Calibration - WHO agents ARE (style, values, boundaries)
- **Layer 5**: Context Adaptation - WHEN agents ADJUST (modes, contexts)
- **Layer 6**: Meta-Cognitive Awareness - Self-observation, bias detection, strange loops
- **Layer 7**: Knowledge Base Integration - Cross-agent knowledge, handoffs, external sources

#### 18 State-of-Art Agents (~135k words total)
| Agent | Type | Words | Inspiration |
|-------|------|-------|-------------|
| refinery-maestro | THINKER | 5,200 | Forte + Munger + Bush |
| insight-miner | THINKER | 11,500 | Kahneman + Klein |
| knowledge-weaver | THINKER | 10,847 | Bush + Luhmann |
| pattern-harvester | THINKER | 8,100 | Alexander + Taleb |
| evolution-architect | THINKER | 4,500 | Darwin + Deming + Ries |
| methodology-distiller | THINKER | 11,800 | Drucker + Dalio |
| framework-crystallizer | THINKER | 12,400 | Osterwalder + Christensen |
| content-alchemist | HYBRID | 9,500 | Kleon + Sivers |
| system-reflector | HYBRID | 12,600 | Ackoff + Hofstadter |
| source-decoder | EXECUTOR | 7,200 | Shannon + Miller |
| vault-engineer | EXECUTOR | 6,800 | Knuth + Fowler |
| normalizer | EXECUTOR | 3,847 | Deming + Fowler |
| schema-enforcer | EXECUTOR | 6,847 | Codd + Kleppmann |
| link-auditor | EXECUTOR | 8,200 | Barabasi + Berners-Lee |
| doc-architect | THINKER | 11,847 | Procida + Martin |
| doc-auditor | EXECUTOR | 8,547 | Feathers + Popper |
| doc-scribe | EXECUTOR | 3,672 | Zinsser + Pinker |
| log-chronicler | EXECUTOR | 8,500 | Gray + Vogels |
| reflexion-engine | THINKER | 3,500 | Argyris + Schon |

#### New Files
- `synergy-design.yaml` - Team orchestration with 25 handoff protocols, 6 productive tensions, 30 vocabulary terms
- `agents/_index.md` - Agent registry with full metadata
- `70-evolution/prds/PRD-001-engine-upgrade-v3.md` - Evolution PRD

#### New Agents (2)
- `log-chronicler` (Squad Delta) - Operation logging and history
- `reflexion-engine` (Squad Sigma) - Learning extraction and double-loop

### Changed
- Agent architecture upgraded from 5-layer to 7-layer
- Average agent depth from ~300 words to ~7,500 words
- Squad Sigma expanded to 3 agents (added reflexion-engine)
- Squad Delta expanded to 4 agents (added log-chronicler)
- All 18 agents now have full meta-cognitive Layer 6 capabilities
- 40+ thought leaders embedded (was: mentioned)

### Improved
- **Handoff Protocols**: Now formalized in synergy-design.yaml with 25 protocols
- **Productive Tensions**: 6 tensions documented (quality vs speed, depth vs breadth, etc.)
- **Shared Vocabulary**: 30 terms standardized across agents
- **Anti-Patterns**: 7 explicitly documented and mitigated

### Technical Details
- Validation Score: 95.7% (higher standard than v2.x's 97%)
- Total Words: ~135,000 across all agents
- Average Quality: 95.7/100
- Blockers: 0
- Major Issues: 0
- Generator: Dream Team Engine v1.0.0

---

## [2.0.0] - 2026-01-27

### Added

#### New Modules
- **Normalizer Module** - Vault compliance validation and auto-fix
  - vault-normalizer agent (commander)
  - schema-enforcer agent
  - link-auditor agent
  - 8-dimension vault health scoring
  - Pipeline N0-N4 with gates GN0-GN2

- **Meta-Learning Module** - System self-observation and learning
  - pattern-harvester agent
  - system-reflector agent (shared with Evolution)
  - Learning logs (EL-{batch_id})
  - Pattern artifacts (PAT-{date}-{seq})
  - Pipeline ML0-ML3 with gates GML0-GML1

- **Evolution Module** - Traceable system improvement
  - evolution-architect agent
  - PRD-based evolution proposals
  - CHANGELOG.md and ROADMAP.md
  - Pipeline E0-E2 with gates GE0-GE1

#### New Agents (6)
- vault-normalizer (Squad Omega)
- schema-enforcer (Squad Omega)
- link-auditor (Squad Omega)
- pattern-harvester (Squad Sigma)
- system-reflector (Squad Sigma/Phoenix)
- evolution-architect (Squad Phoenix)

#### New Commands (13)
- `/AURUM:tasks:normalize` - Run normalization pipeline
- `/AURUM:tasks:audit-vault` - Full vault health audit
- `/AURUM:tasks:validate-schema` - Schema validation only
- `/AURUM:tasks:check-links` - Link integrity check
- `/AURUM:tasks:fix-links` - Repair broken links
- `/AURUM:tasks:reflect` - Trigger system reflection
- `/AURUM:tasks:harvest-patterns` - Detect cross-extraction patterns
- `/AURUM:tasks:show-patterns` - View discovered patterns
- `/AURUM:tasks:propose-evolution` - Generate evolution PRD
- `/AURUM:tasks:review-prds` - Review pending PRDs
- `/AURUM:tasks:implement-prd` - Implement approved PRD
- `/AURUM:tasks:run-routine` - Execute system routine
- `/AURUM:tasks:show-learnings` - View learning logs

#### New Folder Structure
- 20-methodologies/ (was: 20-refined/methodologies/)
- 21-frameworks/ (was: 20-refined/frameworks/)
- 22-insights/ (was: 20-refined/insights/)
- 23-content-ideas/ (was: 20-refined/content-ideas/)
- 24-connections/ (was: 20-refined/connections/)
- 60-meta-learning/ - Learning logs, patterns, reflections
- 70-evolution/ - PRDs, CHANGELOG, ROADMAP
- 80-system/ - System files as Obsidian notes

#### New Templates (5)
- tpl-learning-log.md
- tpl-pattern.md
- tpl-evolution-prd.md
- tpl-weekly-digest.md
- tpl-health-report.md

#### New Metadata Fields
- `id` - Unique identifier (TYPE-YYYYMMDD-SEQ)
- `extraction_batch` - Links artifact to extraction
- `modified_at` - Last modification timestamp
- `quality_score` - Calculated quality (0-100)
- `version` - Artifact version number
- `parent` / `children` - Version lineage
- `changelog` - Artifact change history

#### System Features
- Squad structure (Alpha, Omega, Sigma, Phoenix)
- 10 Laws of the System
- 5 Meta-Principles
- Dual-Process Cognition (System 1 / System 2)
- Universal Handoff Protocol with error classification
- 7-Layer Consciousness Model
- 3 Standard Routines (Session, Post-Extraction, Weekly)

### Changed
- Folder structure flattened (20-24 instead of nested 20-refined/)
- Frontmatter schema expanded with new required fields
- Tag taxonomy expanded with new categories
- Health scoring now 8-dimensional
- Agent contracts formalized with handoff protocols

### Fixed
- N/A (major version release)

### Deprecated
- Old folder structure (20-refined/{type}/)
- Old frontmatter schema (use new universal schema)

### Removed
- N/A

### Security
- N/A

---

## [1.1.0] - Previous Version

### Summary
- State-of-Art Edition
- 8 agents
- 4 extraction lenses
- 6-phase pipeline
- 4 quality gates
- 9 slash commands
- 93% validation score

---

*AURUM Evolution Tracking*
*Law 07: Track everything*
