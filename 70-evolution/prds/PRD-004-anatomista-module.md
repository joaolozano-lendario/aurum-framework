---
id: PRD-004
title: "ANATOMISTA Module Integration"
status: implemented
priority: high
created: 2026-01-29
approved: 2026-01-29
implemented: 2026-02-03
author: refinery-maestro
reviewed_by:
  - system-reflector
  - pattern-harvester
  - evolution-architect
  - knowledge-weaver
evidence_sources:
  - "External: ANATOMISTA System Prompt v1.0.0"
  - "External: ANAT-20251111-002 (Artigo Educacional)"
  - "External: ANAT-20251110-001 (Caderno Leonardo)"
  - "Pattern: PAT-MULTI-LENS-SYNERGY"
tags:
  - "#type/prd"
  - "#module/evolution"
  - "#priority/high"
  - "#integration/external"
---

# PRD-004: ANATOMISTA Module Integration

> **Status:** IMPLEMENTED
> **Priority:** HIGH
> **Type:** New Module Integration
> **Complexity:** Medium-High
> **Approved:** 2026-01-29
> **Phase 1 Implemented:** 2026-01-29
> **Phase 2 Implemented:** 2026-02-03

---

## Dream Team Review Summary

**Consensus:** APPROVE WITH CONDITIONS (4/4 agents)

| Agent | Score | Verdict |
|-------|-------|---------|
| System-Reflector | 8.5/10 | Approve with conditions |
| Pattern-Harvester | 8/10 | Approve with conditions |
| Evolution-Architect | 7/10 | Approve with conditions |
| Knowledge-Weaver | 8.5/10 | Approve with conditions |

### Conditions Accepted

1. **Reduce Initial Scope** - Phase 1 delivers Dissect-Only mode
2. **Import External Assets First** - Completed 2026-01-29
3. **Establish Baseline Metrics** - Completed 2026-01-29
4. **Revised Namespace** - Changed `80-anatomista/` to `25-anatomies/` and `26-structural-templates/`
5. **External Dependency Tracking** - Created `25-anatomies/EXTERNAL-VERSION.md`
6. **Defer Squad Creation** - No Squad Zeta in Phase 1

### Phase 1 Deliverables (Completed)

- [x] Created `25-anatomies/` folder
- [x] Created `26-structural-templates/` folder
- [x] Imported ANAT-20251110-001 (Caderno Leonardo)
- [x] Imported ANAT-20251111-002 (Artigo Educacional)
- [x] Created MOC for anatomies
- [x] Created `/AURUM:tasks:dissect` command
- [x] Documented baseline metrics
- [x] Created version tracking file

### Phase 2 Deliverables (Completed)

- [x] Created ANATOMISTA agent (`.claude/commands/AURUM/agents/anatomista.md`)
- [x] Implemented G-MODE gate in `/AURUM:tasks:refine`
- [x] LITE mode: Direct extraction without structural analysis
- [x] FULL mode: 6-layer dissection with Task tool integration
- [x] TRANSFER mode: 5D intelligent matching algorithm
- [x] Matching dimensions: TYPE, COMPLEXITY, STRUCTURE, TONE, PURPOSE
- [x] Handoff protocol structural_context/template_context
- [x] 7 anatomies in KB (ANAT-2025*, ANAT-2026*)

---

## Executive Summary

Proposta para integrar o sistema ANATOMISTA como um modulo complementar ao AURUM. ANATOMISTA e um sistema especializado em engenharia reversa de estruturas documentais que extrai anatomias, cria templates parametricos e aplica transformacoes estruturais. A integracao permitira ao AURUM entender NAO APENAS o conteudo das fontes, mas tambem SUA ESTRUTURA, melhorando significativamente a qualidade e consistencia dos artefatos extraidos.

---

## Problem Statement

### Estado Atual
- AURUM extrai conteudo atraves de 4 lentes paralelas (methodology, framework, insight, content)
- Cada lente produz artefatos com estrutura definida por templates estaticos
- **Problema**: Nao ha analise previa da ESTRUTURA do input
- **Consequencia**: Artefatos podem ter inconsistencia estrutural mesmo quando o conteudo e de alta qualidade
- **Oportunidade perdida**: Padroes estruturais de documentos excelentes nao sao capturados

### Estado Desejado
- Antes de extrair conteudo, AURUM entende a estrutura do input
- Templates de extracao sao informados pela anatomia do documento fonte
- Artefatos herdam qualidade estrutural dos melhores exemplares
- Knowledge base de anatomias permite reuso de padroes estruturais

---

## Evidence Chain

