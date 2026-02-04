---
type: doc-index
category: modules
doc_version: "1.0.0"
system_version: "3.2.0"
last_updated: "2026-02-03"
generated_by: "doc-scribe"
---

# AURUM Modules Documentation

> 6 módulos integrados formam o organismo cognitivo vivo.

## Overview

O AURUM é composto por 6 módulos que trabalham em ciclo fechado:

```
Input → EXTRACTION → NORMALIZER → META-LEARNING → EVOLUTION → DOCUMENTOR → (feedback)
                                       ↑                                        │
                                       └────────────────────────────────────────┘
```

## Modules Summary

| Module | Squad | Agents | Commands | Status |
|--------|-------|--------|----------|--------|
| Extraction | Alpha | 8 | 3 | ACTIVE |
| Normalizer | Omega | 3 | 5 | ACTIVE |
| Meta-Learning | Sigma | 3 | 4 | ACTIVE |
| Evolution | Phoenix | 2 | 3 | ACTIVE |
| Documentor | Delta | 3 | 6 | ACTIVE |
| {{ORGANIZATION}} | Epsilon | 0* | 7 | ACTIVE |

*Uses existing agents with AL-specific templates

---

## 1. EXTRACTION Module

**Squad:** Alpha
**Commander:** refinery-maestro

### Pipeline

```
P0 (Intake) → G0 → P1 (Decode) → G1 → P2 (Extract//) → G2 → P3 (Synthesize) → P4 (Vault) → G3 → P5 (Deliver)
```

### Agents

| Agent | Role |
|-------|------|
| source-decoder | Normaliza e classifica inputs |
| refinery-maestro | Orquestra pipeline, routing |
| methodology-distiller | Extrai processos |
| framework-crystallizer | Extrai modelos mentais |
| insight-miner | Extrai princípios |
| content-alchemist | Extrai ideias de conteúdo |
| knowledge-weaver | Conecta e sintetiza |
| vault-engineer | Persiste no vault |

### Commands

- `/AURUM:tasks:refine` - Pipeline completo
- `/AURUM:tasks:extract` - Lente única
- `/AURUM:tasks:synthesize` - Síntese cross-vault

### Output

Artifacts em:
- `20-methodologies/` (MTH-*)
- `21-frameworks/` (FWK-*)
- `22-insights/` (INS-*)
- `23-content-ideas/` (CTI-*)

---

## 2. NORMALIZER Module

**Squad:** Omega
**Commander:** normalizer

### Pipeline

```
N0 (Scan) → GN0 → N1 (Diagnose) → N2 (Fix) → GN1 → N3 (Report) → GN2 → N4 (Update)
```

### Agents

| Agent | Role |
|-------|------|
| normalizer | Orquestra validação |
| schema-enforcer | Valida frontmatter |
| link-auditor | Valida links |

### Commands

- `/AURUM:tasks:normalize` - Validar e corrigir
- `/AURUM:tasks:audit-vault` - Auditoria completa
- `/AURUM:tasks:validate-schema` - Só frontmatter
- `/AURUM:tasks:check-links` - Só links
- `/AURUM:tasks:fix-links` - Reparar links

### Health Score

```
HEALTH = schema(25%) + links(20%) + tags(15%) + connections(15%)
       + folders(10%) + mocs(5%) + naming(5%) + duplicates(5%)
```

---

## 3. META-LEARNING Module

**Squad:** Sigma
**Commander:** pattern-harvester

### Pipeline

```
ML0 (Scope) → ML1 (Gather) → GML0 → ML2 (Analyze) → ML3 (Capture) → GML1 → UPDATE
```

### Agents

| Agent | Role |
|-------|------|
| pattern-harvester | Detecta padrões recorrentes |
| system-reflector | Reflexão e análise causal |
| reflexion-engine | Double-loop learning |

### Commands

