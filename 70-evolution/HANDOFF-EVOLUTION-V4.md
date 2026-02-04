# HANDOFF: Evolução da Refinaria Cognitiva v3.0 → v4.0

> **Data:** 2026-01-28
> **De:** Sessão atual de arquitetura
> **Para:** Próxima sessão de implementação
> **Propósito:** Evoluir o sistema existente (não criar paralelo)

---

## 🎯 MISSÃO

Transformar o AURUM de um "pipeline burocrático de extração" em uma **Refinaria Cognitiva real** - onde qualquer input caótico entra e sai conhecimento destilado, conectado, acionável.

**Mantra:** Backend complexo, Frontend simples.

---

## 📊 DIAGNÓSTICO DO ESTADO ATUAL

### Estrutura de Pastas (Audit Completo)

```
cognitive-refinery/
│
├── ✅ FUNCIONANDO (com conteúdo real)
│   ├── agents/                    → 20 agents Dream Team v3.0
│   ├── 10-inbox/                  → 3 arquivos raw
│   ├── 20-methodologies/          → 4 metodologias extraídas
│   ├── 21-frameworks/             → 5 frameworks extraídos
│   ├── 22-insights/               → 6 insights extraídos
│   ├── 23-content-ideas/          → 2 ideias de conteúdo
│   ├── 40-meta/                   → 6 arquivos (extraction-log, etc)
│   ├── 40-meta/MOCs/              → 7 MOCs criados
│   ├── 60-dashboards/             → 7 dashboards dataview
│   ├── 70-templates/              → 15 templates
│   ├── 70-evolution/prds/         → 5 PRDs
│   ├── AL/                        → 10 arquivos {{ORGANIZATION}}
│   └── .claude/commands/          → 27+ slash commands
│
├── ⚠️ DUPLICADO (precisa consolidar)
│   ├── templates/                 → DUPLICA 70-templates/
│   ├── 00-system/templates/       → DUPLICA 70-templates/
│   ├── 00-system/agents/          → DUPLICA agents/ (versão antiga)
│   ├── 80-system/agents/          → DUPLICA agents/ (versão antiga)
│   └── agents-backup-v2.3/        → Backup ok, manter
│
├── 👻 FANTASMA (vazio, sem uso)
│   ├── 20-processing/             → 0 arquivos
│   ├── 24-connections/            → 0 arquivos
│   ├── 30-refined/                → 0 arquivos (e subpastas)
│   ├── 50-logs/                   → 0 arquivos (subpastas vazias)
│   ├── knowledge/                 → 0 arquivos
│   ├── tasks/                     → 0 arquivos (subpastas P0-P5 vazias)
│   └── workflows/                 → 0 arquivos
│
├── 🔧 SISTEMA (backend, manter escondido)
│   ├── 80-system/sops/            → 5 SOPs
│   ├── 80-system/checklists/      → 5 checklists
│   ├── engine-upgrade/            → 22 arquivos (specs, handoff)
│   └── 90-docs/                   → 5 arquivos (parcialmente usado)
│
└── 📁 CONFUSO (prefixos conflitantes)
    ├── 40-meta/ vs 40-meta/       → Por que dois?
    ├── 60-dashboards/ vs 60-meta-learning/  → Mesmo prefixo
    └── 00-system/ vs 80-system/   → Duplicação de conceito
```

### Contagem de Arquivos por Pasta

| Pasta | Arquivos | Status |
|-------|----------|--------|
| agents/ | 20 | ✅ Principal (Dream Team v3) |
| 00-system/ | 42 | ⚠️ Duplicado, deprecar |
| 80-system/ | 30 | ⚠️ Parcialmente duplicado |
| 70-templates/ | 15 | ✅ Principal |
| templates/ | 10 | ⚠️ Duplicado, deletar |
| 20-methodologies/ | 4 | ✅ Conteúdo real |
| 21-frameworks/ | 5 | ✅ Conteúdo real |
| 22-insights/ | 6 | ✅ Conteúdo real |
| 23-content-ideas/ | 2 | ✅ Conteúdo real |
| AL/ | 10 | ✅ Namespace isolado |
| .claude/commands/ | 27+ | ✅ Slash commands |

---

## 🗺️ MAPA EPISTÊMICO: ONDE CADA COISA DEVE ESTAR

### Arquitetura Alvo (v4.0)