| Evidencia | Fonte | Achado |
|-----------|-------|--------|
| Sistema Completo | ANATOMISTA v1.0.0 | 5 modulos funcionais (Dissector, Abstraidor, KB Manager, Matcher, Applicator) |
| Anatomias Existentes | ANAT-20251111-002 | 1001 linhas, 6 camadas analiticas completas |
| Padrao Detectado | PAT-MULTI-LENS-SYNERGY | Lentes paralelas se beneficiam de contexto compartilhado |
| Principio Alinhado | L02: Extracao Antes de Derivacao | Entender estrutura ANTES de extrair conteudo |

---

## Solution Design

### Arquitetura Proposta

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                  AURUM + ANATOMISTA INTEGRATED PIPELINE                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  INPUT                                                                      │
│    │                                                                        │
│    ▼                                                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ A0: STRUCTURAL ANALYSIS (NEW)     Module: ANATOMISTA                │    │
│  │     → Dissect input structure                                       │    │
│  │     → Generate ANAT-* document                                      │    │
│  │     → Identify structural patterns                                  │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│    │                                                                        │
│    │ HANDOFF: HO-anat-sd (structural_context, density_hints)               │
│    │                                                                        │
│    ▼                                                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ P0: INTAKE (Enhanced)             Agent: source-decoder             │    │
│  │     → Now receives structural context from ANATOMISTA               │    │
│  │     → Better density assessment                                     │    │
│  │     → Informed routing hints                                        │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│    │                                                                        │
│    ▼                                                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ P1-P2-P3-P4: NORMAL EXTRACTION PIPELINE                             │    │
│  │     → Each lens receives structural hints                           │    │
│  │     → Template matching via ANATOMISTA KB                           │    │
│  │     → Consistent output structure                                   │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│    │                                                                        │
│    ▼                                                                        │
│  ┌─────────────────────────────────────────────────────────────────────┐    │
│  │ A1: STRUCTURAL VALIDATION (NEW)   Module: ANATOMISTA                │    │
│  │     → Validate output structures match templates                    │    │
│  │     → Quality gate enhancement                                      │    │
│  └─────────────────────────────────────────────────────────────────────┘    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Componentes a Adicionar

#### 1. Modulo ANATOMISTA (Squad Zeta)

| Componente | Funcao | Integracao |
|------------|--------|------------|
| **anatomista-dissector** | Analise estrutural de inputs | Executa antes de P0 |
| **anatomista-matcher** | Seleciona templates da KB | Informa P1 routing |
| **anatomista-validator** | Valida estrutura de outputs | Executa apos G3 |

#### 2. Novo Gate: GA0 (Anatomista Gate)

```yaml
gate: GA0
question: "Estrutura do input e adequada para extracao?"
criterio: structural_density >= 3 && identifiable_patterns >= 1
acao_falha: "Informar usuario, sugerir reformatacao ou processar com low_confidence"
```

#### 3. Knowledge Base de Anatomias

```
80-anatomista/
├── anatomias/              # ANAT-* documents
│   ├── ANAT-20251110-001.md  # Caderno Leonardo
│   └── ANAT-20251111-002.md  # Artigo Educacional
├── templates/              # TPL-* parametric templates
│   ├── TPL-METHOD-001.yaml   # Template metodologia
│   ├── TPL-FRAME-001.yaml    # Template framework
│   ├── TPL-INSIGHT-001.yaml  # Template insight
│   └── TPL-CONTENT-001.yaml  # Template conteudo
└── _index.md               # MOC das anatomias
```

#### 4. Novos Handoff Protocols

| ID | From | To | Payload |
|----|------|-----|---------|
| HO-anat-sd | anatomista-dissector | source-decoder | structural_context, density_hints, pattern_refs |
| HO-rm-anat | refinery-maestro | anatomista-matcher | content_type, target_lenses |
| HO-anat-lens | anatomista-matcher | 4-lenses | template_refs[], structural_constraints |
| HO-ve-anat | vault-engineer | anatomista-validator | artifacts[], expected_structures |

### Modos de Operacao

#### Modo Full (Recomendado)
```
A0 (dissect) → GA0 → P0 → G0 → P1 → G1 → P2 → G2 → P3 → P4 → G3 → A1 (validate) → P5
```
- Analise estrutural completa antes da extracao
- Validacao estrutural apos geracao de artefatos

#### Modo Lite (Opcional)
```
P0 → G0 → P1 (com template hints) → G1 → P2 → G2 → P3 → P4 → G3 → P5
```
- Sem analise estrutural profunda
- Usa templates default
- Para inputs ja bem estruturados ou quando velocidade e prioridade

#### Modo Dissect-Only
```
A0 (dissect) → ANAT-* output → END
```
- Apenas gera anatomia do documento
- Util para construir KB de anatomias

---

## Comandos Novos

