---
id: STPL-CONTEXT-ROTATION-001
type: structural-template
title: "Context Rotation Cycle Pattern"
extracted_from:
  - FWK-20260203-003
  - MTH-20260203-006
  - INS-20260203-010
  - ANAT-20260203-004
use_cases:
  - Long-running AI agent sessions
  - Autonomous development
  - Quality-sensitive workflows
  - Multi-iteration projects
complexity: 2
tags:
  - "#template"
  - "#context-rotation"
  - "#quality-management"
---

# Template: Context Rotation Cycle Pattern

## Quando Usar

Use este template quando:
- Sessoes de AI excedem 30 minutos
- Qualidade comeca a degradar
- Trabalhando em tarefas que requerem multiplas iteracoes
- Agentes autonomos precisam manter qualidade consistente

## Estrutura Base

```
┌─────────────────────────────────────────────────────────────┐
│                  CONTEXT ROTATION CYCLE                     │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│    ┌──────────────────┐                                    │
│    │  FRESH CONTEXT   │ ◄─────────────────────────┐        │
│    │     (0-60%)      │                           │        │
│    └────────┬─────────┘                           │        │
│             │                                     │        │
│             │ Work freely                         │        │
│             v                                     │        │
│    ┌──────────────────┐                           │        │
│    │  WARNING ZONE    │                           │        │
│    │    (60-80%)      │                           │        │
│    └────────┬─────────┘                           │        │
│             │                                     │        │
│             │ Prepare to rotate                   │        │
│             v                                     │        │
│    ┌──────────────────┐                           │        │
│    │  FORCE ROTATE    │                           │        │
│    │     (>80%)       │                           │        │
│    └────────┬─────────┘                           │        │
│             │                                     │        │
│             │ Persist state                       │        │
│             v                                     │        │
│    ┌──────────────────┐                           │        │
│    │  SPAWN NEW       │ ──────────────────────────┘        │
│    │    AGENT         │                                    │
│    └──────────────────┘                                    │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## Slots Parametrizaveis

### Thresholds
| Threshold | Default | Adjust When |
|-----------|---------|-------------|
| Warning | 60% | Lower for quality-critical tasks |
| Force | 80% | Lower if experiencing degradation |
| Peak Zone | 0-30% | Optimal for complex reasoning |

### Persistence Files
```
{project}/.state/
├── progress.txt      # Append-only learnings
├── guardrails.md     # Lessons learned (survives rotations)
├── current-task.md   # What was being worked on
└── checkpoint.json   # Machine-readable state
```

### Progress.txt Format
```
---
Rotation {N} - {TIMESTAMP}
---
Completed:
- {TASK_1}
- {TASK_2}

Learned:
- {LESSON_1}
- {LESSON_2}

Next:
- {NEXT_TASK}
---
```

### Guardrails.md Format
```markdown
# Guardrails

## Do Not
- {LEARNED_ANTIPATTERN_1}
- {LEARNED_ANTIPATTERN_2}

## Always
- {LEARNED_PATTERN_1}
- {LEARNED_PATTERN_2}

## Preferences
- {PREFERENCE_1}
- {PREFERENCE_2}
```

## Regras de Composicao

### Warning Zone Actions
1. Complete current atomic task
2. Save progress to files
3. Commit any changes to git
4. Log learnings to progress.txt
5. Display rotation warning to user

### Force Rotation Actions
1. Immediately save state
2. Document incomplete work
3. Create checkpoint
4. Spawn new agent
5. Load state in new agent

### New Agent Setup
1. Load guardrails.md first
2. Read progress.txt
3. Load current-task.md
4. Continue from checkpoint

## Validacao

### Checklist Obrigatorio
- [ ] Thresholds are defined
- [ ] Persistence files are writable
- [ ] Git is configured for commits
- [ ] New agent can read state files

### Checklist de Qualidade
- [ ] Guardrails are being updated
- [ ] Progress.txt captures useful learnings
- [ ] Rotations happen before degradation
- [ ] Quality is consistent across rotations

## Exemplo de Implementacao

### Bash Loop (Ralph Style)
```bash
#!/bin/bash
# Simple rotation loop

while :; do
    # Run agent with context monitoring
    claude-code --context-limit 80% \
                --on-warning "save_progress" \
                --on-limit "rotate" \
                < PROMPT.md

    # If agent requested rotation, continue
    if [ $? -eq 100 ]; then
        echo "Rotation requested, continuing..."
        continue
    fi

    # If task complete, exit
    break
done
```

### AURUM Integration
```yaml
# Proposed AURUM session config

session:
  context_rotation:
    enabled: true
    thresholds:
      warning: 60%
      force: 80%

    persistence:
      state_file: STATE.yaml
      log_file: 40-meta/extraction-log.md
      guardrails: 00-system/knowledge/extraction-guardrails.md

    on_warning:
      - log_context_usage
      - suggest_batch_complete
      - display_health_dashboard

    on_force:
      - complete_current_artifact
      - update_state_yaml
      - commit_progress
      - suggest_new_session
```

## Anti-Patterns

- **Ignore warnings**: Continuar apos 60% leva a degradacao
- **No persistence**: Perder progresso em cada rotacao
- **Huge tasks**: Tasks que nao cabem em uma rotacao
- **No guardrails**: Repetir erros em cada nova sessao
- **Manual only**: Nao automatizar deteccao de threshold

## Metricas de Sucesso

| Metrica | Target | Measure |
|---------|--------|---------|
| Quality consistency | < 5% variance | Compare output quality across rotations |
| Rotation efficiency | < 1 min | Time from force to new agent ready |
| Learning capture | > 90% | Useful learnings persisted |
| Repeat errors | 0 | Errors not repeated after documented |

## Conexoes

- Derivado de: [[ANAT-20260203-004]]
- Resolve: [[INS-20260203-009]] (Context Rot)
- Implementa: [[INS-20260203-010]] (Context as Disposable)
- Usado em: [[MTH-20260203-006]] (Ralph Loop)

---
*Template Estrutural STPL-CONTEXT-ROTATION-001*
*Derivado de anatomia ANAT-20260203-004*
