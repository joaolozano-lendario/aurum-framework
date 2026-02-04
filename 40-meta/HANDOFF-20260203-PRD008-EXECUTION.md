# SESSION HANDOFF - PRD-008: AURUM Intelligence Export Engine (EXECUTION)

## Date: 2026-02-03T21:30:00Z

---

## ACTIVATION PROMPT

```
Leia o handoff em 40-meta/HANDOFF-20260203-PRD008-EXECUTION.md

Voce e o Squad Creator (@squad-architect). Sua missao:

1. LER o handoff COMPLETO (tem TUDO: schemas, agents, contracts, gates, handoffs, rollback)
2. ENTRAR em PLAN MODE para escrever PRD-008 em 70-evolution/prds/PRD-008-intelligence-export-engine.md
   - Seguir formato EXATO do PRD-007 (mesmo arquivo: 70-evolution/prds/PRD-007-squad-architecture-evolution.md)
   - 4 EPICs, Stories com Tasks detalhadas
3. Apos APROVACAO do usuario, EXECUTAR implementacao com maxima eficiencia
   - Use Task tool para paralelizar (agents em batch, schemas em paralelo)
   - Use *create-agent para cada agent do Squad Gamma
   - Use *validate-squad gamma no final

REGRAS:
- Implementacao 100% ADITIVA (zero modificacoes em codigo existente)
- Agents com 800+ lines, 7-layer compliant (SC_AGT_001)
- Todos contracts, handoffs e gates documentados
- Opt-in design: /refine continua funcionando sem packaging
```

---

## CONTEXT COMPLETO

### O Que E

AURUM (Cognitive Refinery v3.3.0) e um segundo cerebro inteligente que extrai, normaliza, aprende e evolui conhecimento. PRD-008 adiciona uma **camada de exportacao** que transforma artifacts internos em formatos injetaveis para IAs e humanos.

### A Visao

```
AURUM nao e so um vault. E uma REFINARIA que EXPORTA inteligencia atomizada.

                          ┌─────────────┐
        SOURCES ─────────>│    AURUM    │
                          │  REFINERY   │
                          └──────┬──────┘
                                 │
                ┌────────────────┼────────────────┐
                v                v                v
         ┌──────────┐     ┌──────────┐     ┌──────────┐
         │  PILLS   │     │  SKILLS  │     │ ASTEROIDS│
         │(capsulas │     │(scripts  │     │(micro-   │
         │ de saber)│     │ de acao) │     │ impactos)│
         └────┬─────┘     └────┬─────┘     └────┬─────┘
              │                │                │
   ┌──────────┴────────────────┴────────────────┴──────────┐
   v                    v                    v              v
Squad Copy        Squad MMOS         {{ORGANIZATION}}   Outros
```

### Os 3 Formatos de Exportacao

#### 1. PILLS (Capsulas de Conhecimento para IA)
- **Fonte:** INS-* (insights) + FWK-* (frameworks)
- **Schema ja existe:** `00-system/schemas/knowledge-pill.schema.yaml` (300 lines)
- **ID Pattern:** `PILL-{TYPE}-{DOMAIN}-YYYYMMDD-SEQ`
- **Pasta:** `30-pills/` (ja tem subpasta por dominio)
- **Uso:** Injetar em contexto de agents como knowledge base

```yaml
pill:
  id: "PILL-TEC-copywriting-20260203-001"
  type: "technique"  # enum: technique, framework, heuristic, pattern
  domain: "copywriting"
  core:
    name: "AIDA Headlines"
    one_liner: "Estrutura Attention-Interest-Desire-Action para headlines que convertem"
    source: "Gary Halbert + Eugene Schwartz"
  injection:
    trigger: "Quando criar headlines ou titulos"
    context_required: ["produto", "audiencia", "objetivo"]
    activation_mode: "suggest"  # auto | manual | suggest
  content:
    essence: "O conhecimento atomico"
    steps: ["..."]
    examples: [{input, output}]
    anti_patterns: ["..."]
  metadata:
    confidence: 0.9
    used_by_agents: ["content-alchemist"]
```

