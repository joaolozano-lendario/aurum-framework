# AURUM - Cognitive Refinery

> **Organismo Cognitivo Vivo** - Extrai, normaliza, aprende, evolui e documenta conhecimento.

```
     ╔═══════════════════════════════════════════════════════════════════╗
     ║              AURUM COGNITIVE REFINERY v2.1.0                      ║
     ║        "Extract. Normalize. Learn. Evolve. Document."             ║
     ╚═══════════════════════════════════════════════════════════════════╝
```

---

## O Que É

AURUM é um **sistema de extração de conhecimento** que transforma conteúdo bruto (transcrições, artigos, livros, podcasts) em artefatos estruturados e conectados em um vault Obsidian.

**Não é um pipeline linear.** É um organismo cognitivo com feedback loop:

```
Input → Extract → Normalize → Learn → Evolve → Document → (feedback)
```

---

## Quick Start

### 1. Abrir no Claude Code

```bash
cd D:\genesis-meta-system\outputs\systems\cognitive-refinery
claude
```

### 2. Iniciar Sessão

```bash
# Sempre comece lendo o estado
cat STATE.yaml

# Inicializar sessão
/AURUM:tasks:run-routine
# Selecione: "Session"
```

### 3. Processar Conteúdo

```bash
/AURUM:tasks:refine
```

Cole seu conteúdo e siga os gates de qualidade.

---

## Arquitetura

### 5 Módulos

| Módulo | Squad | Agents | Função |
|--------|-------|--------|--------|
| **Extraction** | Alpha | 8 | Extrai conhecimento do input |
| **Normalizer** | Omega | 3 | Garante consistência do vault |
| **Meta-Learning** | Sigma | 2 | Detecta padrões cross-extraction |
| **Evolution** | Phoenix | 2 | Propõe melhorias ao sistema |
| **Documentor** | Delta | 3 | Gera documentação viva |

### 20 Agents

```
THINKERS (13): Análise estratégica e decisões
├── refinery-maestro (orquestrador)
├── methodology-distiller
├── framework-crystallizer
├── insight-miner
├── knowledge-weaver
├── pattern-harvester
├── evolution-architect
└── doc-architect

HYBRID (2): Estratégia + Execução
├── content-alchemist
└── system-reflector

EXECUTORS (5): Execução confiável
├── source-decoder
├── vault-engineer
├── normalizer
├── schema-enforcer
├── link-auditor
├── doc-auditor
└── doc-scribe
```

### Pipeline de Extração

```
YOUR INPUT
    │
    ▼
┌─────────────┐
│  P0: INTAKE │ ← source-decoder normaliza
└──────┬──────┘
       │
       ▼
┌─────────────┐
│ P1: DECODE  │ ← refinery-maestro roteia
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────────────────────┐
│              P2: EXTRACT (paralelo)              │
│  ┌───────┐ ┌───────┐ ┌───────┐ ┌───────┐       │
│  │Method │ │Frame  │ │Insight│ │Content│       │
│  └───────┘ └───────┘ └───────┘ └───────┘       │
└──────────────────────┬──────────────────────────┘
                       │
                       ▼
              ┌─────────────┐
              │P3: SYNTHESIZE│ ← knowledge-weaver conecta
              └──────┬──────┘
                     │
                     ▼
              ┌─────────────┐
              │P4: CRYSTALLIZE│ ← vault-engineer formata
              └──────┬──────┘
                     │
                     ▼
              ┌─────────────┐
              │ P5: DELIVER │ ← Artefatos refinados!
              └─────────────┘
```

---

## Comandos Disponíveis (21)

### Extraction
```bash
/AURUM:tasks:refine           # Pipeline completo
/AURUM:tasks:extract          # Lente única
/AURUM:tasks:synthesize       # Síntese cross-vault
```

### Normalizer
```bash
/AURUM:tasks:normalize        # Normalizar artefatos
/AURUM:tasks:audit-vault      # Auditoria completa
```

### Meta-Learning
```bash
/AURUM:tasks:reflect          # Reflexão pós-operação
/AURUM:tasks:harvest-patterns # Detectar padrões
```

### Evolution
```bash
/AURUM:tasks:propose-evolution # Gerar PRD de melhoria
```

### Documentor
```bash
/AURUM:tasks:generate-docs    # Gerar documentação
/AURUM:tasks:audit-docs       # Auditar qualidade
/AURUM:tasks:show-docs        # Navegar docs
/AURUM:tasks:index-docs       # Regenerar índices
/AURUM:tasks:version-docs     # Gerenciar versões
/AURUM:tasks:export-docs      # Exportar MD/HTML/PDF
```

### System
```bash
/AURUM:tasks:run-routine      # Executar rotina
/AURUM:tasks:check-status     # Status do sistema
/AURUM:tasks:browse-vault     # Explorar vault
/AURUM:tasks:list-extractions # Histórico
/AURUM:tasks:configure        # Configurar
/AURUM:tasks:show-extraction  # Ver extração específica
```