- `/AURUM:tasks:reflect` - Reflexão pós-operação
- `/AURUM:tasks:harvest-patterns` - Detectar padrões
- `/AURUM:tasks:show-patterns` - Visualizar padrões
- `/AURUM:tasks:show-learnings` - Visualizar logs

### Output

- `60-meta-learning/logs/` (EL-*)
- `60-meta-learning/patterns/` (PAT-*)

---

## 4. EVOLUTION Module

**Squad:** Phoenix
**Commander:** evolution-architect

### Pipeline

```
E0 (Trigger) → E1 (Analyze) → GE0 → E2 (Draft PRD) → GE1 → SUBMIT
```

### Agents

| Agent | Role |
|-------|------|
| evolution-architect | Planeja evolução |
| system-reflector | Fornece evidências |

### Commands

- `/AURUM:tasks:propose-evolution` - Gerar PRD
- `/AURUM:tasks:review-prds` - Revisar PRDs
- `/AURUM:tasks:implement-prd` - Implementar

### Output

- `70-evolution/prds/` (PRD-*)
- `70-evolution/CHANGELOG.md`
- `70-evolution/ROADMAP.md`

---

## 5. DOCUMENTOR Module

**Squad:** Delta
**Commander:** doc-architect

### Pipeline

```
D0 (Scope) → GD0 → D1 (Scan) → D2 (Generate) → GD1 → D3 (Index) → D4 (Validate) → GD2
```

### Agents

| Agent | Role |
|-------|------|
| doc-architect | Arquiteta documentação |
| doc-scribe | Gera conteúdo |
| doc-auditor | Audita qualidade |

### Commands

- `/AURUM:tasks:generate-docs` - Gerar documentação
- `/AURUM:tasks:audit-docs` - Auditar qualidade
- `/AURUM:tasks:show-docs` - Navegar docs
- `/AURUM:tasks:index-docs` - Regenerar índices
- `/AURUM:tasks:version-docs` - Versionar
- `/AURUM:tasks:export-docs` - Exportar

### Output

- `90-docs/` (documentação viva)

---

## 6. ACADEMIA LENDÁRIA Module

**Squad:** Epsilon
**Commander:** refinery-maestro (with AL context)

### Pipeline

```
AL-P0 (Classify) → AL-G0 → AL-P1 (Extract) → AL-P2 (Template) → AL-P3 (Vault) → AL-P4 (TODO sync)
```

### Templates

- `tpl-al-reuniao.md` - Atas de reunião
- `tpl-al-oferta.md` - Estruturas de oferta
- `tpl-al-conteudo-alan.md` - Conteúdo do Alan
- `tpl-al-newsletter.md` - Newsletters
- `tpl-al-task.md` - Tasks

### Commands

- `/AURUM:tasks:al-refine` - Pipeline AL
- `/AURUM:tasks:al-reuniao` - Processar reunião
- `/AURUM:tasks:al-oferta` - Destilar oferta
- `/AURUM:tasks:al-live-alan` - Conteúdo Alan
- `/AURUM:tasks:al-tasks` - Gerenciar tasks
- `/AURUM:tasks:al-browse` - Navegar vault AL
- `/AURUM:tasks:al-status` - Status AL

### Output

- `AL/` (namespace isolado)
- `AL/TODO.md` (tasks centralizadas)

---

## Module Integration

### Closed Loop

```
EXTRACTION produces artifacts
    ↓
NORMALIZER validates quality
    ↓
META-LEARNING captures patterns
    ↓
EVOLUTION proposes improvements
    ↓
DOCUMENTOR documents changes
    ↓
(feedback to EXTRACTION)
```

### Shared Resources

- `STATE.yaml` - Estado do sistema
- `40-meta/extraction-log.md` - Log de extrações
- `40-meta/handoff-log.md` - Log de handoffs

## Related Documentation

- [[20-agents/_index]] - Agents documentation
- [[30-commands/_index]] - Commands documentation
- [[00-overview/architecture]] - System architecture

---
*Generated by AURUM Documentor Module | 2026-02-03*