#### 2. SKILLS (Scripts de Acao Executavel)
- **Fonte:** MTH-* (metodologias) + PAT-* (patterns)
- **Schema a criar:** `00-system/schemas/knowledge-skill.schema.yaml`
- **ID Pattern:** `SKILL-{ACTION}-{DOMAIN}-YYYYMMDD-SEQ`
- **Pasta:** `31-skills/`

```yaml
skill:
  id: "SKILL-WRK-productivity-20260203-001"
  type: "workflow"  # enum: workflow, procedure, checklist, automation
  domain: "productivity"
  core:
    name: "Deep Work Protocol"
    one_liner: "Protocolo de 4h de trabalho profundo com blocos de foco"
    source: "MTH-20260128-003"
  execution:
    trigger: "Quando iniciar sessao de trabalho focado"
    preconditions: ["ambiente silencioso", "tarefas definidas"]
    steps:
      - "Definir objetivo da sessao (1 frase)"
      - "Bloquear notificacoes"
      - "Timer de 90min (primeiro bloco)"
      - "Pausa de 15min"
      - "Timer de 90min (segundo bloco)"
      - "Review de 30min"
    postconditions: ["output documentado", "proxima sessao planejada"]
    rollback: "Se interrompido, registrar ponto de parada e retomar"
  metadata:
    confidence: 0.85
    source_extraction: "EXT-20260128-001"
    used_by_agents: ["methodology-distiller"]
```

#### 3. ASTEROIDS (Micro-Impactos de Conhecimento)
- **Fonte:** CTI-* (content ideas)
- **Schema a criar:** `00-system/schemas/knowledge-asteroid.schema.yaml`
- **ID Pattern:** `AST-{PATTERN}-{DOMAIN}-YYYYMMDD-SEQ`
- **Pasta:** `32-asteroids/`

```yaml
asteroid:
  id: "AST-HK-copywriting-20260203-001"
  type: "hook"  # enum: hook, insight-bomb, contrarian, reframe
  domain: "copywriting"
  core:
    name: "The Curiosity Gap"
    one_liner: "Abra um gap entre o que o leitor sabe e o que quer saber"
    source: "CTI-20260128-005"
  impact:
    trigger: "Quando criar abertura de conteudo"
    payload: "Comece com o resultado, esconda o metodo. O leitor precisa clicar para fechar o gap."
    effect: "Aumenta CTR e engagement de abertura"
    intensity: 8
  metadata:
    confidence: 0.8
    source_extraction: "EXT-20260128-001"
    shelf_life: 180  # dias ate revisao
```

---

## ARQUITETURA ATUAL (Nao Tocar)

### Sistema: v3.3.0

| Componente | Quantidade |
|-----------|-----------|
| Squads | 6 (Alpha, Omega, Sigma, Phoenix, Delta, Zeta) |
| Agents | 34 (19 core + 15 Squad Zeta) |
| Commands | 43 |
| Gates | 18 (G0-G3, GN0-GN2, GML0-GML1, GE0-GE1, GD0-GD2, DM-G0 a DM-G3) |
| Handoffs | 18 protocols |
| Contracts | 12 (em 00-system/contracts/) |
| Templates | 15 |
| Knowledge files | 12 |
| Pipeline | P0 -> G0 -> P1 -> G1 -> P2(parallel) -> G2 -> P3 -> P4 -> G3 -> P5 -> POST-HOOKS |

### Zonas Intocaveis
```yaml
no_touch:
  - "Todos os 12 contracts em 00-system/contracts/"
  - "Pipeline P0-P5 do extraction"
  - "18 handoffs em handoff-protocol.yaml"
  - "18 gates em gate-definitions.yaml"
  - "Folders 20-25 (artifacts existentes)"
  - "Todos knowledge files em 00-system/knowledge/core/"
  - "Templates em 70-templates/"
  - "Agent files existentes (34 agents)"
```

---

## O QUE CRIAR (100% Aditivo)

### Squad Gamma: Output Engine