```
cognitive-refinery/
│
├── 📥 inbox/                      ← INPUT: Qualquer coisa entra aqui
│   ├── *.md                       → Notas, transcrições, raw
│   ├── *.txt                      → Texto simples
│   ├── *.pdf                      → PDFs para processar
│   └── links.md                   → Lista de URLs para processar
│
├── 📚 vault/                      ← OUTPUT: Conhecimento destilado
│   ├── frameworks/                → Modelos mentais, matrizes
│   │   └── FWK-YYYYMMDD-NNN.md
│   ├── methods/                   → Processos, workflows, SOPs
│   │   └── MTH-YYYYMMDD-NNN.md
│   ├── insights/                  → Princípios, leis, padrões
│   │   └── INS-YYYYMMDD-NNN.md
│   ├── ideas/                     → Conteúdo, hooks, ângulos
│   │   └── CTI-YYYYMMDD-NNN.md
│   ├── maps/                      → MOCs, sínteses, conexões
│   │   └── MAP-{domain}.md
│   └── extractions/               → Documentos de extração completos
│       └── EXT-YYYYMMDD-NNN.md    → Super-documento por fonte
│
├── 📊 dashboards/                 ← NAVEGAÇÃO: Visões do vault
│   ├── overview.md                → Dashboard principal
│   ├── by-domain.md               → Por domínio
│   ├── by-source.md               → Por fonte
│   ├── recent.md                  → Últimas adições
│   └── connections.md             → Grafo de conexões
│
├── 🏢 AL/                         ← NAMESPACE: {{ORGANIZATION}}
│   ├── inbox/
│   ├── reunioes/
│   ├── ofertas/
│   ├── conteudo-alan/
│   └── tasks/
│
├── 🔧 .system/                    ← BACKEND: Invisível no Obsidian
│   ├── agents/                    → Dream Team (20 agents)
│   ├── templates/                 → Templates de artefatos
│   ├── sops/                      → Procedimentos operacionais
│   ├── logs/                      → Histórico de operações
│   ├── config/                    → Configurações
│   └── archive/                   → Versões antigas
│
├── .claude/                       ← COMMANDS: Slash commands
│   ├── commands/
│   │   ├── refine.md              → /refine - comando principal
│   │   ├── find.md                → /find - busca inteligente
│   │   ├── connect.md             → /connect - explorar relações
│   │   ├── status.md              → /status - saúde do sistema
│   │   └── AURUM/                 → Comandos avançados (legado)
│   └── settings.json
│
├── STATE.yaml                     ← CONSCIÊNCIA: Estado do organismo
├── CLAUDE.md                      ← INSTRUÇÕES: Prompt principal
└── README.md                      ← DOCS: Para humanos
```

### Regras de Criação de Arquivos

| Tipo | Pasta Destino | Formato ID | Exemplo |
|------|---------------|------------|---------|
| Extração completa | vault/extractions/ | EXT-YYYYMMDD-NNN | EXT-20260128-001.md |
| Framework | vault/frameworks/ | FWK-YYYYMMDD-NNN | FWK-20260128-005.md |
| Metodologia | vault/methods/ | MTH-YYYYMMDD-NNN | MTH-20260128-004.md |
| Insight | vault/insights/ | INS-YYYYMMDD-NNN | INS-20260128-006.md |
| Ideia de conteúdo | vault/ideas/ | CTI-YYYYMMDD-NNN | CTI-20260128-002.md |
| Mapa/MOC | vault/maps/ | MAP-{domain} | MAP-agentic-ai.md |
| Reunião AL | AL/reunioes/ | REU-YYYYMMDD-NNN | REU-20260128-001.md |
| Oferta AL | AL/ofertas/ | OFR-YYYYMMDD-NNN | OFR-20260128-001.md |
| Task AL | AL/tasks/ | TASK-{source}-NN | TASK-REU-001-01.md |

### Onde Buscar Cada Coisa

