---
type: doc-index
category: commands
doc_version: "1.0.0"
system_version: "3.2.0"
last_updated: "2026-02-03"
generated_by: "doc-scribe"
---

# AURUM Commands Documentation

> 45 comandos executáveis - todos usam ferramentas reais e produzem resultados concretos.

## Overview

O AURUM oferece 45 comandos organizados por módulo. Todos os comandos seguem o padrão LIVE: usam ferramentas reais (Read, Write, Edit, Glob, AskUserQuestion) e produzem resultados verificáveis.

## Quick Commands (3)

Atalhos na raiz para operações frequentes:

| Command | Description |
|---------|-------------|
| `/refine` | Alias para /AURUM:tasks:refine |
| `/find` | Busca inteligente no vault |
| `/status` | Status rápido do sistema |

## Commands by Module

### Extraction Module (3)

| Command | Description | Agents |
|---------|-------------|--------|
| `/AURUM:tasks:refine` | Pipeline completo de extração | refinery-maestro + 4 lenses |
| `/AURUM:tasks:extract` | Extração com lente única | lens específica |
| `/AURUM:tasks:synthesize` | Síntese cross-vault | knowledge-weaver |

### Normalizer Module (5)

| Command | Description | Agents |
|---------|-------------|--------|
| `/AURUM:tasks:normalize` | Valida e corrige vault | normalizer + schema-enforcer |
| `/AURUM:tasks:audit-vault` | Auditoria completa | normalizer |
| `/AURUM:tasks:validate-schema` | Validar frontmatter | schema-enforcer |
| `/AURUM:tasks:check-links` | Checar integridade de links | link-auditor |
| `/AURUM:tasks:fix-links` | Reparar links quebrados | link-auditor |

### Meta-Learning Module (4)

| Command | Description | Agents |
|---------|-------------|--------|
| `/AURUM:tasks:reflect` | Reflexão do sistema | system-reflector |
| `/AURUM:tasks:harvest-patterns` | Detectar padrões | pattern-harvester |
| `/AURUM:tasks:show-patterns` | Ver padrões detectados | - |
| `/AURUM:tasks:show-learnings` | Ver learning logs | - |

### Evolution Module (3)

| Command | Description | Agents |
|---------|-------------|--------|
| `/AURUM:tasks:propose-evolution` | Gerar PRD | evolution-architect |
| `/AURUM:tasks:review-prds` | Revisar PRDs pendentes | evolution-architect |
| `/AURUM:tasks:implement-prd` | Implementar PRD aprovado | evolution-architect |

### Documentor Module (6)

| Command | Description | Agents |
|---------|-------------|--------|
| `/AURUM:tasks:generate-docs` | Gerar/atualizar documentação | doc-architect + doc-scribe |
| `/AURUM:tasks:audit-docs` | Auditar qualidade | doc-auditor |
| `/AURUM:tasks:show-docs` | Navegar documentação | - |
| `/AURUM:tasks:index-docs` | Regenerar índices | doc-architect |
| `/AURUM:tasks:version-docs` | Gerenciar versões | doc-architect |
| `/AURUM:tasks:export-docs` | Exportar para MD/HTML/PDF | doc-scribe |

### {{ORGANIZATION}} Module (7)

| Command | Description |
|---------|-------------|
| `/AURUM:tasks:al-refine` | Pipeline AL com TODO sync |
| `/AURUM:tasks:al-reuniao` | Processar ata de reunião |
| `/AURUM:tasks:al-oferta` | Destilar estrutura de oferta |
| `/AURUM:tasks:al-live-alan` | Processar conteúdo do Alan Nicolas |
| `/AURUM:tasks:al-tasks` | Gerenciar tasks do {{OWNER_NAME}} |
| `/AURUM:tasks:al-browse` | Navegar vault {{ORGANIZATION}} |
| `/AURUM:tasks:al-status` | Status do módulo AL |

### System Commands (6)

| Command | Description |
|---------|-------------|
| `/AURUM:tasks:run-routine` | Executar rotina (Session/Weekly) |
| `/AURUM:tasks:check-status` | Status completo do sistema |
| `/AURUM:tasks:browse-vault` | Explorar vault interativamente |
| `/AURUM:tasks:list-extractions` | Histórico de extrações |
| `/AURUM:tasks:show-extraction` | Detalhe de extração específica |
| `/AURUM:tasks:configure` | Configurar sistema |

### Agent Stubs (9)

Comandos para ativar agents diretamente:

| Command | Agent | Words |
|---------|-------|-------|
| `/AURUM:agents:refinery-maestro` | Orquestrador | ~5.2k |
| `/AURUM:agents:source-decoder` | Normalizar inputs | ~7.2k |
| `/AURUM:agents:methodology-distiller` | Extrair processos | ~11.8k |
| `/AURUM:agents:framework-crystallizer` | Extrair modelos | ~12.4k |
| `/AURUM:agents:insight-miner` | Extrair princípios | ~11.5k |
| `/AURUM:agents:content-alchemist` | Extrair ideias | ~9.5k |
| `/AURUM:agents:knowledge-weaver` | Conectar conhecimento | ~10.8k |
| `/AURUM:agents:vault-engineer` | Persistir no vault | ~6.8k |
| `/AURUM:agents:system-reflector` | Meta-learning | ~12.6k |

## Command Pattern: LIVE

Todos os comandos seguem o padrão LIVE:

```markdown
## PASSO N: {Ação}

```
EXECUTE: {Tool} {params}
```

Verificar resultado antes de prosseguir.
```

### Anti-Pattern: Teatro

```
ERRADO: "O sistema deveria ler o STATE.yaml..."
CERTO:  "EXECUTE: Read STATE.yaml"
```

## Quality Gates

Comandos passam por gates de qualidade:

| Gate | Question | Trigger |
|------|----------|---------|
| G0 | Input vale processar? | density >= 5 |
| G1 | Plano correto? | user approval |
| G2 | Qualidade suficiente? | yield >= threshold |
| G3 | Output válido? | validation checks |

## Related Documentation

- [[20-agents/_index]] - Agents documentation
- [[00-overview/architecture]] - System architecture
- [[40-workflows/_index]] - Workflow documentation

---
*Generated by AURUM Documentor Module | 2026-02-03*
