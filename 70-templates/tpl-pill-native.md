# Template: PILL Native Output

> Rendering template para format-renderer transformar PILL YAML em .md injetavel.
> PRD-009 Native Intelligence Distribution Engine

## Formato

```markdown
---
type: knowledge-pill
id: {pill_id}
source: {source_artifact_id}
domain: {domain}
confidence: {confidence}
---

**{one_liner}**

{core_essence}

**Quando aplicar:**
- {trigger_1}
- {trigger_2}

**Exemplo:** {concrete_example}

> Fonte: [[{source_artifact}]] | Confianca: {confidence}
```

## Regras de Rendering

| Regra | Valor |
|-------|-------|
| Max linhas | 30 |
| Frontmatter | Obsidian-compatible YAML |
| core_essence | 2-3 frases MAX, derivadas de content.core_insight |
| triggers | Mapeados de injection.trigger + injection.context_required |
| exemplo | Primeiro exemplo de content.examples[] |
| Self-contained | Nenhum link externo obrigatorio para entender |
| Injectable | Funciona como fragmento standalone em qualquer prompt |

## Mapeamento YAML -> Native

| Campo Native | Campo YAML Source |
|--------------|-------------------|
| `{pill_id}` | `pill.id` |
| `{source_artifact_id}` | `core.source` |
| `{domain}` | `pill.domain` |
| `{confidence}` | `metadata.confidence` |
| `{one_liner}` | `core.one_liner` |
| `{core_essence}` | `content.core_insight` (comprimido para 2-3 frases) |
| `{trigger_N}` | `injection.trigger` + `injection.context_required[]` |
| `{concrete_example}` | `content.examples[0].example` |
| `{source_artifact}` | `metadata.provenance.artifact_id` |

## Principios

1. **Atomico** - Uma pill, um conceito, sem divagacao
2. **Copy-paste ready** - Colar direto em qualquer contexto e funciona
3. **L01 Fidelidade** - Nada adicionado alem do que esta no YAML
4. **Obsidian-native** - Frontmatter valido, wiki-links para fonte
