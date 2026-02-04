---
type: moc
title: "MOC - Context Engineering"
domain: context-engineering
created: 2026-02-03
tags:
  - "#type/moc"
  - "#domain/context-engineering"
  - "#domain/ai-development"
---

# MOC: Context Engineering

> Disciplina emergente de gerenciamento de janela de contexto de LLMs para manter qualidade consistente.

## O Que e Context Engineering?

Context Engineering e a arte e ciencia de:
1. Gerenciar a janela de contexto de LLMs
2. Prevenir degradacao de qualidade (context rot)
3. Externalizar memoria para arquivos e git
4. Rotacionar contexto proativamente
5. Estruturar tasks para fresh context

## Core Problem: Context Rot

> "Context rot is the quality degradation that happens as Claude fills its context window."

**Sintomas:**
- Output se torna generico
- Agent "esquece" instrucoes
- Qualidade inconsistente
- Features que "desmoronam em escala"

**Curva de Qualidade:**
```
0-30%:  Peak quality
30-50%: Good quality
50-70%: Degrading
70%+:   Poor/unreliable
```

---

## Metodologias

| ID | Nome | Abordagem |
|----|------|-----------|
| [[MTH-20260203-003]] | Ralph Loop - Autonomous AI Agent Iteration | Loop infinito com rotacao de contexto |
| [[MTH-20260203-004]] | GSD Workflow - Spec-Driven Development | Question → Research → Plan → Execute → Verify |
| [[MTH-20260203-005]] | Get Shit Done (GSD) - Full Methodology | Sistema completo de meta-prompting |
| [[MTH-20260203-006]] | Ralph Loop - Pattern Details | Context as disposable resource |

---

## Frameworks

| ID | Nome | Tipo |
|----|------|------|
| [[FWK-20260203-003]] | Context Rotation Framework | Ciclo de rotacao |
| [[FWK-20260203-004]] | XML Task Structure | Formato de task |
| [[FWK-20260203-006]] | GSD Context Engineering File System | Sistema de arquivos |
| [[FWK-20260203-007]] | OpenClaw Multi-Channel Architecture | Gateway + Agents |

---

## Insights

| ID | Nome | Principio |
|----|------|-----------|
| [[INS-20260203-004]] | State Persistence Beats Context Memory | Arquivos > memoria |
| [[INS-20260203-005]] | Context Size as Quality Constraint | Tamanho = qualidade |
| [[INS-20260203-009]] | Context Rot | Degradacao silenciosa |
| [[INS-20260203-010]] | Context as Disposable Resource | Contexto descartavel |

---

## Anatomias

| ID | Nome | Complexidade |
|----|------|--------------|
| [[ANAT-20260203-001]] | GSD File System | 4/5 |
| [[ANAT-20260203-002]] | GSD Methodology | 5/5 |
| [[ANAT-20260203-003]] | Context Rot Principle | 3/5 |
| [[ANAT-20260203-004]] | Context Rotation Framework | 3/5 |

---

## Templates Estruturais

| ID | Nome | Uso |
|----|------|-----|
| [[STPL-FILE-BASED-MEMORY-001]] | File-Based External Memory | Projetos de agente |
| [[STPL-XML-TASK-001]] | XML Task Specification | Tasks executaveis |
| [[STPL-CONTEXT-ROTATION-001]] | Context Rotation Cycle | Sessoes longas |

---

## Padroes Chave

### 1. File-Based Memory
```
Progresso persiste em FILES e GIT, nao no contexto do modelo.
```

**Implementacao:**
- VISION.md (sempre carregado)
- STATE.md (memoria de sessao)
- progress.txt (learnings)
- guardrails.md (licoes)

### 2. Fresh Context per Task
```
Cada task executada em contexto fresco de 200k tokens.
```

**Beneficio:**
- Qualidade consistente
- Sem acumulo de erros
- Verificacao isolada

### 3. Context Rotation
```
Warning at 60%, Force at 80%, Persist state, Spawn new.
```

**Ciclo:**
1. Trabalhar livremente (0-60%)
2. Preparar para rotacao (60-80%)
3. Forcar rotacao (>80%)
4. Persistir estado
5. Spawnar novo agente

---

## Aplicabilidade ao AURUM

### Ja Implementado
- STATE.yaml como memoria de sessao
- extraction-log.md como historico
- Gates como checkpoints

### Oportunidades
1. **Context rotation warning** - Alertar em sessoes longas
2. **Phase isolation** - Projetos de extracao com fases
3. **XML extraction tasks** - Formato estruturado para extracoes

---

## Fontes Externas

| Fonte | Link | Tipo |
|-------|------|------|
| GSD Repository | github.com/glittercowboy/get-shit-done | GitHub (10k+ stars) |
| Ralph Loop | snarktank/ralph | GitHub |
| Ralph Article | dev.to/alexandergekov | Blog post |

---

## Estatisticas

- **Metodologias:** 4
- **Frameworks:** 4
- **Insights:** 4
- **Anatomias:** 4
- **Templates:** 3
- **Data de criacao:** 2026-02-03

---

*MOC criado por ANATOMISTA FULL MODE - 2026-02-03*
*Dominio emergente identificado durante analise de DM-20260203-001*
