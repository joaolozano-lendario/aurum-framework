# PRD-002: Live Architecture - Claude Code Native

> **Status:** PROPOSED
> **Problem:** Sistema é documentação rica mas execução simulada

---

## Gap Analysis

### Atual (Simulado)
```
/refine -> Claude lê markdown -> Claude interpreta -> Claude finge executar
```

### Desejado (Vivo)
```
/refine -> Task spawns agents -> Agents processam em paralelo -> Files criados -> STATE atualizado
```

---

## 5 Gaps Críticos

### GAP 1: Agents Não São Subagents Reais

**Problema:** Os arquivos agents/*.md são documentação, não subagent_types executáveis.

**Realidade Claude Code:** O Task tool tem subagent_types pré-definidos (Explore, Plan, Bash, general-purpose, etc.). NÃO suporta custom agents arbitrários.

**Workaround Viável:**
1. Usar Task tool com subagent_type="general-purpose"
2. Passar o CONTEÚDO do agent file como parte do prompt
3. O agent é "ativado" via contexto, não via tipo

Exemplo de chamada REAL:
```
Task tool:
  subagent_type: "general-purpose"
  prompt: |
    AGENT CONTEXT: [conteúdo de agents/insight-miner.md]

    TASK: Extract insights from this content:
    [input content]

    OUTPUT: Return structured YAML with extracted insights.
```

### GAP 2: Orquestração Paralela Não Implementada

**Problema:** P2 descreve "4 lenses em paralelo" mas é apenas texto.

**Solução:** O comando /refine precisa EXECUTAR 4 Task calls paralelos:

```yaml
# Pseudo-código do que o refine.md deveria FAZER:
p2_extract:
  parallel_tasks:
    - Task(subagent_type="general-purpose", prompt="[methodology-distiller agent] + [input]")
    - Task(subagent_type="general-purpose", prompt="[framework-crystallizer agent] + [input]")
    - Task(subagent_type="general-purpose", prompt="[insight-miner agent] + [input]")
    - Task(subagent_type="general-purpose", prompt="[content-alchemist agent] + [input]")

  aggregation:
    - Collect all 4 outputs
    - Merge artifacts
    - Pass to knowledge-weaver
```

### GAP 3: Outputs Não São Reais

**Problema:** Quando descrevo "criar MTH-20260128-001.md", não uso Write tool.

**Solução:** Cada artifact extraído deve ser ESCRITO com Write tool:

```yaml
# Após extração, para cada artifact:
vault_engineer_action:
  - Read template (70-templates/tpl-methodology.md)
  - Fill template with artifact data
  - Write file to correct folder (20-methodologies/MTH-{id}.md)
  - Verify file exists with Glob
```

### GAP 4: STATE.yaml Não É Atualizado

**Problema:** P5 descreve atualizar STATE.yaml mas ninguém usa Edit tool.

**Solução:** Cada operação completa DEVE terminar com:

```yaml
p5_state_update:
  - Read STATE.yaml
  - Edit: metrics.extractions.total += 1
  - Edit: metrics.artifacts.total += {yield}
  - Edit: current.last_action = "refine: {EXT-id}"
  - Edit: handoffs.last_handoff = "HO-{id}"
```

### GAP 5: Hooks Não Existem

**Problema:** "POST-EXTRACTION Hook" é ficção.

**Realidade Claude Code:** Hooks são possíveis via .claude/hooks.json mas não estão configurados.

**Solução:**
```json
// .claude/hooks.json
{
  "post_tool_use": [
    {
      "trigger": "after Write to 20-*/ or 21-*/ or 22-*/ or 23-*/",
      "action": "run /AURUM:tasks:normalize --quick"
    }
  ]
}
```

---

## Proposta de Implementação

### Fase 1: Commands Executáveis

Transformar slash commands de "instruções" em "ações":

ANTES (refine.md):
```markdown
## Step 6: P2 - EXTRACT

Use Task tool to launch 4 parallel extractions...
```

DEPOIS (refine.md):
```markdown
## Step 6: P2 - EXTRACT

EXECUTE: Launch 4 parallel Task calls with the following structure:
- Read agents/methodology-distiller.md
- Read agents/framework-crystallizer.md
- Read agents/insight-miner.md
- Read agents/content-alchemist.md
- Call Task 4x in parallel, each with agent content + input

DO NOT describe. DO execute.
```

### Fase 2: Agent Loader Pattern

Criar um padrão para "carregar" agents antes de executar:

```markdown
## Agent Activation Protocol

1. LOAD: Read agents/{agent-name}.md into context
2. EMBODY: Adopt the persona, style, and principles
3. EXECUTE: Apply the agent's expertise to the task
4. OUTPUT: Return structured data per agent's output format
```

### Fase 3: State Management Real

Toda operação termina com state update:

```markdown
## Mandatory State Update

After EVERY operation:
1. Read STATE.yaml
2. Update relevant sections using Edit tool
3. Log to appropriate log file (extraction-log.md, handoff-log.md)
4. Present summary to user
```

---

## Arquitetura Alvo

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                        LIVE AURUM ARCHITECTURE                              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   USER                                                                      │
│     │                                                                       │
│     ▼                                                                       │
│   /AURUM:tasks:refine                                                       │
│     │                                                                       │
│     ├── Read: input content                                                 │
│     │                                                                       │
│     ├── Read: agents/source-decoder.md                                      │
│     ├── EXECUTE: Normalize (returns density, type)                          │
│     │                                                                       │
│     ├── AskUserQuestion: G0 gate (if density < 5)                           │
│     │                                                                       │
│     ├── Read: agents/refinery-maestro.md                                    │
│     ├── EXECUTE: Route (returns lens plan)                                  │
│     │                                                                       │
│     ├── AskUserQuestion: G1 gate (approve plan)                             │
│     │                                                                       │
│     ├── PARALLEL Task x4:                                                   │
│     │     ├── Task: methodology-distiller                                   │
│     │     ├── Task: framework-crystallizer                                  │
│     │     ├── Task: insight-miner                                           │
│     │     └── Task: content-alchemist                                       │
│     │                                                                       │
│     ├── AGGREGATE: Collect all outputs                                      │
│     │                                                                       │
│     ├── Read: agents/knowledge-weaver.md                                    │
│     ├── EXECUTE: Create connections                                         │
│     │                                                                       │
│     ├── FOR EACH artifact:                                                  │
│     │     ├── Read: template                                                │
│     │     └── Write: 2X-folder/{ID}.md                                      │
│     │                                                                       │
│     ├── Edit: STATE.yaml (update metrics)                                   │
│     │                                                                       │
│     └── OUTPUT: Summary to user                                             │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Próximos Passos

1. **Reescrever /refine** - De instruções para ações reais
2. **Criar loader pattern** - Como ativar agents via Read + contexto
3. **Implementar state updates** - Edit STATE.yaml em cada operação
4. **Testar pipeline end-to-end** - Com input real, outputs reais

---

## Critério de Sucesso

| Critério | Verificação |
|----------|-------------|
| Parallel extraction | 4 Task calls simultâneos |
| Real file output | Glob encontra novos arquivos |
| State updated | STATE.yaml reflete operação |
| Logs written | extraction-log.md tem entry |

---

*PRD-002 | Live Architecture*
*"Stop describing. Start executing."*