### Agent
```bash
/AURUM:agents:refinery-maestro # Ativar orquestrador
```

---

## Estrutura do Vault

```
cognitive-refinery/
├── .claude/
│   └── commands/AURUM/       # 21 slash commands
│       ├── tasks/            # 20 comandos de task
│       └── agents/           # 1 comando de agent
│
├── 00-system/                # Configurações do sistema
├── 10-inbox/                 # Inputs aguardando processamento
├── 20-processing/            # Em processamento
│
├── 20-methodologies/         # Metodologias extraídas
├── 21-frameworks/            # Frameworks cristalizados
├── 22-insights/              # Princípios minerados
├── 23-content-ideas/         # Ideias de conteúdo
├── 24-connections/           # Conexões sintetizadas
│
├── 40-meta/                  # MOCs e logs
├── 60-meta-learning/         # Learnings e padrões
├── 70-evolution/             # PRDs e changelog
├── 70-templates/             # Templates de artefatos
├── 80-system/
│   └── agents/               # 20 definições de agents
├── 90-docs/                  # Documentação viva
│
├── STATE.yaml                # Consciência do sistema
├── CLAUDE.md                 # Identidade do sistema
└── config.yaml               # Configuração
```

---

## As 10 Leis

| # | Lei | Significado |
|---|-----|-------------|
| L01 | **Fidelidade Acima de Tudo** | Nunca distorcer a fonte |
| L02 | **Extração Antes de Derivação** | Entender antes de criar |
| L03 | **Conexão é Valor** | Mínimo 3 conexões por artefato |
| L04 | **Confiança Calibrada** | Saber o que sabe e não sabe |
| L05 | **Processamento Mínimo Viável** | Não processar mais que o necessário |
| L06 | **Schema como Esqueleto** | Estrutura habilita emergência |
| L07 | **Rastrear Tudo** | Toda decisão reconstruível |
| L08 | **Evoluir Incrementalmente** | Mudanças pequenas e testadas |
| L09 | **Intenção do Usuário Sagrada** | Propósito do usuário sobrepõe |
| L10 | **Silêncio é Força** | Melhor nada que ruído |

---

## Vault Health Score

O sistema monitora 8 dimensões de saúde:

```
HEALTH = schema(25%) + links(20%) + tags(15%) + connections(15%)
       + folders(10%) + mocs(5%) + naming(5%) + duplicates(5%)

Target: >= 80/100
```

### Grades
- **A** (90-100): Excelente
- **B** (80-89): Bom
- **C** (70-79): Regular
- **D** (60-69): Ruim
- **F** (<60): Crítico

Verificar saúde:
```bash
/AURUM:tasks:audit-vault
```

---

## Quality Gates

| Gate | Fase | Pergunta |
|------|------|----------|
| G0 | Intake | Fonte processável? |
| G1 | Decode | Plano de roteamento aprovado? |
| G2 | Extract | Qualidade suficiente? |
| G3 | Crystallize | Output correto? |
| GN0-GN2 | Normalize | Validações de normalização |
| GML0-GML1 | Learning | Dados suficientes para padrões? |
| GE0-GE1 | Evolution | PRD válido e completo? |
| GD0-GD2 | Docs | Documentação com cobertura? |

**Gates nunca são pulados** (Lei L06).

---

## Integração Obsidian

O vault é 100% compatível com Obsidian:

- **Frontmatter YAML** em todos os artefatos
- **Wiki links** `[[artifact]]` para navegação
- **Tags** com taxonomia padronizada
- **Dataview** queries nos dashboards
- **Graph View** para visualizar conexões

---

## Fluxo Típico de Uso

### Sessão Diária
```bash
# 1. Iniciar
/AURUM:tasks:run-routine  # Session

# 2. Processar conteúdo
/AURUM:tasks:refine

# 3. Verificar saúde
/AURUM:tasks:check-status
```

### Revisão Semanal
```bash
# 1. Rotina completa
/AURUM:tasks:run-routine  # Weekly

# 2. Harvest padrões
/AURUM:tasks:harvest-patterns

# 3. Propor evoluções
/AURUM:tasks:propose-evolution
```

---

## Métricas

| Componente | Quantidade |
|------------|------------|
| Módulos | 5 |
| Squads | 5 |
| Agents | 20 |
| Slash Commands | 21 |
| Quality Gates | 14 |
| Templates | 10 |
| Leis | 10 |
| Anti-Patterns | 25 |

---

## Gerado Por

```
GENESIS v2.1.0 + LOZANO Neural Flow
Score: 97% (GENESIS + LOZANO validation)
```

---

## Links Úteis

- **Documentação completa:** `90-docs/_index.md`
- **Filosofia:** `90-docs/00-overview/philosophy.md`
- **Arquitetura:** `90-docs/00-overview/architecture.md`
- **Getting Started:** `90-docs/00-overview/getting-started.md`
- **Changelog:** `90-docs/90-changelog/CHANGELOG.md`

---

*AURUM Cognitive Refinery v2.1.0*
*"Every input contains gold. Let's find it."*