```yaml
squad_gamma:
  name: "Output Engine Squad"
  commander: "pill-forge"
  agents:
    - pill-forge         # INS+FWK -> Pills (COMMANDER)
    - skill-smith        # MTH+PAT -> Skills
    - asteroid-belt      # CTI -> Asteroids
    - context-matcher    # Match contexto -> assets
    - distributor        # Envia para sistemas externos
  total: 5
```

### Agent Specs (cada um 800+ lines, 7-layer)

**pill-forge (Commander)**
- L1: Knowledge de INS/FWK schemas, pill schema, regras de transformacao
- L2: Pattern recognition para pills, deteccao de conflitos entre pills
- L3: Read artifacts, transformar para pill format, validar contra schema, Write
- L4: Alquimista - transforma minerio bruto em capsulas de ouro
- L5: Batch mode (pos-extracao) vs Manual mode (on-demand)
- L6: Biases: over-granularity, pill inflation, false universality
- L7: Recebe de refinery-maestro (HO-rm-pf), passa para context-matcher/distributor

**skill-smith**
- L1: Knowledge de MTH/PAT schemas, skill schema
- L3: Transformar metodologias em scripts executaveis
- L4: Ferreiro - forja ferramentas funcionais
- L6: Biases: over-engineering steps, missing preconditions

**asteroid-belt**
- L1: Knowledge de CTI schema, asteroid schema
- L3: Comprimir CTI em micro-impactos
- L4: Artilheiro - preciso, impactante, minimo
- L6: Biases: over-compression, loss of nuance

**context-matcher**
- L1: Target registry, matching rules
- L3: Match pills/skills/asteroids para sistemas-alvo
- L4: Bibliotecario - sabe onde tudo pertence
- L6: Biases: over-matching, sending irrelevant pills

**distributor**
- L1: Distribution protocols, target formats
- L3: Enviar pacotes, confirmar entrega, logar
- L4: Mensageiro - entrega confiavel com confirmacao
- L6: Biases: skipping confirmation, silent failures

### 5 Contracts (seguir formato de contract-knowledge-weaver.md)

```
00-system/contracts/
  contract-pill-forge.md
  contract-skill-smith.md
  contract-asteroid-belt.md
  contract-context-matcher.md
  contract-distributor.md
```

Cada contract: Identity, Input Schema, Output Schema, Quality Commitments, Failure Modes, Handoff Protocol, Success Criteria.

### 3 Novos Handoffs (adicionar a handoff-protocol.yaml)

```yaml
packaging_pipeline:
  - id: "HO-rm-pf"
    from: "refinery-maestro"
    to: "pill-forge"
    phase: "P5 -> P6"
    payload:
      extraction_id: required
      artifacts_created: "array of artifact IDs by type"
      packaging_mode: "auto | manual | suggest"
    condition: "packaging enabled in config AND packageable artifacts exist"

  - id: "HO-pf-dist"
    from: "pill-forge"
    to: "distributor"
    phase: "P6 -> P7"
    payload:
      pills_created: "array of PILL IDs"
      skills_created: "array of SKILL IDs"
      asteroids_created: "array of AST IDs"
      quality_stamp: "GP1 gate results"

  - id: "HO-dist-lc"
    from: "distributor"
    to: "log-chronicler"
    phase: "P7 -> LOG"
    payload:
      distribution_report: "summary object"
      targets_served: "array of target IDs"
      delivery_confirmations: "array of confirmations"
```

### 3 Novos Gates (adicionar a gate-definitions.yaml)

