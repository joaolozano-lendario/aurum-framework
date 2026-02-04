# Template: SKILL Native Output (Dual)

> Rendering template para format-renderer transformar SKILL YAML em DOIS outputs.
> PRD-009 Native Intelligence Distribution Engine
> **THE CROWN JEWEL** - SKILLs viram slash commands instalaveis no Claude Code.

## Output 1: Human Playbook (31-skills/_native/)

```markdown
---
type: knowledge-skill
id: {skill_id}
source: {source_artifact_id}
domain: {domain}
skill_type: {type}
confidence: {confidence}
---

# {skill_name}

> {one_liner}

## Pre-condicoes

- [ ] {precondition_1}
- [ ] {precondition_2}

## Passos

### Passo {step_number}: {step_title}

**Acao:** {step_action}

{step_details}

**Output esperado:** {step_expected_output}

{...repeat for all steps}

## Resultado Esperado

{postconditions}

## Se Algo Der Errado

{rollback_plan}

---
> Fonte: [[{source_artifact}]] | Confianca: {confidence}
```

## Output 2: Claude Code Slash Command (.claude/commands/AURUM/skills/)

```markdown
# {Skill Name} - {One Liner}

> **ESTE COMANDO EXECUTA. USA FERRAMENTAS. CRIA RESULTADOS.**
> Fonte: {source_artifact_id} | Confianca: {confidence}

## CONTEXTO

Antes de executar, verifique:
- [ ] {precondition_1}
- [ ] {precondition_2}

## PASSO 1: {step_1_title}

EXECUTE: {step_1_action}

{step_1_details}

## PASSO 2: {step_2_title}

EXECUTE: {step_2_action}

{step_2_details}

{...repeat for all steps}

## RESULTADO ESPERADO

{postconditions}

## SE ALGO DER ERRADO

{rollback_instructions}
```

## Regras de Rendering

### Playbook (Human)

| Regra | Valor |
|-------|-------|
| Frontmatter | Obsidian-compatible YAML |
| Pre-condicoes | Checkbox format para uso interativo |
| Passos | Numerados, com acao + detalhes + output esperado |
| Rollback | Sempre presente, mesmo que simples |
| Self-contained | Funciona como playbook standalone |

### Slash Command (Agent)

| Regra | Valor |
|-------|-------|
| Padrao LIVE | "EXECUTE:" prefix em cada acao |
| Self-contained | SEM referencias a YAML ou vault files |
| Source attribution | Sempre presente no header |
| Rollback | Secao "SE ALGO DER ERRADO" obrigatoria |
| Format | Segue convencoes do /skill-architect |

## Naming Convention

| Campo | Formato |
|-------|---------|
| Human playbook | `31-skills/_native/SKILL-{TYPE}-{DOMAIN}-YYYYMMDD-SEQ.md` |
| Slash command | `.claude/commands/AURUM/skills/skill-{slug}-{seq}.md` |
| Invocacao | `/AURUM:skills:skill-{slug}-{seq}` |

## Mapeamento YAML -> Native

| Campo Native | Campo YAML Source |
|--------------|-------------------|
| `{skill_id}` | `skill.id` |
| `{source_artifact_id}` | `core.source` |
| `{domain}` | `skill.domain` |
| `{type}` | `skill.type` |
| `{confidence}` | `metadata.confidence` |
| `{skill_name}` | `core.name` |
| `{one_liner}` | `core.one_liner` |
| `{precondition_N}` | `execution.preconditions[N]` |
| `{step_number}` | `execution.steps[N].step_number` |
| `{step_title}` | `execution.steps[N].title` |
| `{step_action}` | `execution.steps[N].action` |
| `{step_details}` | `execution.steps[N].details` |
| `{step_expected_output}` | `execution.steps[N].expected_output` |
| `{postconditions}` | `execution.postconditions` |
| `{rollback_plan}` | `execution.rollback` |
| `{source_artifact}` | `metadata.provenance.artifact_id` |

## Principios

1. **Dual output** - Mesmo conhecimento, dois formatos, duas audiencias
2. **Playbook = referencia humana** - Checklist, passos claros, rollback
3. **Slash command = execucao agente** - LIVE pattern, EXECUTE prefix, self-contained
4. **Crown Jewel** - O slash command E a ponte Knowledge -> Capability
5. **L01 Fidelidade** - Nada adicionado alem do que esta no YAML
