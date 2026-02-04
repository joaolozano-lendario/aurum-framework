---
type: moc
title: "MOC - Templates Estruturais"
tags:
  - "#type/moc"
  - "#module/anatomista"
created: 2026-01-29
---

# MOC: Templates Estruturais

> Templates parametricos derivados de anatomias documentais. Use estes templates para estruturar novos conteudos com qualidade comprovada.

## O Que Sao Templates Estruturais?

Templates estruturais sao abstracoes de anatomias documentais que definem:

- **Skeleton** - Estrutura fixa obrigatoria
- **Slots** - Espacos parametrizaveis para conteudo
- **Regras de Composicao** - Proporcoes, transicoes, densidade
- **Validacao** - Checklists para garantir qualidade

## Templates Disponiveis

> **Nota:** Esta pasta foi criada como parte da integracao ANATOMISTA (PRD-004).
> Templates serao gerados a partir das anatomias existentes.

### Templates Criados (2026-02-03)

| Template | Anatomia Base | Uso |
|----------|---------------|-----|
| [[STPL-FILE-BASED-MEMORY-001]] | [[../25-anatomies/ANAT-20260203-001\|ANAT-20260203-001]] | AI agent projects com memoria externa |
| [[STPL-XML-TASK-001]] | [[../25-anatomies/ANAT-20260203-005\|ANAT-20260203-005]] | Task specification para agentes |
| [[STPL-CONTEXT-ROTATION-001]] | [[../25-anatomies/ANAT-20260203-004\|ANAT-20260203-004]] | Gestao de contexto em sessoes longas |

### Pendentes de Criacao

| Template Proposto | Anatomia Base | Status |
|-------------------|---------------|--------|
| TPL-EDUC-TRANS-001 | [[../25-anatomies/ANAT-20251111-002\|ANAT-20251111-002]] | Pendente |
| TPL-OBS-META-001 | [[../25-anatomies/ANAT-20251110-001\|ANAT-20251110-001]] | Pendente |

## Como Criar Template

1. Escolha uma anatomia existente em `25-anatomies/`
2. Use `/AURUM:tasks:create-template` (quando disponivel)
3. Ou extraia manualmente:
   - Identifique o que e especifico vs generalizavel
   - Defina slots parametrizaveis
   - Estabeleca regras de composicao
   - Crie checklist de validacao

## Formato de Template

```yaml
metadata:
  id: "TPL-[TIPO]-[DATA]-[SEQ]"
  nome: "Nome descritivo"
  descricao: "Proposito do template"
  tipo: [observacional | analitico | narrativo | tecnico | tutorial | hibrido]
  complexidade: 1-5
  tags: [contextos aplicaveis]

anatomia_origem:
  id: "ANAT-XXX"
  caracteristicas_chave: [lista]

estrutura:
  skeleton: [secoes obrigatorias]
  slots: [areas flexiveis]
  regras_composicao:
    proporcoes: {...}
    transicoes: {...}
    densidade: {...}

validacao:
  checklist_obrigatorio: [...]
  checklist_especifico: [...]

uso:
  melhor_para: [contextos ideais]
  nao_usar_para: [contextos inadequados]
```

## Conexoes

- [[../25-anatomies/_index|MOC Anatomias]] - Fonte das anatomias
- [[../70-templates/|Templates do Vault]] - Templates de artefatos AURUM

---

*Modulo ANATOMISTA integrado ao AURUM v3.1.0*