```yaml
GP0_PACKAGING_VALIDATION:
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
    next: "P6-PACKAGE"
  on_ask:
    tool: "AskUserQuestion"
    question: "Nenhum artifact packageavel encontrado. Criar pills manualmente?"
    options:
      - label: "Selecionar artifacts manualmente"
        action: "MODIFY"
      - label: "Pular packaging"
        action: "SKIP"
  on_fail:
    action: "SKIP"
    log: "GP0 SKIP: packaging desabilitado"

GP1_PACKAGE_QUALITY:
  id: "GP1"
  name: "Package Quality Gate"
  phase_transition: "P6 -> P7"
  question: "Pills/Skills/Asteroids com qualidade suficiente?"
  condition:
    metric: "all_packages_valid"
    operator: "=="
    threshold: true
  evaluation:
    auto_pass: "all packages pass schema validation"
    ask_user: "some packages have warnings"
    auto_fail: "critical schema violations"
  on_pass:
    action: "CONTINUE"
    log: "GP1 PASS: {count} packages validos"
    next: "P7-DISTRIBUTE"
  on_fail:
    action: "FIX_AND_CONTINUE"
    log: "GP1 PARTIAL: fixing schema issues"

GX0_DISTRIBUTION_TARGET:
  id: "GX0"
  name: "Distribution Target Validation"
  phase_transition: "P7 -> DELIVER"
  question: "Targets de distribuicao validos?"
  condition:
    metric: "targets_reachable"
    operator: "=="
    threshold: true
  evaluation:
    auto_pass: "all targets in registry and reachable"
    ask_user: "some targets unreachable"
    auto_fail: "no targets configured"
  on_pass:
    action: "CONTINUE"
    log: "GX0 PASS: distributing to {count} targets"
  on_fail:
    action: "SKIP"
    log: "GX0 SKIP: no distribution targets"
    message: "Packages criados mas nao distribuidos (sem targets)"
```

### Pipeline Extension

```
ATUAL (preservado):
P0 -> G0 -> P1 -> G1 -> P2(parallel) -> G2 -> P3 -> P4 -> G3 -> P5 -> POST-HOOKS
                                                                    |
NOVO (aditivo, opt-in):                                             v
                                                         [GP0: Has assets?]
                                                                    |
                                                                    v
                                                    [P6: PACKAGE (parallel)]
                                                     pill-forge | skill-smith
                                                     asteroid-belt
                                                                    |
                                                                    v
                                                         [GP1: Quality OK?]
                                                                    |
                                                                    v
                                                    [P7: DISTRIBUTE]
                                                     context-matcher -> distributor
                                                                    |
                                                                    v
                                                         [GX0: Delivered?]
                                                                    |
                                                                    v
                                                              LOG + STATE
```

### Novas Pastas

```
30-pills/           # PILL-*.yaml (subdirs por dominio)
  _registry.yaml    # Index de todas as pills
  copywriting/
  marketing/
  productivity/

31-skills/           # SKILL-*.yaml
  _registry.yaml

32-asteroids/        # AST-*.yaml
  _registry.yaml

33-distributions/    # Distribution logs
  _log.yaml
```

### Novos Knowledge Files

```
00-system/schemas/
  knowledge-pill.schema.yaml     # JA EXISTE (300 lines)
  knowledge-skill.schema.yaml    # CRIAR
  knowledge-asteroid.schema.yaml # CRIAR

00-system/knowledge/packaging/
  packaging-rules.yaml           # Regras de transformacao artifact -> pill/skill/asteroid

00-system/knowledge/distribution/
  target-registry.yaml           # Registry de sistemas-alvo
  matching-rules.yaml            # Regras de match contexto -> assets
```

### Config Extension (adicionar a config.yaml)

```yaml
packaging:
  enabled: true
  default_mode: "suggest"  # auto | manual | suggest
  auto_package_on_extract: false  # opt-in
  formats:
    pills:
      enabled: true
      source_types: ["INS-*", "FWK-*"]
      output_dir: "30-pills/"
    skills:
      enabled: true
      source_types: ["MTH-*", "PAT-*"]
      output_dir: "31-skills/"
    asteroids:
      enabled: true
      source_types: ["CTI-*"]
      output_dir: "32-asteroids/"
  distribution:
    enabled: false  # Desabilitado ate configurar targets
    targets: []
```

### STATE.yaml Updates (aditivo)

