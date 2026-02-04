# AURUM LIVE ARCHITECTURE v3.0

> **Estado:** BLUEPRINT EXECUTÁVEL
> **Propósito:** Arquitetura state-of-the-art compatível com Claude Code
> **Princípio:** "Execute, don't describe"

---

## REALIDADE DO CLAUDE CODE

### O Que TEMOS Disponível

```yaml
tools_available:
  file_operations:
    - Read: "Ler qualquer arquivo"
    - Write: "Criar arquivos"
    - Edit: "Editar arquivos existentes"
    - Glob: "Buscar padrões de arquivos"
    - Grep: "Buscar conteúdo"

  orchestration:
    - Task: "Spawnar subagents com subagent_types pré-definidos"
    - TaskList/TaskCreate/TaskUpdate: "Gerenciar tarefas"

  interaction:
    - AskUserQuestion: "Perguntas estruturadas ao usuário"

  external:
    - Bash: "Comandos de terminal"
    - WebSearch/WebFetch: "Pesquisa web"

subagent_types_builtin:
  - "general-purpose": "Agente genérico - PODE receber qualquer prompt"
  - "Explore": "Exploração de codebase"
  - "Plan": "Planejamento de implementação"
  - "Bash": "Execução de comandos"
  - "code-master": "Implementação de código"
  - "architect": "Design de sistemas"
  - "researcher": "Pesquisa profunda"

nao_disponivel:
  - Custom subagent_types (não podemos criar "insight-miner" como tipo)
  - Hooks automáticos (não há trigger automático pós-operação)
  - MCP servers (não configurados)
  - Skills customizados (apenas slash commands)
```

### Como Fazer Agents Funcionarem

**Padrão: Agent-in-Prompt**

```
Task tool:
  subagent_type: "general-purpose"
  prompt: |
    # AGENT ACTIVATION: {agent-name}

    [CONTEÚDO COMPLETO DO ARQUIVO agents/{agent-name}.md]

    ---

    # TASK
    {descrição da tarefa}

    # INPUT
    {conteúdo a processar}

    # EXPECTED OUTPUT
    {formato esperado}
```

**Isso funciona porque:**
- O Task tool cria um processo isolado
- O prompt define o comportamento (o "agent")
- O subagent retorna resultado estruturado
- Múltiplos Tasks em paralelo = extração paralela real

---

