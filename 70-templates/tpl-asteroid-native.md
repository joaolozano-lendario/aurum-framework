# Template: ASTEROID Native Output

> Rendering template para format-renderer transformar ASTEROID YAML em .md content brief.
> PRD-009 Native Intelligence Distribution Engine

## Formato

```markdown
---
type: knowledge-asteroid
id: {asteroid_id}
source: {source_artifact_id}
intensity: {intensity}/10
domain: {domain}
---

**{hook_or_angle}**

{payload}

**Uso sugerido:** {effect}

**Validade:** {shelf_life}

> Fonte: [[{source_artifact}]] | Intensidade: {intensity}/10
```

## Regras de Rendering

| Regra | Valor |
|-------|-------|
| Max linhas | 20 |
| Frontmatter | Obsidian-compatible YAML |
| Hook | Primeira coisa visivel - deve capturar atencao |
| Payload | Comprimido ao maximo, max 500 chars |
| Uso sugerido | Onde deployar (post, tweet, email, video) |
| Validade | shelf_life_days ou "Evergreen" se null |
| Micro-impact | E uma unidade MINIMA de impacto |

## Mapeamento YAML -> Native

| Campo Native | Campo YAML Source |
|--------------|-------------------|
| `{asteroid_id}` | `asteroid.id` |
| `{source_artifact_id}` | `core.source` |
| `{intensity}` | `impact.intensity` |
| `{domain}` | `asteroid.domain` |
| `{hook_or_angle}` | `content.hook` ou `core.one_liner` |
| `{payload}` | `impact.payload` |
| `{effect}` | `impact.effect` |
| `{shelf_life}` | `impact.shelf_life_days` (dias) ou "Evergreen" se null |
| `{source_artifact}` | `metadata.provenance.artifact_id` |

## Principios

1. **Micro** - Max 20 linhas, sem padding, cada palavra conta
2. **Hook-first** - A primeira linha VENDE o asteroid
3. **Payload denso** - Max 500 chars de insight puro
4. **Pronto para uso** - Copiar hook -> colar em conteudo
5. **L01 Fidelidade** - Nada adicionado alem do que esta no YAML
