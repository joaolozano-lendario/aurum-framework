# PRD-003: Live System Roadmap

> De documentação rica para execução consistente

---

## Fase 1: Commands Imperativos (Imediato)

### Objetivo
Transformar slash commands de "descrições" para "instruções executáveis"

### Ações

1. **Padrão LIVE para comandos críticos**
   - Criar versões LIVE de: refine, extract, normalize, reflect
   - Formato: instruções diretas ao Claude sobre quais tools usar

2. **Agent Loader Pattern**
   ```markdown
   ## AGENT ACTIVATION

   EXECUTE these steps in order:
   1. Read: agents/{agent-name}.md
   2. ADOPT the persona, principles, and cognitive patterns
   3. APPLY the agent's expertise to the task at hand
   ```
O uso real
3. **Mandatory State Updates**O uso real
   ```markdown
   ## MANDATORY: STATE UPDATE

   After completing this operation, you MUST:
   1. Read STATE.yaml
   2. Use Edit tool to update:
      - current.last_action
      - metrics.{relevant section}
   3. Verify with Read that update succeeded
   ```

### Comandos a Converter
- [ ] refine.md -> refine-LIVE.md
- [ ] normalize.md -> normalize-LIVE.md
- [ ] reflect.md -> reflect-LIVE.md
- [x] extract.md -> extract-LIVE.md (DONE)

---

## Fase 2: Orquestração Real (Curto Prazo)

### Objetivo
Usar Task tool para paralelismo e isolamento

### Ações

1. **P2 Parallel via Task**
   ```
   No refine-LIVE, Step 6 (P2):

   Use Task tool to launch 4 PARALLEL extractions:

   [Task 1: methodology-distiller]
   - subagent_type: "general-purpose"
   - prompt: [Load agents/methodology-distiller.md content]
            [Input to process]
            [Expected output format]

   [Task 2-4: similar pattern]

   WAIT for all 4 to complete.
   AGGREGATE outputs.
   ```

2. **Agent as System Prompt Pattern**
   - Each Task gets agent content embedded in prompt
   - Agent knowledge becomes Task context
   - Parallel execution preserves state isolation

3. **Result Aggregation**
   - Main process collects Task outputs
   - Validates completeness
   - Passes to next phase

---

## Fase 3: Automação (Médio Prazo)

### Objetivo
Reduzir dependência de execução manual perfeita

### Ações

1. **Hooks Configuration**
   ```json
   // .claude/hooks.json
   {
     "on_session_start": [
       "Run /AURUM:tasks:run-routine Session"
     ],
     "after_write": {
       "patterns": ["20-*/*.md", "21-*/*.md", "22-*/*.md", "23-*/*.md"],
       "action": "Quick normalize check"
     }
   }
   ```

   NOTA: Verificar se Claude Code suporta hooks.json

2. **Validation Checkpoints**
   - After Write: Glob confirms file exists
   - After Edit: Read confirms change applied
   - After Task: Validate output structure

3. **Recovery Protocols**
   - If STATE.yaml not updated: auto-update
   - If artifact orphaned: auto-connect or flag
   - If extraction fails: log + notify

---

## Arquitetura Alvo

```
USER INPUT
    │
    ▼
/AURUM:tasks:refine-LIVE
    │
    ├── Read: input
    │
    ├── Read: agents/source-decoder.md
    ├── EXECUTE: Normalize (Claude applies agent)
    │
    ├── AskUserQuestion: G0 (if needed)
    │
    ├── PARALLEL Task x4:            ◄── REAL PARALLELISM
    │     ├── Task[methodology-distiller] + agent content
    │     ├── Task[framework-crystallizer] + agent content
    │     ├── Task[insight-miner] + agent content
    │     └── Task[content-alchemist] + agent content
    │
    ├── AGGREGATE: Collect outputs
    │
    ├── Read: agents/knowledge-weaver.md
    ├── EXECUTE: Connect artifacts
    │
    ├── FOR EACH artifact:
    │     ├── Read: template
    │     ├── Write: {folder}/{ID}.md   ◄── REAL FILE
    │     └── Glob: verify exists
    │
    ├── Edit: STATE.yaml              ◄── REAL STATE UPDATE
    │
    └── OUTPUT: Summary
```

---

## Métricas de Sucesso

| Fase | Métrica | Alvo |
|------|---------|------|
| 1 | Commands LIVE criados | 4 |
| 1 | STATE updates consistentes | 100% |
| 2 | Parallel Task usage | P2 usa 4 Tasks |
| 2 | Agent loader usage | Todos comandos |
| 3 | Hooks configurados | 3+ |
| 3 | Auto-recovery | 90%+ |

---

## Verificação Rápida

Para testar se sistema está "vivo":

```
1. Run /AURUM:tasks:extract-LIVE
2. Verificar: Glob encontra novo arquivo?
3. Verificar: Read STATE.yaml mostra last_action atualizado?
4. Verificar: extraction-log.md tem nova entrada?

Se 3/3: LIVE ✅
Se <3: SIMULATED ❌
```

---

*PRD-003 | Live System Roadmap*
*"Execution, not documentation"*