## ARQUITETURA DE 3 CAMADAS

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CAMADA 1: ORQUESTRAÇÃO                         │
│                         (Slash Commands - LIVE mode)                        │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   /refine-LIVE  /extract-LIVE  /normalize-LIVE  /reflect-LIVE              │
│         │              │              │               │                     │
│         └──────────────┴──────────────┴───────────────┘                     │
│                                   │                                         │
│                                   ▼                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                              CAMADA 2: EXECUÇÃO                             │
│                       (Task tool + Agent-in-Prompt)                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   ┌───────────────────────────────────────────────────────────────────┐     │
│   │ Task(general-purpose, "agents/source-decoder.md" + input)         │     │
│   │ Task(general-purpose, "agents/methodology-distiller.md" + input)  │     │
│   │ Task(general-purpose, "agents/insight-miner.md" + input)          │     │
│   │ ... (paralelo quando apropriado)                                  │     │
│   └───────────────────────────────────────────────────────────────────┘     │
│                                   │                                         │
│                                   ▼                                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                              CAMADA 3: PERSISTÊNCIA                         │
│                    (Files + STATE.yaml + Logs)                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   STATE.yaml ◄───► 20-24/*.md ◄───► 40-meta/logs ◄───► 70-evolution/       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## PROTOCOLO DE EXECUÇÃO UNIVERSAL

### Cada Slash Command LIVE Segue Este Padrão

```markdown
## INÍCIO DE EXECUÇÃO

1. LER STATE.yaml
   - Verificar última ação
   - Checar operações pendentes
   - Obter próximo ID de sequência

2. INTERAÇÃO (se necessário)
   - AskUserQuestion para inputs
   - AskUserQuestion para gates

3. EXECUÇÃO
   - Para cada agent necessário:
     a. Read agents/{agent-name}.md
     b. Task(general-purpose, agent_content + task_prompt)
     c. Coletar output

4. PERSISTÊNCIA
   - Write: criar arquivos de output
   - Glob: verificar que arquivos existem
   - Edit: atualizar STATE.yaml
   - Edit: atualizar logs

5. VERIFICAÇÃO
   - Read STATE.yaml: confirmar update
   - Read log: confirmar entry
   - Report: mostrar resultado ao usuário
```

---

## PIPELINE DE EXTRAÇÃO EXECUTÁVEL

### /AURUM:tasks:refine-LIVE

```
FASE P0: INTAKE
────────────────────────────────────────────────────────────────────
AÇÃO:   Read agents/source-decoder.md
AÇÃO:   Task(general-purpose, source-decoder + input)
OUTPUT: { normalized_content, density_score, content_type }
GATE:   G0 - Se density < 5, AskUserQuestion("Processar mesmo assim?")

FASE P1: DECODE
────────────────────────────────────────────────────────────────────
AÇÃO:   Read agents/refinery-maestro.md
AÇÃO:   Analisar content e criar routing plan
OUTPUT: { extraction_id, lenses[], threshold, estimated_yield }
GATE:   G1 - AskUserQuestion("Aprovar plano de extração?")

FASE P2: EXTRACT (PARALELO)
────────────────────────────────────────────────────────────────────
AÇÃO:   Read agents/methodology-distiller.md
AÇÃO:   Read agents/framework-crystallizer.md
AÇÃO:   Read agents/insight-miner.md
AÇÃO:   Read agents/content-alchemist.md

AÇÃO:   4x Task(general-purpose, agent + content) EM PARALELO
        - Task 1: methodology extraction
        - Task 2: framework extraction
        - Task 3: insight extraction
        - Task 4: content extraction

AÇÃO:   Agregar todos os outputs
OUTPUT: { artifacts[], per_lens_metrics, total_yield }
GATE:   G2 - Se yield < threshold, AskUserQuestion("Aceitar parcial?")

FASE P3: SYNTHESIZE
────────────────────────────────────────────────────────────────────
AÇÃO:   Read agents/knowledge-weaver.md
AÇÃO:   Para cada artifact, identificar connections
AÇÃO:   Adicionar [[wiki links]] entre artifacts relacionados
OUTPUT: { connected_artifacts[], new_connections[] }

FASE P4: CRYSTALLIZE
────────────────────────────────────────────────────────────────────
AÇÃO:   Para cada artifact:
        - Read 70-templates/tpl-{type}.md
        - Preencher template
        - Write {folder}/{ID}.md
        - Glob: verificar arquivo existe
OUTPUT: { files_created[], validation_results }
GATE:   G3 - Se qualquer validação falhar, tentar auto-fix

FASE P5: DELIVER + STATE UPDATE
────────────────────────────────────────────────────────────────────
AÇÃO:   Edit STATE.yaml:
        - current.last_action = "refine: {EXT-id}"
        - metrics.extractions.total += 1
        - metrics.artifacts.total += {yield}
        - metrics.artifacts.by_type.{type} += {n}

AÇÃO:   Append to 40-meta/extraction-log.md

AÇÃO:   Present summary to user

VERIFICAÇÃO:
        - Read STATE.yaml: confirmar update
        - Read extraction-log.md: confirmar entry
        - Glob 20-24/*: confirmar arquivos criados
```

---

## 18 AGENTS: REFERÊNCIA RÁPIDA

### Quando Usar Cada Agent

| Agent | Quando Ativar | Input | Output |
|-------|---------------|-------|--------|
| source-decoder | Normalizar qualquer input | Raw text/file | normalized.md + density |
| methodology-distiller | Extrair processos | Normalized content | MTH-* artifacts |
| framework-crystallizer | Extrair modelos mentais | Normalized content | FWK-* artifacts |
| insight-miner | Extrair princípios | Normalized content | INS-* artifacts |
| content-alchemist | Derivar ideias de conteúdo | Normalized content | CTI-* artifacts |
| knowledge-weaver | Conectar artifacts | Raw artifacts | Connected artifacts |
| vault-engineer | Formatar para vault | Synthesized artifacts | Vault-ready files |
| normalizer | Validar vault | Vault scope | Health report |
| schema-enforcer | Validar frontmatter | Artifacts | Validation report |
| link-auditor | Checar links | Vault | Link report |
| pattern-harvester | Detectar padrões | Extraction history | PAT-* artifacts |
| system-reflector | Reflexão e learning | Operation data | EL-* logs |
| evolution-architect | Propor melhorias | Patterns + learnings | PRD-* |
| doc-architect | Planejar docs | Vault state | Doc plan |
| doc-auditor | Auditar docs | Documentation | Coverage report |
| doc-scribe | Escrever docs | Doc plan | Documentation files |
| log-chronicler | Logar operações | Operation data | Log entries |
| reflexion-engine | Double-loop learning | Reflections | Learning extractions |

### Formato de Ativação (Agent-in-Prompt)

```markdown
Para ativar qualquer agent:

1. Read agents/{agent-name}.md → agent_content
2. Task tool:
   subagent_type: "general-purpose"
   prompt: |
     # AGENT CONTEXT
     {agent_content}

     # YOUR TASK
     {specific task description}

     # INPUT TO PROCESS
     {the actual input}

     # REQUIRED OUTPUT FORMAT
     {expected structure}
```

---

## 6 WORKFLOWS PRINCIPAIS

### 1. EXTRACTION WORKFLOW

```
Trigger: /AURUM:tasks:refine-LIVE ou /AURUM:tasks:extract-LIVE
Pipeline: P0 → G0 → P1 → G1 → P2(parallel) → G2 → P3 → P4 → G3 → P5
Agents: source-decoder → refinery-maestro → 4 lenses → knowledge-weaver → vault-engineer
Output: Artifacts em 20-24/, STATE.yaml atualizado, extraction-log.md entry
```

### 2. NORMALIZATION WORKFLOW

```
Trigger: /AURUM:tasks:normalize-LIVE
Pipeline: N0 → GN0 → N1 → N2 → GN1 → N3 → GN2 → N4
Agents: normalizer → schema-enforcer → link-auditor
Output: Health report, fixed artifacts, STATE.yaml health section
```

### 3. META-LEARNING WORKFLOW

```
Trigger: /AURUM:tasks:reflect-LIVE
Pipeline: ML0 → GML0 → ML1 → ML2 → ML3 → GML1
Agents: system-reflector + pattern-harvester
Output: EL-* learning logs, PAT-* patterns
```

### 4. EVOLUTION WORKFLOW

```
Trigger: /AURUM:tasks:propose-evolution
Pipeline: E0 → E1 → GE0 → E2 → GE1
Agents: evolution-architect + system-reflector
Output: PRD-* em 70-evolution/prds/
```

### 5. DOCUMENTATION WORKFLOW

```
Trigger: /AURUM:tasks:generate-docs
Pipeline: D0 → GD0 → D1 → D2 → GD1 → D3 → GD2
Agents: doc-architect → doc-scribe → doc-auditor
Output: Docs em 90-docs/
```

### 6. ACADEMIA LENDARIA WORKFLOW

```
Trigger: /AURUM:tasks:al-refine-LIVE
Pipeline: AL-P0 → AL-G0(classify) → AL-P1 → AL-P2 → AL-P3 → AL-P4(TODO sync)
Agents: refinery-maestro (AL context) + templates
Output: AL/ artifacts, TODO.md atualizado
```

---

## HANDOFFS: ESTRUTURA EXECUTÁVEL

### Formato de Handoff

```yaml
# Logar em 40-meta/handoff-log.md após cada transição de fase
handoff:
  id: "HO-{from}-{to}-{YYYYMMDD}T{HHMMSS}"
  from_agent: "{agent_name}"
  to_agent: "{agent_name}"
  phase: "P{n} → P{n+1}"
  extraction_id: "{EXT-id}"

  payload:
    # Dados passados para próxima fase
    key: value

  gate:
    id: "G{n}"
    result: "PASS | FAIL | PARTIAL"
    reason: "{justificativa}"

  timestamp: "{ISO 8601}"
```

### Handoffs por Workflow

| Transition | ID Format | Payload |
|------------|-----------|---------|
| P0→P1 | HO-sd-rm-{ts} | normalized_content, density, type |
| P1→P2 | HO-rm-lenses-{ts} | routing_plan, lenses[], threshold |
| P2→P3 | HO-lenses-kw-{ts} | artifacts[], per_lens_metrics |
| P3→P4 | HO-kw-ve-{ts} | connected_artifacts[], connections[] |
| P4→P5 | HO-ve-deliver-{ts} | files_created[], validation |

---

## 14 QUALITY GATES

### Matriz de Gates

| Gate | Workflow | Pergunta | Critério | Se FAIL |
|------|----------|----------|----------|---------|
| G0 | Extraction | Input vale? | density >= 5 | AskUser |
| G1 | Extraction | Plano correto? | User aprova | Ajustar |
| G2 | Extraction | Qualidade OK? | yield >= threshold | Parcial |
| G3 | Extraction | Output válido? | Checks passam | Auto-fix |
| GN0 | Normalize | Scope válido? | Non-empty | Abort |
| GN1 | Normalize | Fixes OK? | Applied | Report |
| GN2 | Normalize | Report OK? | Score calc | Flag |
| GML0 | Meta-Learn | Dados suficientes? | >= 1 op | Abort |
| GML1 | Meta-Learn | Padrão válido? | 3+ obs | Insufficient |
| GE0 | Evolution | Factível? | Tech+Laws OK | Abort |
| GE1 | Evolution | PRD completo? | All sections | Iterate |
| GD0 | Docs | Scope válido? | Target exists | Abort |
| GD1 | Docs | Geração OK? | Files created | Report |
| GD2 | Docs | Qualidade OK? | Coverage >= 95% | Flag |

### Implementação de Gate

```markdown
Para cada gate, executar:

1. Avaliar critério
2. Se PASS: continuar
3. Se FAIL:
   - Se gate permite AskUser: AskUserQuestion com opções
   - Se gate é hard-fail: Abort com mensagem clara
   - Se gate permite auto-fix: tentar corrigir e re-avaliar
4. Logar resultado em handoff
```

---

## STATE.yaml: SINGLE SOURCE OF TRUTH

### Seções Atualizadas por Operação

| Operação | Seções Atualizadas |
|----------|-------------------|
| refine | current.*, metrics.extractions.*, metrics.artifacts.*, handoffs.* |
| extract | current.*, metrics.artifacts.* |
| normalize | current.*, vault.health.* |
| reflect | current.*, metrics.learnings.* |
| harvest-patterns | current.*, metrics.patterns.* |
| propose-evolution | current.*, metrics.prds.* |

### Formato de Update

```yaml
# Após TODA operação, usar Edit tool para atualizar:
current:
  last_session: "2026-01-28"
  last_action: "{command}: {details}"
  next_action: "{sugestão}"
  pending_operations: []

# Seção específica da operação
metrics:
  {seção}:
    total: +{n}
    # outros campos relevantes
```

---

## VERIFICAÇÃO: CHECKLIST PÓS-OPERAÇÃO

### Após Cada Operação, Verificar

```markdown
□ Arquivo(s) criado(s)?
  → Glob para confirmar existência

□ STATE.yaml atualizado?
  → Read STATE.yaml, verificar current.last_action

□ Log atualizado?
  → Read 40-meta/{relevant-log}.md, verificar entry

□ Handoff logado?
  → Read 40-meta/handoff-log.md, verificar entry

□ Usuário informado?
  → Apresentar summary com resultados
```

---

## PRÓXIMOS PASSOS PARA IMPLEMENTAÇÃO

### Fase 1: Converter Commands Críticos (Imediato)

1. **refine.md → refine-LIVE.md**
   - Modo imperativo
   - P2 com 4 Tasks paralelos
   - Verificação explícita

2. **normalize.md → normalize-LIVE.md**
   - Execução real de validações
   - Auto-fix implementado

3. **reflect.md → reflect-LIVE.md**
   - Data gathering explícito
   - Learning log creation real

### Fase 2: Templates Executáveis (Curto Prazo)

1. Criar SOP de ativação de agent
2. Criar SOP de handoff logging
3. Criar SOP de state update

### Fase 3: Automação (Médio Prazo)

1. Session routine automática
2. Post-extraction checks
3. Weekly digest generation

---

## PRINCÍPIOS DA ARQUITETURA LIVE

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         10 PRINCÍPIOS LIVE                                  │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  1. EXECUTE, DON'T DESCRIBE                                                 │
│     Commands ordenam ações, não descrevem processos                         │
│                                                                             │
│  2. VERIFY AFTER EVERY ACTION                                               │
│     Glob após Write, Read após Edit                                         │
│                                                                             │
│  3. STATE.YAML IS TRUTH                                                     │
│     Toda operação atualiza STATE                                            │
│                                                                             │
│  4. AGENTS VIA TASK TOOL                                                    │
│     Agent-in-Prompt pattern para ativação real                              │
│                                                                             │
│  5. PARALLEL WHEN POSSIBLE                                                  │
│     P2 usa 4 Tasks simultâneos                                              │
│                                                                             │
│  6. GATES ARE MANDATORY                                                     │
│     Nunca pular gates, mesmo em modo rápido                                 │
│                                                                             │
│  7. LOGS ARE AUDITABLE                                                      │
│     Toda decisão reconstruível via logs                                     │
│                                                                             │
│  8. HANDOFFS ARE EXPLICIT                                                   │
│     Estrutura formal entre fases                                            │
│                                                                             │
│  9. TEMPLATES ARE ENFORCED                                                  │
│     Output sempre via template                                              │
│                                                                             │
│  10. USER IS INFORMED                                                       │
│      Summary visual após cada operação                                      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

*AURUM LIVE ARCHITECTURE v3.0*
*"The system that executes, not just documents"*
*18 Agents | 6 Workflows | 14 Gates | 3 Layers*