```bash
# Dissecacao
/AURUM:tasks:dissect              # Dissecar input e gerar ANAT-*

# Template Management
/AURUM:tasks:match-template       # Encontrar template mais adequado
/AURUM:tasks:create-template      # Criar template de anatomia

# KB Management
/AURUM:tasks:list-anatomies       # Listar anatomias disponiveis
/AURUM:tasks:view-anatomy         # Ver detalhes de anatomia

# Validation
/AURUM:tasks:validate-structure   # Validar estrutura de artefatos
```

---

## Impact Analysis

### O Que Melhora

| Area | Antes | Depois | Impacto |
|------|-------|--------|---------|
| Consistencia | Templates estaticos | Templates informados por anatomia | +40% consistencia |
| Qualidade | Baseada apenas em conteudo | Conteudo + Estrutura | +25% qualidade |
| Reusabilidade | Baixa | Alta (anatomias reutilizaveis) | +60% reuso |
| Routing | Baseado em keywords | Baseado em estrutura + keywords | +30% precisao |

### O Que Quebra

| Componente | Impacto | Mitigacao |
|------------|---------|-----------|
| Pipeline timing | +1 fase no inicio | Modo Lite disponivel |
| Complexity | +3 agents | Modulo isolado, baixo coupling |
| Storage | +1 pasta | Estrutura clara, organizada |

### Riscos

| Risco | Probabilidade | Impacto | Mitigacao |
|-------|---------------|---------|-----------|
| Over-engineering | Media | Alto | Modo Lite como escape valve |
| Slow pipeline | Media | Medio | Caching de anatomias comuns |
| Inconsistencia com ANATOMISTA externo | Baixa | Medio | Versioning claro |

---

## Implementation Steps

### Fase 1: Foundation (Week 1)
1. [ ] Criar pasta `80-anatomista/` com estrutura
2. [ ] Copiar anatomias existentes do ANATOMISTA externo
3. [ ] Criar agent `anatomista-dissector.md`
4. [ ] Criar comando `/AURUM:tasks:dissect`

### Fase 2: Integration (Week 2)
1. [ ] Criar handoff protocol HO-anat-sd
2. [ ] Modificar `source-decoder` para receber structural_context
3. [ ] Criar agent `anatomista-matcher.md`
4. [ ] Criar comando `/AURUM:tasks:match-template`

### Fase 3: Validation (Week 3)
1. [ ] Criar agent `anatomista-validator.md`
2. [ ] Criar gate GA0
3. [ ] Integrar validacao pos-G3
4. [ ] Testar full pipeline

### Fase 4: Polish (Week 4)
1. [ ] Criar comandos de KB management
2. [ ] Documentar no CLAUDE.md
3. [ ] Atualizar STATE.yaml
4. [ ] Criar templates iniciais para cada tipo de artefato

---

## Success Criteria

| Metrica | Target | Verificacao |
|---------|--------|-------------|
| Anatomias disponiveis | >= 5 | Glob 80-anatomista/anatomias/*.md |
| Templates criados | >= 4 (1 por lens) | Glob 80-anatomista/templates/*.yaml |
| Comandos funcionais | 6 novos | Skill tool tests |
| Pipeline integrado | Full + Lite modes | End-to-end test |
| Documentacao | CLAUDE.md atualizado | Read CLAUDE.md |

---

## Rollback Plan

1. **Fase 1-2 Rollback**: Deletar pasta `80-anatomista/`, remover imports
2. **Fase 3 Rollback**: Desabilitar GA0, reverter source-decoder
3. **Full Rollback**:
   ```bash
   git checkout HEAD~N -- agents/source-decoder.md
   rm -rf 80-anatomista/
   # Reverter STATE.yaml e CLAUDE.md
   ```

---

## Principios Validados

- [x] L01: FIDELIDADE - Anatomias preservam estrutura original
- [x] L02: EXTRACAO ANTES DE DERIVACAO - Entende estrutura ANTES de extrair
- [x] L03: CONEXAO E VALOR - Anatomias conectam a artefatos
- [x] L04: CONFIANCA CALIBRADA - Structural confidence score
- [x] L05: PROCESSAMENTO MINIMO VIAVEL - Modo Lite disponivel
- [x] L06: SCHEMA COMO ESQUELETO - Templates parametricos
- [x] L07: RASTREAR TUDO - Handoffs documentados
- [x] L08: EVOLUIR INCREMENTALMENTE - 4 fases de implementacao
- [x] L09: INTENCAO DO USUARIO SAGRADA - Modos configuraveis
- [x] L10: SILENCIO E FORCA - Apenas processa se densidade > threshold

---

## Approval Checklist

- [ ] Usuario aprova conceito geral
- [ ] Usuario aprova estrutura de pastas
- [ ] Usuario aprova comandos propostos
- [ ] Usuario aprova cronograma de implementacao
- [ ] Usuario confirma acesso ao ANATOMISTA externo

---

*PRD gerado seguindo SOP-Evolution-Proposal v2.0*
*Aguardando aprovacao para implementacao*
