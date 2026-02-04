# AURUM Quick Start Guide

> Guia rapido para operar o Cognitive Refinery

---

## Conhecimento Geral

```bash
# 1. Iniciar sessao
/AURUM:tasks:run-routine   # Escolher "Session"

# 2. Processar input
/AURUM:tasks:refine
# → G0 pergunta sobre densidade
# → G1 mostra plano de routing
# → P2 roda 4 lentes em paralelo
# → P5 atualiza STATE.yaml

# 3. Verificar saude
/AURUM:tasks:audit-vault

# 4. Reflexao
/AURUM:tasks:reflect
```

---

## {{ORGANIZATION}}

```bash
# Processar qualquer input AL
/AURUM:tasks:al-refine
# → Classificador detecta tipo
# → Extrai com template apropriado
# → Sync tasks para TODO.md

# Gerenciar tasks
/AURUM:tasks:al-tasks

# Status do modulo
/AURUM:tasks:al-status
```

---

## Comandos Mais Usados

| Comando | Descricao |
|---------|-----------|
| `/refine` | Pipeline completo de extracao |
| `/status` | Status rapido do sistema |
| `/find` | Busca inteligente no vault |
| `/AURUM:tasks:normalize` | Validar e corrigir vault |
| `/AURUM:tasks:reflect` | Gerar learning logs |

---

## Intelligence Export (PRD-009)

```bash
# Exportar artifacts em batch (auto sub-routing)
/AURUM:tasks:package
# → GS0 classifica INS/FWK em PILL ou LENS
# → P6 transforma em paralelo (4 transformers)
# → GN0 valida native outputs

# Criar exports individuais
/AURUM:tasks:create-pill {INS-* ou FWK-*}
/AURUM:tasks:create-lens {INS-* ou FWK-*}   # thinking framework
/AURUM:tasks:create-skill {MTH-* ou PAT-*}  # + slash command

# Re-renderizar export existente
/AURUM:tasks:render-native {export_id}
```

### 4 Export Formats

| Formato | Uso | Native Output |
|---------|-----|---------------|
| **PILL** | Conhecimento comprimido (SABER) | 30-pills/_native/ |
| **LENS** | Framework de pensamento (PENSAR) | 33-lenses/_native/ |
| **SKILL** | Metodologia executavel (FAZER) | 31-skills/_native/ + slash command |
| **ASTEROID** | Micro-conteudo (COMUNICAR) | 32-asteroids/_native/ |

---

## Data Sources Reference

### Onde encontrar dados de operacao (para reflect.md)

| Dado | Localizacao |
|------|-------------|
| Extraction batches | `40-meta/extraction-log.md` |
| Handoff logs | `40-meta/handoff-log.md` |
| Learning logs | `60-meta-learning/logs/EL-*.md` |
| Patterns | `60-meta-learning/patterns/PAT-*.md` |
| Metrics | `STATE.yaml` → `metrics.*` |
| Vault health | `STATE.yaml` → `vault.health.*` |
| Artifacts | `20-*/`, `21-*/`, `22-*/`, `23-*/`, `24-*/` |
| PRDs | `70-evolution/prds/PRD-*.md` |

---

## 3 Rotinas

### Session Routine (inicio de sessao)
```
1. Read STATE.yaml
2. Check interrupted operations
3. Vault pulse check
4. Display ready state
```

### Post-Extraction Routine (automatica)
```
1. Quick normalization (schema + links)
2. Log operation to 40-meta/extraction-log.md
3. Log handoffs to 40-meta/handoff-log.md
4. Capture learning via system-reflector
5. Update STATE.yaml
6. Check thresholds
```

### Weekly Routine (manual/scheduled)
```
1. Full vault audit
2. Pattern harvest
3. Reflection synthesis
4. Evolution review
5. Gap analysis
6. Generate weekly digest
```

---

## Vault Health Score

```
HEALTH = schema(25%) + links(20%) + tags(15%) + connections(15%)
       + folders(10%) + mocs(5%) + naming(5%) + duplicates(5%)

Target: >= 80/100
```

| Grade | Score | Significado |
|-------|-------|-------------|
| A | 90-100 | Excellent |
| B | 80-89 | Good |
| C | 70-79 | Fair |
| D | 60-69 | Poor |
| F | <60 | Critical |

---

*Para referencia completa, ver CLAUDE.md*
