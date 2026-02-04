---
id: STPL-FILE-BASED-MEMORY-001
type: structural-template
title: "File-Based External Memory System"
extracted_from:
  - FWK-20260203-006
  - MTH-20260203-005
  - ANAT-20260203-001
use_cases:
  - AI agent projects
  - Long-running development
  - Context-sensitive workflows
  - Knowledge management systems
complexity: 3
tags:
  - "#template"
  - "#file-based-memory"
  - "#context-engineering"
---

# Template: File-Based External Memory System

## Quando Usar

Use este template quando:
- Agentes AI precisam trabalhar em projetos que excedem uma sessao
- Informacao critica nao pode ser perdida entre sessoes
- Qualidade degrada com contexto cheio (context rot)
- Progresso precisa ser verificavel e auditavel

## Estrutura Base

```
{project-root}/
├── VISION.md           # Always loaded - purpose and non-goals
├── SCOPE.md            # Boundaries - what's in/out
├── PROGRESS.md         # Current position - checkpoints
├── STATE.md            # Session memory - decisions, blockers
│
├── knowledge/          # Domain information
│   └── {topic}.md      # Loaded when relevant
│
└── work/               # Work containers
    └── {phase}/        # Isolated by phase
        ├── CONTEXT.md  # Locked decisions
        ├── PLAN.md     # Current tasks
        └── SUMMARY.md  # Results
```

## Slots Parametrizaveis

### VISION.md
```markdown
# {PROJECT_NAME}

## Purpose
{ONE_PARAGRAPH_DESCRIBING_WHY}

## Goals
- {GOAL_1}
- {GOAL_2}
- {GOAL_3}

## Non-Goals (explicitly out of scope)
- {NON_GOAL_1}
- {NON_GOAL_2}

## Success Criteria
{MEASURABLE_DEFINITION_OF_DONE}
```

### SCOPE.md
```markdown
# Scope Definition

## Included
- {SCOPE_ITEM_1}
- {SCOPE_ITEM_2}

## Excluded
- {EXCLUDED_1}: {WHY}
- {EXCLUDED_2}: {WHY}

## Constraints
- {CONSTRAINT_1}
- {CONSTRAINT_2}
```

### STATE.md
```markdown
# Session State

## Current Position
Phase: {N}
Task: {CURRENT_TASK}
Status: {IN_PROGRESS|BLOCKED|COMPLETE}

## Decisions Made
- {DATE}: {DECISION} - {RATIONALE}

## Blockers
- [ ] {BLOCKER_1}

## Next Actions
1. {NEXT_1}
2. {NEXT_2}
```

## Regras de Composicao

### Loading Rules
| File | When to Load |
|------|--------------|
| VISION.md | Always (every session) |
| SCOPE.md | Start of session |
| STATE.md | Start and end of session |
| knowledge/*.md | When topic is relevant |
| work/{phase}/*.md | When working on that phase |

### Update Rules
| Event | Files to Update |
|-------|-----------------|
| Decision made | STATE.md |
| Task completed | SUMMARY.md, PROGRESS.md |
| Phase finished | STATE.md, PROGRESS.md |
| Session end | STATE.md |

### Naming Convention
```
Phases:    01, 02, 03...
Tasks:     01-1, 01-2, 01-3...
Knowledge: lowercase-with-dashes.md
```

## Validacao

### Checklist Obrigatorio
- [ ] VISION.md exists and is non-empty
- [ ] STATE.md has current position
- [ ] All phases have work/ folder
- [ ] No orphan files outside structure

### Checklist de Qualidade
- [ ] VISION.md is one-page readable
- [ ] STATE.md was updated this session
- [ ] PROGRESS.md reflects reality
- [ ] knowledge/ has relevant topics

## Exemplo de Uso

### Para Projeto de Extracao AURUM

```
extraction-project/
├── VISION.md           # "Extract knowledge from X sources"
├── SCOPE.md            # "Focus on frameworks, exclude opinions"
├── PROGRESS.md         # "Completed 3/10 sources"
├── STATE.md            # "Currently on source 4, paused at G1"
│
├── knowledge/
│   └── source-types.md # Types of sources we're extracting
│
└── work/
    ├── 01-first-batch/
    │   ├── CONTEXT.md  # "Using 4-lens extraction"
    │   ├── PLAN.md     # "Extract MTH, FWK, INS, CTI"
    │   └── SUMMARY.md  # "Created 12 artifacts"
    │
    └── 02-second-batch/
        └── PLAN.md     # Current phase
```

## Anti-Patterns

- **Info in context only**: Nao persistir decisoes = perder ao rotacionar
- **Monolithic STATE**: STATE.md muito grande = dificil de ler
- **Skip VISION**: Nao ter VISION = perder foco
- **Stale files**: Nao atualizar = informacao incorreta

## Conexoes

- Derivado de: [[ANAT-20260203-001]]
- Implementa: [[FWK-20260203-006]]
- Resolve: [[INS-20260203-009]] (Context Rot)

---
*Template Estrutural STPL-FILE-BASED-MEMORY-001*
*Derivado de anatomia ANAT-20260203-001*