```yaml
# Adicionar modulo:
packaging:
  status: "ACTIVE"
  squad: "Gamma"
  agents: 5
  commands: 3
  pipeline: "P6->GP0->GP1->P7->GX0"

# Adicionar squad:
gamma:
  name: "Output Engine Squad"
  commander: "pill-forge"
  agents: [pill-forge, skill-smith, asteroid-belt, context-matcher, distributor]
  total: 5

# Atualizar totais:
agents.total: 39       # 34 + 5
quality_gates.total: 21 # 18 + 3
version: "3.4.0"
```

---

## EXECUCAO: 4 EPICs

### EPIC-1: Foundation & Schemas (P0)
```
STORY-1.1: Criar folder structure
  TASK-1.1.1: Criar 30-pills/ com _registry.yaml e subdirs
  TASK-1.1.2: Criar 31-skills/ com _registry.yaml
  TASK-1.1.3: Criar 32-asteroids/ com _registry.yaml
  TASK-1.1.4: Criar 33-distributions/ com _log.yaml

STORY-1.2: Criar/validar schemas
  TASK-1.2.1: Validar knowledge-pill.schema.yaml existente
  TASK-1.2.2: Criar knowledge-skill.schema.yaml (modelar do pill)
  TASK-1.2.3: Criar knowledge-asteroid.schema.yaml (modelar do pill)

STORY-1.3: Criar knowledge files
  TASK-1.3.1: Criar packaging-rules.yaml
  TASK-1.3.2: Criar target-registry.yaml
  TASK-1.3.3: Criar matching-rules.yaml
```

### EPIC-2: Squad Gamma Agents (P0)
```
STORY-2.1: pill-forge (Commander)
  TASK-2.1.1: Design agent spec
  TASK-2.1.2: Implement 7-layer agent (800+ lines)
  TASK-2.1.3: Validate contra SC_AGT_001

STORY-2.2: skill-smith
  TASK-2.2.1: Design + Implement (800+ lines)
  TASK-2.2.2: Validate

STORY-2.3: asteroid-belt
  TASK-2.3.1: Design + Implement (800+ lines)
  TASK-2.3.2: Validate

STORY-2.4: context-matcher
  TASK-2.4.1: Design + Implement (800+ lines)
  TASK-2.4.2: Validate

STORY-2.5: distributor
  TASK-2.5.1: Design + Implement (800+ lines)
  TASK-2.5.2: Validate
```

### EPIC-3: Contracts, Handoffs & Gates (P1)
```
STORY-3.1: Criar 5 contracts
  TASK-3.1.1: contract-pill-forge.md
  TASK-3.1.2: contract-skill-smith.md
  TASK-3.1.3: contract-asteroid-belt.md
  TASK-3.1.4: contract-context-matcher.md
  TASK-3.1.5: contract-distributor.md

STORY-3.2: Adicionar handoffs
  TASK-3.2.1: Adicionar HO-rm-pf, HO-pf-dist, HO-dist-lc a handoff-protocol.yaml

STORY-3.3: Adicionar gates
  TASK-3.3.1: Adicionar GP0, GP1, GX0 a gate-definitions.yaml
```

### EPIC-4: Integracao & Validacao (P2)
```
STORY-4.1: Atualizar documentacao
  TASK-4.1.1: STATE.yaml (aditivo)
  TASK-4.1.2: CLAUDE.md (aditivo)
  TASK-4.1.3: agents/_index.md (adicionar Squad Gamma)
  TASK-4.1.4: config.yaml (adicionar packaging section)

STORY-4.2: Validacao
  TASK-4.2.1: *validate-squad gamma
  TASK-4.2.2: Testar /refine sem packaging (opt-in preservado)
  TASK-4.2.3: Testar criacao manual de pill de INS existente
```

---

## PARALELIZACAO

