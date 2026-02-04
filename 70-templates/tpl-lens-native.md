# Template: LENS Native Output

> Rendering template para format-renderer transformar LENS YAML em .md de raciocinio.
> PRD-009 Native Intelligence Distribution Engine

## Formato

```markdown
---
type: knowledge-lens
id: {lens_id}
source: {source_artifact_id}
domain: {domain}
lens_type: {type}
confidence: {confidence}
---

# {lens_name}

> {one_liner}

**Pergunta Central:** {central_question}

## Dimensoes de Analise

- **{dimension_1_name}**: {dimension_1_description}
- **{dimension_2_name}**: {dimension_2_description}
{...repeat for all dimensions}

## Quando Usar

- {situation_1}
- {situation_2}
{...repeat for all situations}

## Prompt de Aplicacao

> {application_prompt}

## Shift de Perspectiva

De "{before}" para "{after}"

## O Que Esta Lente Revela

{what_it_reveals}

## O Que Esta Lente Esconde

{what_it_hides}

## Lentes Complementares

- [[{complement_1}]]
- [[{complement_2}]]

---
> Fonte: [[{source_artifact}]] | Confianca: {confidence}
```

## Regras de Rendering

| Regra | Valor |
|-------|-------|
| Max linhas | 60 |
| Frontmatter | Obsidian-compatible YAML |
| Dimensoes | Minimo 2, extraidas de optics.dimensions[] |
| Application prompt | Secao KEY - deve ser imediatamente usavel |
| what_it_hides | OBRIGATORIO - toda lens tem blind spots |
| Complementos | Wiki-links para lenses existentes |
| Self-contained | Funciona como framework de raciocinio standalone |

## Mapeamento YAML -> Native

| Campo Native | Campo YAML Source |
|--------------|-------------------|
| `{lens_id}` | `lens.id` |
| `{source_artifact_id}` | `core.source` |
| `{domain}` | `lens.domain` |
| `{type}` | `lens.type` |
| `{confidence}` | `metadata.confidence` |
| `{lens_name}` | `core.name` |
| `{one_liner}` | `core.one_liner` |
| `{central_question}` | `core.central_question` |
| `{dimension_N_name}` | `optics.dimensions[N].name` |
| `{dimension_N_description}` | `optics.dimensions[N].description` |
| `{situation_N}` | `optics.when_to_use[N]` |
| `{application_prompt}` | `optics.application_prompt` |
| `{before}` / `{after}` | `optics.perspective_shift` (split on "para") |
| `{what_it_reveals}` | `optics.what_it_reveals` |
| `{what_it_hides}` | `optics.what_it_hides` |
| `{complement_N}` | `optics.complements[N]` |
| `{source_artifact}` | `metadata.provenance.artifact_id` |

## Principios

1. **Framework de pensamento** - Muda COMO voce raciocina, nao apenas o que sabe
2. **Application prompt pronto** - Copiar e usar imediatamente
3. **Blind spots explicitos** - Toda lens tem limitacoes; documentar
4. **L01 Fidelidade** - Nada adicionado alem do que esta no YAML
5. **Obsidian-native** - Frontmatter valido, wiki-links para complementos