| Preciso de... | Onde está | Comando |
|---------------|-----------|---------|
| Input bruto | inbox/ | Glob inbox/*.md |
| Framework destilado | vault/frameworks/ | /find framework X |
| Metodologia | vault/methods/ | /find method X |
| Insight | vault/insights/ | /find insight X |
| Visão geral | dashboards/overview.md | /status |
| Agent específico | .system/agents/ | Read .system/agents/{name}.md |
| Template | .system/templates/ | Read .system/templates/tpl-{type}.md |
| Histórico | .system/logs/ | Read .system/logs/operations.md |
| Estado atual | STATE.yaml | Read STATE.yaml |
| Reunião AL | AL/reunioes/ | /AURUM:tasks:al-browse |

---

## 🔄 PLANO DE MIGRAÇÃO

### Fase 1: Limpeza (Remover Fantasmas e Duplicatas)

```yaml
DELETAR:
  - templates/                     # Duplica 70-templates/
  - 20-processing/                 # Nunca usado
  - 24-connections/                # Nunca usado
  - 30-refined/                    # Nunca usado (e subpastas)
  - 50-logs/                       # Vazio
  - knowledge/                     # Vazio
  - tasks/                         # Vazio (e subpastas P0-P5)
  - workflows/                     # Vazio

CONSOLIDAR:
  - 00-system/agents/ → mover para agents-backup-v2.3/ (já é backup)
  - 00-system/ → arquivar em .system/archive/00-system-legacy/

RENOMEAR:
  - 80-system/ → .system/          # Ponto torna invisível no Obsidian
  - 70-templates/ → .system/templates/
  - agents/ → .system/agents/
```

### Fase 2: Reestruturar Vault

```yaml
CRIAR:
  - vault/                         # Nova pasta principal
  - vault/frameworks/
  - vault/methods/
  - vault/insights/
  - vault/ideas/
  - vault/maps/
  - vault/extractions/
  - dashboards/                    # Renomear de 60-dashboards/

MOVER:
  - 20-methodologies/*.md → vault/methods/
  - 21-frameworks/*.md → vault/frameworks/
  - 22-insights/*.md → vault/insights/
  - 23-content-ideas/*.md → vault/ideas/
  - 40-meta/MOCs/*.md → vault/maps/
  - 60-dashboards/*.md → dashboards/

MANTER:
  - 10-inbox/ → renomear para inbox/
  - AL/ → manter estrutura
  - 40-meta/extraction-log.md → .system/logs/
  - 70-evolution/ → .system/evolution/
```

### Fase 3: Simplificar Commands

```yaml
CRIAR (novos comandos simplificados):
  - .claude/commands/refine.md     # /refine - destila qualquer input
  - .claude/commands/find.md       # /find - busca inteligente
  - .claude/commands/connect.md    # /connect - explorar relações
  - .claude/commands/status.md     # /status - saúde do sistema

MANTER (comandos legado):
  - .claude/commands/AURUM/        # Comandos avançados ainda funcionam

DEPRECAR (não deletar, só documentar):
  - Comandos que duplicam funcionalidade
```

---

## 🧠 O NOVO FLUXO DE DESTILAÇÃO

### Comando Principal: /refine

```
ENTRADA: Qualquer coisa
  ├── Link (YouTube, artigo, etc)
  ├── Arquivo (PDF, MD, TXT)
  ├── Texto colado (transcrição, notas)
  └── Caminho de arquivo no vault

PROCESSAMENTO:
  1. INTAKE: Detecta tipo, normaliza para markdown
  2. ANÁLISE: Lê profundamente (não divide ainda)
  3. DESTILAÇÃO: Extrai essência, não superfície
  4. CONEXÃO: Liga com vault existente
  5. CRISTALIZAÇÃO: Cria documento rico

SAÍDA:
  └── vault/extractions/EXT-YYYYMMDD-NNN.md
      ├── Mapa conceitual (mermaid)
      ├── Essência destilada (parágrafos densos)
      ├── Frameworks identificados → vault/frameworks/
      ├── Metodologias → vault/methods/
      ├── Insights → vault/insights/
      ├── Conexões com vault existente
      └── Meta-reflexão
```

### Diferença do Modelo Atual

| Antes (v3) | Depois (v4) |
|------------|-------------|
| 4 lenses paralelos independentes | Análise profunda unificada |
| 31 arquivos genéricos | 1 super-documento + N derivados |
| Templates preenchidos | Destilação real |
| Conexões superficiais [[link]] | Conexões semânticas explicadas |
| Pipeline burocrático | Refinaria inteligente |

---

## 🔧 CONFIGURAÇÃO DO DREAM TEAM

### Agents Ativos (Manter)

```yaml
ORQUESTRAÇÃO:
  - refinery-maestro              # Coordenador principal

EXTRAÇÃO:
  - source-decoder                # Normaliza inputs
  - methodology-distiller         # Extrai processos
  - framework-crystallizer        # Extrai modelos
  - insight-miner                 # Extrai princípios
  - content-alchemist             # Deriva conteúdo

SÍNTESE:
  - knowledge-weaver              # Conecta artefatos

CRISTALIZAÇÃO:
  - vault-engineer                # Formata e escreve

META:
  - pattern-harvester             # Detecta padrões
  - system-reflector              # Reflexão do sistema
  - evolution-architect           # Propõe evoluções
```

### Agents para Avaliar

```yaml
POSSIVELMENTE REDUNDANTES:
  - normalizer                    # Pode ser função do vault-engineer
  - schema-enforcer               # Pode ser função do vault-engineer
  - link-auditor                  # Pode ser função do knowledge-weaver
  - doc-architect                 # Documentação automática?
  - doc-auditor                   # Necessário?
  - doc-scribe                    # Necessário?
  - log-chronicler                # Logging pode ser automático
  - reflexion-engine              # Duplica system-reflector?
```

---

## 📝 SINTAXE OBSIDIAN A USAR

### Elementos Ricos

```markdown
# Callouts para destacar
> [!insight] Insight Chave
> Texto do insight aqui

> [!warning] Atenção
> Algo importante

> [!example] Exemplo
> Caso concreto

# Mermaid para fluxos
```mermaid
graph TD
    A[Input] --> B{Tipo?}
    B -->|Link| C[Fetch]
    B -->|Arquivo| D[Read]
    B -->|Texto| E[Parse]
```

# Transclusion para composição
![[vault/frameworks/FWK-001#Componentes]]

# Tags hierárquicas
#domain/agentic-ai/orchestration
#type/framework/matrix
#source/video/youtube

# Dataview para queries dinâmicas
```dataview
TABLE confidence, source
FROM "vault/insights"
WHERE domain = "agentic-ai"
SORT created DESC
```

# Metadados YAML ricos
---
id: EXT-20260128-001
type: extraction
source:
  title: "Claude Code 2.1 Update"
  author: "Cole Medin"
  url: "..."
  type: video
created: 2026-01-28
domains: [agentic-ai, claude-code]
confidence: high
connections:
  - "[[FWK-005]]"
  - "[[INS-006]]"
status: complete
---
```

---

## ✅ CHECKLIST DE IMPLEMENTAÇÃO

### Sessão 1: Limpeza e Estrutura

- [ ] Backup completo do vault atual
- [ ] Deletar pastas fantasmas (20-processing, 24-connections, etc)
- [ ] Deletar duplicatas (templates/, 00-system/)
- [ ] Renomear 80-system → .system
- [ ] Mover agents → .system/agents
- [ ] Mover 70-templates → .system/templates
- [ ] Criar estrutura vault/

### Sessão 2: Migração de Conteúdo

- [ ] Mover metodologias para vault/methods/
- [ ] Mover frameworks para vault/frameworks/
- [ ] Mover insights para vault/insights/
- [ ] Mover content-ideas para vault/ideas/
- [ ] Mover MOCs para vault/maps/
- [ ] Criar vault/extractions/
- [ ] Renomear 10-inbox → inbox
- [ ] Mover dashboards

### Sessão 3: Novos Commands

- [ ] Criar /refine (destilação real)
- [ ] Criar /find (busca inteligente)
- [ ] Criar /connect (explorar relações)
- [ ] Criar /status (saúde simplificada)
- [ ] Atualizar CLAUDE.md
- [ ] Atualizar STATE.yaml

### Sessão 4: Teste e Refinamento

- [ ] Testar /refine com input real
- [ ] Validar qualidade do output
- [ ] Ajustar templates se necessário
- [ ] Documentar processo

---

## 🚨 REGRAS CRÍTICAS

1. **NUNCA criar sistema paralelo** - sempre evoluir o existente
2. **NUNCA deletar sem backup** - arquivar em .system/archive/
3. **SEMPRE atualizar STATE.yaml** - após qualquer mudança
4. **SEMPRE usar IDs consistentes** - formato: TIPO-YYYYMMDD-NNN
5. **SEMPRE conectar novos artefatos** - mínimo 3 conexões
6. **SEMPRE rodar /status** - início de cada sessão

---

## 📍 PRÓXIMOS PASSOS IMEDIATOS

1. **Aprovar este HANDOFF** - {{OWNER_NAME}} confirma direção
2. **Executar Fase 1** - Limpeza (pode ser agora)
3. **Executar Fase 2** - Reestruturação
4. **Criar /refine v4** - Comando de destilação real
5. **Testar com input real** - Validar qualidade

---

*HANDOFF criado em 2026-01-28*
*Status: AGUARDANDO APROVAÇÃO*
*Próxima sessão: Implementação da v4.0*