```
EPIC-1 (Foundation):
  Batch paralelo via Task tool:
  [TASK-1.1.1 | TASK-1.1.2 | TASK-1.1.3 | TASK-1.1.4]  # 4 folders
  [TASK-1.2.2 | TASK-1.2.3]                               # 2 schemas
  [TASK-1.3.1 | TASK-1.3.2 | TASK-1.3.3]                  # 3 knowledge

EPIC-2 (Agents):
  Batch 1: [pill-forge | skill-smith]      # 2 agents paralelo
  Batch 2: [asteroid-belt | context-matcher] # 2 agents paralelo
  Batch 3: [distributor]                     # 1 agent
  Validacao: [validate all 5]                # paralelo

EPIC-3 (Contracts):
  Batch paralelo: [5 contracts]
  Sequential: handoffs e gates (dependem de agents)

EPIC-4 (Integration):
  Sequential: STATE -> CLAUDE.md -> _index -> config
  Final: *validate-squad gamma
```

---

## REFERENCIA DE FORMATO

### PRD Format (seguir PRD-007 exatamente)
**Arquivo:** `70-evolution/prds/PRD-007-squad-architecture-evolution.md`
- Frontmatter com status, author, date, priority, type
- Executive Summary
- Problem Statement (current_state vs target_state em yaml)
- Project Hierarchy (visual tree com EPICs/Stories/Tasks)
- Cada EPIC com overview yaml + Stories + Tasks detalhadas
- Execution Plan com fases e checkpoints
- Success Metrics (before/after yaml)
- Risk Mitigation
- Appendix com task checklist

### Contract Format (seguir contract-knowledge-weaver.md)
**Arquivo:** `00-system/contracts/contract-knowledge-weaver.md`
- Frontmatter: type contract, agent, version, tags
- Identity, Input Schema, Output Schema
- Quality Commitments, Failure Modes
- Handoff Protocol (receives_from, passes_to)

### Gate Format (seguir gate-definitions.yaml)
**Arquivo:** `00-system/knowledge/core/gate-definitions.yaml`
- id, name, phase_transition, question
- condition (metric, operator, threshold)
- evaluation (auto_pass, ask_user, auto_fail)
- on_pass, on_ask, on_fail

### Agent Format (seguir SC_AGT_001)
- 800+ lines minimo
- 7 layers completas (L1-L7)
- 5+ core principles
- 3+ output examples
- voice_dna com sentence_starters, metaphors, vocabulary
- anti_patterns com 5+ never_do

---

## ROLLBACK PLAN

```yaml
rollback:
  strategy: "Delete all new files, revert additions to existing files"
  steps:
    - "rm -rf 30-pills/ 31-skills/ 32-asteroids/ 33-distributions/"
    - "rm agents/pill-forge.md agents/skill-smith.md agents/asteroid-belt.md agents/context-matcher.md agents/distributor.md"
    - "rm 00-system/contracts/contract-pill-forge.md (e os outros 4)"
    - "rm 00-system/schemas/knowledge-skill.schema.yaml"
    - "rm 00-system/schemas/knowledge-asteroid.schema.yaml"
    - "rm -rf 00-system/knowledge/packaging/ 00-system/knowledge/distribution/"
    - "Revert additions em STATE.yaml, CLAUDE.md, agents/_index.md, config.yaml"
  preserved:
    - "Todos artifacts existentes (20-25/)"
    - "Pipeline P0-P5 intacto"
    - "Todos 34 agents existentes"
    - "Todos 12 contracts existentes"
    - "knowledge-pill.schema.yaml (pre-existente)"
```

---

## SUCCESS CRITERIA

| Metrica | Antes | Depois |
|---------|-------|--------|
| Export formats | 0 | 3 (Pills, Skills, Asteroids) |
| Squads | 6 | 7 (+Gamma) |
| Agents | 34 | 39 (+5) |
| Gates | 18 | 21 (+3) |
| Handoffs | 18 | 21 (+3) |
| Contracts | 12 | 17 (+5) |
| Pipeline phases | P0-P5 | P0-P7 |
| Packaging | Nao existe | Opt-in, 3 formatos |
| Version | 3.3.0 | 3.4.0 |

---

*Handoff criado: 2026-02-03T21:30:00Z*
*Sistema: AURUM v3.3.0*
*Proximo: PRD-008 Planning & Execution via Squad Creator*
*Sessao limpa: usar activation prompt acima*
