---
id: PRD-005
title: "ANATOMISTA Full Integration - Complete Synergy Architecture"
status: draft
priority: critical
created: 2026-01-29
author: refinery-maestro
type: major-evolution
complexity: high
tags:
  - "#type/prd"
  - "#module/anatomista"
  - "#priority/critical"
  - "#integration/deep"
---

# PRD-005: ANATOMISTA Full Integration

> **Status:** DRAFT - Awaiting Dream Team Review
> **Priority:** CRITICAL
> **Type:** Major System Evolution
> **Complexity:** HIGH

---

## Executive Summary

Integracao completa do sistema ANATOMISTA (5 modulos) com o ecossistema AURUM, criando sinergia perfeita entre:
- Extracao de conhecimento (4 lenses)
- Analise estrutural (6 camadas)
- Geracao de templates transferiveis
- Aplicacao de anatomias a novos documentos
- Meta-learning sobre padroes estruturais

**Resultado:** Um sistema que NAO APENAS extrai conhecimento, mas ENTENDE e REPLICA a excelencia estrutural dos documentos fonte.

---

## O Problema Atual

```
HOJE (AURUM v3.1):
─────────────────────────────────────────────────────────────────
INPUT (documento excelente)
    │
    ▼
EXTRACAO (4 lenses)
    │
    ▼
OUTPUT (artefatos com estrutura GENERICA)
    │
    ▼
PERDA: A excelencia estrutural do input NAO E TRANSFERIDA
```

**O que se perde:**
- Proporcoes otimas do documento original
- Padroes de fluxo cognitivo
- Estrategias de engajamento
- DNA semantico do autor
- Blocos funcionais especificos

---

## A Visao: Sistema Completo

```
FUTURO (AURUM v4.0 com ANATOMISTA):
─────────────────────────────────────────────────────────────────

INPUT (documento excelente)
    │
    ├───────────────────────────────────────────────────────────┐
    │                                                           │
    ▼                                                           ▼
DISSECTOR                                              EXTRACAO (4 lenses)
(6 camadas)                                            (conhecimento)
    │                                                           │
    ▼                                                           │
ANATOMIA                                                        │
(ANAT-*)                                                        │
    │                                                           │
    ▼                                                           │
ABSTRAIDOR                                                      │
    │                                                           │
    ▼                                                           │
TEMPLATE                                                        │
(TPL-*)                                                         │
    │                                                           │
    ▼                                                           │
KB MANAGER ◄────────────────────────────────────────────────────┤
    │                                                           │
    ▼                                                           │
MATCHER                                                         │
    │                                                           │
    ▼                                                           │
APLICADOR ◄─────────────────────────────────────────────────────┘
    │
    ▼
OUTPUT (artefatos com estrutura HERDADA do input)

GANHO: A excelencia estrutural E PRESERVADA E TRANSFERIDA
```

---

## Arquitetura de Integracao

### NIVEL MACRO: 3 Modos de Operacao

```yaml
MODOS_OPERACAO:

  MODE_1_LITE:
    nome: "Extracao Classica"
    quando: "Velocidade > Qualidade estrutural"
    pipeline: "P0 → G0 → P1 → G1 → P2 → G2 → P3 → P4 → G3 → P5"
    anatomista: "NAO USADO"
    output: "Artefatos com templates padrao"

  MODE_2_FULL:
    nome: "Extracao Estruturada"
    quando: "Input e exemplar de alta qualidade"
    pipeline: "A0 → GA0 → P0 → G0 → P1 → G1 → P2(+contexto) → G2 → P3 → P4 → G3 → A1 → P5"
    anatomista: "DISSECTOR + VALIDATOR"
    output: "Artefatos informados por anatomia do input"

  MODE_3_TRANSFER:
    nome: "Extracao com Transferencia"
    quando: "Quer aplicar anatomia existente ao output"
    pipeline: "P0 → MATCHER → GA-MATCH → P1 → G1 → P2(+template) → APLICADOR → G2 → P3 → P4 → G3 → A1 → P5"
    anatomista: "TODOS OS 5 MODULOS"
    output: "Artefatos estruturados conforme template selecionado"

  MODE_4_GENESIS:
    nome: "Criacao de Anatomia"
    quando: "Documento exemplar para popular KB"
    pipeline: "A0(dissect) → A1(abstract) → A2(store)"
    anatomista: "DISSECTOR + ABSTRAIDOR + KB MANAGER"
    output: "ANAT-* + TPL-* na KB"
```

### NIVEL MESO: Modulos e Handoffs

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    ANATOMISTA-AURUM INTEGRATION MAP                         │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  AURUM SQUADS                          ANATOMISTA MODULES                   │
│  ───────────────────────────────────   ─────────────────────────────────    │
│                                                                             │
│  ┌─────────────────────┐               ┌─────────────────────┐              │
│  │ SQUAD ALPHA         │               │ DISSECTOR           │              │
│  │ (Extraction)        │◄─────────────►│ (Anatomy Extractor) │              │
│  │                     │   HO-ANAT-01  │                     │              │
│  │ source-decoder      │               └─────────┬───────────┘              │
│  │ refinery-maestro    │                         │                          │
│  │ 4 lenses            │                         │ HO-ANAT-02               │
│  │ knowledge-weaver    │                         ▼                          │
│  │ vault-engineer      │               ┌─────────────────────┐              │
│  └─────────┬───────────┘               │ ABSTRAIDOR          │              │
│            │                           │ (Template Generator)│              │
│            │                           └─────────┬───────────┘              │
│            │                                     │                          │
│            │                                     │ HO-ANAT-03               │
│            │                                     ▼                          │
│  ┌─────────▼───────────┐               ┌─────────────────────┐              │
│  │ SQUAD OMEGA         │               │ KB MANAGER          │              │
│  │ (Normalizer)        │◄─────────────►│ (Template Storage)  │              │
│  │                     │   HO-ANAT-04  │                     │              │
│  │ normalizer          │               │ 25-anatomies/       │              │
│  │ schema-enforcer     │               │ 26-structural-tpl/  │              │
│  │ link-auditor        │               └─────────┬───────────┘              │
│  └─────────────────────┘                         │                          │
│                                                  │ HO-ANAT-05               │
│                                                  ▼                          │
│  ┌─────────────────────┐               ┌─────────────────────┐              │
│  │ SQUAD SIGMA         │               │ MATCHER             │              │
│  │ (Meta-Learning)     │◄─────────────►│ (Template Selector) │              │
│  │                     │   HO-ANAT-06  │                     │              │
│  │ pattern-harvester   │               │ 5-dim scoring       │              │
│  │ system-reflector    │               │ compatibility check │              │
│  │ reflexion-engine    │               └─────────┬───────────┘              │
│  └─────────────────────┘                         │                          │
│                                                  │ HO-ANAT-07               │
│                                                  ▼                          │
│  ┌─────────────────────┐               ┌─────────────────────┐              │
│  │ SQUAD DELTA         │               │ APLICADOR           │              │
│  │ (Documentation)     │◄─────────────►│ (Structure Transf.) │              │
│  │                     │   HO-ANAT-08  │                     │              │
│  │ doc-architect       │               │ Decompose           │              │
│  │ doc-auditor         │               │ Map                 │              │
│  │ doc-scribe          │               │ Generate            │              │
│  └─────────────────────┘               │ Render              │              │
│                                        │ Validate            │              │
│                                        └─────────────────────┘              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### NIVEL MICRO: Handoff Protocols

```yaml
# ============================================
# ANATOMISTA HANDOFF PROTOCOLS
# ============================================

HO-ANAT-01:
  name: "Source to Dissector"
  from: source-decoder
  to: anatomista-dissector
  trigger: "MODE_2_FULL or MODE_4_GENESIS"
  payload:
    normalized_content: "Markdown limpo"
    metadata:
      source_name: string
      word_count: int
      content_type: string
    config_context: "CONFIG_CONTEXT do pipeline"
  gate: GA0

HO-ANAT-02:
  name: "Dissector to Abstraidor"
  from: anatomista-dissector
  to: anatomista-abstraidor
  trigger: "Anatomia extraida com sucesso"
  payload:
    anatomy_id: "ANAT-YYYYMMDD-SEQ"
    anatomy_file: "25-anatomies/ANAT-*.md"
    key_characteristics:
      hierarchy: {...}
      blocks: {...}
      flow: {...}
      visual: {...}
      cognitive: {...}
      semantic: {...}
    synthesis:
      formula: string
      non_negotiables: [list]
  gate: GA1

HO-ANAT-03:
  name: "Abstraidor to KB Manager"
  from: anatomista-abstraidor
  to: anatomista-kb-manager
  trigger: "Template gerado"
  payload:
    template_id: "TPL-[TYPE]-[DATE]-[SEQ]"
    template_file: "26-structural-templates/TPL-*.yaml"
    metadata:
      name: string
      type: string
      complexity: 1-5
      tags: [list]
    skeleton: {...}
    composition_rules: {...}
    validation_checklist: [list]
  gate: GA2
  user_decision: "Salvar na KB?"

HO-ANAT-04:
  name: "KB Manager to Normalizer"
  from: anatomista-kb-manager
  to: normalizer (Squad Omega)
  trigger: "Template adicionado a KB"
  payload:
    action: "validate_template"
    template_file: path
    validation_rules:
      - schema_valid
      - yaml_parseable
      - references_valid
  gate: GN-TPL

HO-ANAT-05:
  name: "Content to Matcher"
  from: refinery-maestro
  to: anatomista-matcher
  trigger: "MODE_3_TRANSFER selecionado"
  payload:
    content_to_structure: "Conteudo a transformar"
    available_templates: "Lista da KB"
    user_preferences:
      preferred_type: string (optional)
      complexity_limit: int (optional)
  gate: GA-MATCH

HO-ANAT-06:
  name: "Matcher to Pattern-Harvester"
  from: anatomista-matcher
  to: pattern-harvester (Squad Sigma)
  trigger: "Match score calculado"
  payload:
    match_results:
      top_matches: [{id, score, rationale}]
      content_profile: {...}
    pattern_opportunity:
      if_score_low: "Novo padrao estrutural detectado?"
      similarity_to_existing: [list]
  gate: GML-ANAT

HO-ANAT-07:
  name: "Matcher to Aplicador"
  from: anatomista-matcher
  to: anatomista-aplicador
  trigger: "Usuario aprovou template"
  payload:
    selected_template: "TPL-*"
    template_content: {...}
    content_to_transform: string
    adaptation_notes: [list]
    compatibility_score: int
  gate: GA-APPLY

HO-ANAT-08:
  name: "Aplicador to Doc-Architect"
  from: anatomista-aplicador
  to: doc-architect (Squad Delta)
  trigger: "Transformacao completa"
  payload:
    transformed_content: string
    transformation_report:
      units_processed: int
      transitions_created: int
      meta_reflections_added: int
      quality_score: int
    template_used: "TPL-*"
    anatomy_source: "ANAT-*"
  gate: GD-ANAT
```

---

## Quality Gates (ANATOMISTA-Specific)

```yaml
ANATOMISTA_GATES:

  GA0:
    name: "Dissection Viability"
    question: "Documento tem estrutura suficiente para dissecar?"
    criteria:
      - word_count >= 500
      - has_clear_sections: true
      - density_score >= 4
    action_fail: "Sugerir MODE_1_LITE"

  GA1:
    name: "Anatomy Quality"
    question: "Anatomia extraida e completa e util?"
    criteria:
      - all_6_layers_extracted: true
      - synthesis_present: true
      - non_negotiables_identified: true
      - complexity_score >= 3
    action_fail: "Re-dissecar ou abandonar"

  GA2:
    name: "Template Validity"
    question: "Template gerado e valido e aplicavel?"
    criteria:
      - skeleton_complete: true
      - slots_defined: true
      - composition_rules_present: true
      - validation_checklist_present: true
    action_fail: "Refinar template"

  GA-MATCH:
    name: "Match Approval"
    question: "Usuario aprova template recomendado?"
    criteria:
      - compatibility_score >= 50
      - user_approval: true
    action_fail: "Tentar outro template ou criar novo"

  GA-APPLY:
    name: "Application Quality"
    question: "Transformacao manteve qualidade?"
    criteria:
      - logical_coherence >= 80
      - structural_completeness >= 90
      - density_balanced: true
      - quality_score >= 85
    action_fail: "Refinar ou usar output parcial"

  GN-TPL:
    name: "Template Normalization"
    question: "Template segue schema e esta integro?"
    criteria:
      - yaml_valid: true
      - schema_compliant: true
      - references_exist: true
    action_fail: "Corrigir template"

  GML-ANAT:
    name: "Pattern Learning Opportunity"
    question: "Ha padrao novo para capturar?"
    criteria:
      - match_score_low: score < 50
      - structural_novelty: true
    action_success: "Criar PAT-* para padrao estrutural"
```

---

## Novos Agentes

### anatomista-dissector (Squad Zeta)

```yaml
agent:
  name: "Anatomista Dissector"
  id: anatomista-dissector
  type: THINKER
  squad: Zeta

  function: |
    Executa analise de 6 camadas em documentos exemplares,
    extraindo sua anatomia estrutural completa.

  layers_analyzed:
    1: "Arquitetura Hierarquica"
    2: "Blocos Funcionais"
    3: "Padroes de Fluxo"
    4: "Elementos Visuais"
    5: "Logica Cognitiva"
    6: "DNA Semantico"

  output: "ANAT-YYYYMMDD-SEQ.md"
  output_folder: "25-anatomies/"

  handoff_from: [source-decoder]
  handoff_to: [anatomista-abstraidor, refinery-maestro]

  inspiration:
    - "Christopher Alexander (Pattern Language)"
    - "Edward Tufte (Information Design)"
    - "Robin Williams (CRAP Principles)"
```

### anatomista-abstraidor (Squad Zeta)

```yaml
agent:
  name: "Anatomista Abstraidor"
  id: anatomista-abstraidor
  type: THINKER
  squad: Zeta

  function: |
    Transforma anatomias em templates parametrizados
    e reutilizaveis.

  transformation:
    input: "ANAT-* (anatomia descritiva)"
    output: "TPL-* (template prescritivo)"

  template_components:
    - metadata
    - skeleton (estrutura fixa)
    - slots (espacos parametrizaveis)
    - composition_rules (proporcoes, transicoes)
    - validation (checklist)

  output: "TPL-[TYPE]-YYYYMMDD-SEQ.yaml"
  output_folder: "26-structural-templates/"

  handoff_from: [anatomista-dissector]
  handoff_to: [anatomista-kb-manager]
```

### anatomista-matcher (Squad Zeta)

```yaml
agent:
  name: "Anatomista Matcher"
  id: anatomista-matcher
  type: HYBRID
  squad: Zeta

  function: |
    Analisa conteudo e recomenda template mais
    compativel da KB usando scoring 5-dimensional.

  scoring_dimensions:
    structural: 30%   # hierarquia, densidade
    functional: 25%   # proposito, tipo output
    semantic: 20%     # vocabulario, tom
    cognitive: 15%    # logica, abstracao
    pragmatic: 10%    # tempo, facilidade

  output:
    - ranking de templates
    - scores de compatibilidade
    - justificativas
    - sugestoes de adaptacao

  handoff_from: [refinery-maestro, kb-manager]
  handoff_to: [anatomista-aplicador, pattern-harvester]
```

### anatomista-aplicador (Squad Zeta)

```yaml
agent:
  name: "Anatomista Aplicador"
  id: anatomista-aplicador
  type: EXECUTOR
  squad: Zeta

  function: |
    Transforma conteudo aplicando template selecionado.
    NAO apenas preenche slots - decompoem, mapeia,
    gera elementos faltantes e valida.

  transformation_phases:
    A: "Decomposicao (atomizar conteudo)"
    B: "Mapeamento (alocar a slots)"
    C: "Composicao (renderizar estrutura)"
    D: "Refinamento (validar e polir)"

  output:
    - content_transformed: "Conteudo reestruturado"
    - transformation_report: "Metricas da transformacao"
    - quality_score: "Pontuacao de qualidade"

  handoff_from: [anatomista-matcher]
  handoff_to: [vault-engineer, doc-architect]
```

### anatomista-validator (Squad Zeta)

```yaml
agent:
  name: "Anatomista Validator"
  id: anatomista-validator
  type: EXECUTOR
  squad: Zeta

  function: |
    Valida se outputs seguem template aplicado.
    Funciona como quality gate pos-extracao.

  validation_checks:
    - structural_compliance: "Secoes obrigatorias presentes?"
    - proportion_compliance: "Proporcoes respeitadas?"
    - element_compliance: "Elementos inegociaveis presentes?"
    - density_balance: "Densidade equilibrada?"
    - coherence: "Fluxo logico mantido?"

  output:
    - compliance_score: int
    - violations: [list]
    - suggestions: [list]

  handoff_from: [vault-engineer, 4-lenses]
  handoff_to: [refinery-maestro]
```

---

## Novos Comandos

```yaml
ANATOMISTA_COMMANDS:

  # CRIACAO
  /AURUM:tasks:dissect:
    status: "EXISTE (Phase 1)"
    function: "Dissecar documento e gerar ANAT-*"
    mode: "MODE_4_GENESIS parcial"

  /AURUM:tasks:abstract:
    status: "NOVO"
    function: "Gerar TPL-* de ANAT-* existente"
    mode: "MODE_4_GENESIS continuacao"

  /AURUM:tasks:create-template:
    status: "NOVO"
    function: "Pipeline completo: dissect + abstract"
    mode: "MODE_4_GENESIS completo"

  # KB MANAGEMENT
  /AURUM:tasks:list-templates:
    status: "NOVO"
    function: "Listar templates na KB"

  /AURUM:tasks:view-template:
    status: "NOVO"
    function: "Ver detalhes de template"

  /AURUM:tasks:search-templates:
    status: "NOVO"
    function: "Buscar templates por criterio"

  # MATCHING & APPLICATION
  /AURUM:tasks:match-template:
    status: "NOVO"
    function: "Encontrar template para conteudo"

  /AURUM:tasks:apply-template:
    status: "NOVO"
    function: "Aplicar template a conteudo"

  /AURUM:tasks:transform:
    status: "NOVO"
    function: "Pipeline completo: match + apply"

  # VALIDATION
  /AURUM:tasks:validate-structure:
    status: "NOVO"
    function: "Validar output contra template"

  # INTEGRATED
  /AURUM:tasks:refine:
    status: "ATUALIZAR"
    function: "Adicionar MODE_3_TRANSFER"
```

---

## Pipeline MODE_3_TRANSFER (Completo)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    MODE_3_TRANSFER: EXTRACAO COM TRANSFERENCIA              │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  PASSO 1: INICIALIZACAO                                                     │
│  ─────────────────────────────────────────────────────────────────────────  │
│  1.1 Read STATE.yaml                                                        │
│  1.2 Read config.yaml → CONFIG_CONTEXT                                      │
│  1.3 Obter input do usuario                                                 │
│                                                                             │
│  PASSO 2: G-MODE SELECTION                                                  │
│  ─────────────────────────────────────────────────────────────────────────  │
│  Pergunta: "Qual modo de extracao?"                                         │
│  [LITE] Extracao direta                                                     │
│  [FULL] Com analise estrutural do INPUT                                     │
│  [TRANSFER] Aplicar template existente ao OUTPUT ← NOVO                     │
│  [GENESIS] Criar anatomia do INPUT para KB ← NOVO                           │
│                                                                             │
│  SE TRANSFER SELECIONADO:                                                   │
│  ─────────────────────────────────────────────────────────────────────────  │
│                                                                             │
│  PASSO 3: P0 - INTAKE (source-decoder)                                      │
│  ─────────────────────────────────────────────────────────────────────────  │
│  Normalizar input                                                           │
│  Calcular density_score                                                     │
│  Preparar para matching                                                     │
│                                                                             │
│  PASSO 4: MATCHER (anatomista-matcher)                                      │
│  ─────────────────────────────────────────────────────────────────────────  │
│  4.1 Listar templates disponiveis (Glob 26-structural-templates/*.yaml)     │
│  4.2 Analisar conteudo do input                                             │
│  4.3 Calcular scores 5-dimensionais para cada template                      │
│  4.4 Gerar ranking com justificativas                                       │
│                                                                             │
│  PASSO 5: GA-MATCH - TEMPLATE APPROVAL                                      │
│  ─────────────────────────────────────────────────────────────────────────  │
│  Mostrar ranking ao usuario:                                                │
│  +==================================================================+       │
│  |                    TEMPLATE MATCHING                              |       │
│  +==================================================================+       │
│  |  TOP MATCHES:                                                     |       │
│  |  #1: TPL-EDUC-TRANS-001 (87% match)                              |       │
│  |      "Artigo Educacional Transformacional"                        |       │
│  |      Pontos fortes: estrutura, tom, blocos                        |       │
│  |                                                                   |       │
│  |  #2: TPL-OBSERV-META-001 (45% match)                             |       │
│  |      "Caderno Observacional Meta-Reflexivo"                       |       │
│  |      Pontos fracos: hierarquia diferente                          |       │
│  +==================================================================+       │
│                                                                             │
│  Pergunta: "Qual template aplicar?"                                         │
│  [1] TPL-EDUC-TRANS-001 (Recomendado)                                       │
│  [2] TPL-OBSERV-META-001                                                    │
│  [3] Nenhum - usar extracao padrao                                          │
│                                                                             │
│  PASSO 6: APLICADOR (anatomista-aplicador)                                  │
│  ─────────────────────────────────────────────────────────────────────────  │
│  SE template selecionado:                                                   │
│  6.1 Carregar template completo                                             │
│  6.2 Fase A: Decompor input em unidades atomicas                            │
│  6.3 Fase B: Mapear unidades para slots do template                         │
│  6.4 Identificar gaps (elementos faltantes)                                 │
│  6.5 Gerar TEMPLATE_CONTEXT para lenses:                                    │
│      ```yaml                                                                │
│      template_context:                                                      │
│        template_id: "TPL-EDUC-TRANS-001"                                    │
│        skeleton: [secoes obrigatorias]                                      │
│        proportions: {secao: %]                                              │
│        required_elements: [lista]                                           │
│        tone_distribution: {...}                                             │
│        slot_mapping: {slot: unidades_alocadas}                              │
│      ```                                                                    │
│                                                                             │
│  PASSO 7: P1 - DECODE (refinery-maestro)                                    │
│  ─────────────────────────────────────────────────────────────────────────  │
│  Criar routing plan INFORMADO pelo TEMPLATE_CONTEXT:                        │
│  - Lenses recebem hints de estrutura esperada                               │
│  - Yield estimado considera slots do template                               │
│                                                                             │
│  PASSO 8: G1 - ROUTING APPROVAL                                             │
│  ─────────────────────────────────────────────────────────────────────────  │
│  Mostrar plano com indicacao de template:                                   │
│  "Extraindo para template: TPL-EDUC-TRANS-001"                              │
│                                                                             │
│  PASSO 9: P2 - EXTRACT (4 lenses com TEMPLATE_CONTEXT)                      │
│  ─────────────────────────────────────────────────────────────────────────  │
│  Cada lens recebe:                                                          │
│  - CONFIG_CONTEXT (idioma, tom)                                             │
│  - TEMPLATE_CONTEXT (estrutura esperada)                                    │
│                                                                             │
│  methodology-distiller:                                                     │
│    → Extrair passos seguindo skeleton do template                           │
│    → Respeitar proportions definidas                                        │
│                                                                             │
│  framework-crystallizer:                                                    │
│    → Criar componentes alinhados com slots                                  │
│    → Incluir elementos required_elements                                    │
│                                                                             │
│  insight-miner:                                                             │
│    → Estruturar insights conforme fluxo do template                         │
│    → Adicionar meta-reflexoes se template requer                            │
│                                                                             │
│  content-alchemist:                                                         │
│    → Gerar ideias seguindo tone_distribution                                │
│    → Respeitar hooks e fechamentos do template                              │
│                                                                             │
│  PASSO 10: G2 - EXTRACTION QUALITY (com template compliance)                │
│  ─────────────────────────────────────────────────────────────────────────  │
│  Alem de yield, verificar:                                                  │
│  - Slots preenchidos?                                                       │
│  - Proporcoes respeitadas?                                                  │
│  - Elementos obrigatorios presentes?                                        │
│                                                                             │
│  PASSO 11: P3 - SYNTHESIZE (knowledge-weaver)                               │
│  ─────────────────────────────────────────────────────────────────────────  │
│  Conectar artefatos respeitando template                                    │
│                                                                             │
│  PASSO 12: P4 - CRYSTALLIZE (vault-engineer)                                │
│  ─────────────────────────────────────────────────────────────────────────  │
│  Gerar arquivos com estrutura do template                                   │
│                                                                             │
│  PASSO 13: VALIDATOR (anatomista-validator)                                 │
│  ─────────────────────────────────────────────────────────────────────────  │
│  Validar cada artefato contra template:                                     │
│  - compliance_score >= 85%?                                                 │
│  - Violacoes criticas?                                                      │
│  - Sugestoes de melhoria                                                    │
│                                                                             │
│  PASSO 14: G3 - VAULT OUTPUT (com validation report)                        │
│  ─────────────────────────────────────────────────────────────────────────  │
│  Incluir compliance_score no report                                         │
│                                                                             │
│  PASSO 15: P5 - DELIVER + STATE UPDATE                                      │
│  ─────────────────────────────────────────────────────────────────────────  │
│  Mostrar summary com:                                                       │
│  - Template usado                                                           │
│  - Compliance score                                                         │
│  - Artefatos gerados                                                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Integracao com Meta-Learning

### Pattern Harvester + ANATOMISTA

```yaml
PATTERN_ANATOMISTA_INTEGRATION:

  pattern_detection:
    trigger: "Match score < 50% para todos templates"
    interpretation: "Padrao estrutural NOVO detectado"
    action:
      - Criar PAT-STRUCT-* (pattern estrutural)
      - Recomendar /dissect para popular KB

  pattern_evolution:
    trigger: "Mesmo template usado 5+ vezes"
    interpretation: "Template consolidado"
    action:
      - Validar eficacia do template
      - Sugerir refinamentos baseados em uso

  cross_learning:
    trigger: "Anatomia similar a padrao de conteudo existente"
    interpretation: "Conexao estrutura-conteudo"
    action:
      - Criar conexao PAT-* ↔ ANAT-*
      - Enriquecer knowledge graph
```

### System Reflector + ANATOMISTA

```yaml
REFLECTOR_ANATOMISTA_INTEGRATION:

  structural_learning:
    question: "Que estruturas produzem melhores artefatos?"
    data_sources:
      - compliance_scores por template
      - user_feedback por estrutura
      - vault_health por tipo de artefato
    output: "EL-STRUCT-* (learning estrutural)"

  template_effectiveness:
    question: "Quais templates sao mais efetivos?"
    metrics:
      - usage_count
      - avg_compliance_score
      - user_satisfaction
    output: "Ranking de templates por efetividade"
```

---

## Estrutura de Pastas (Atualizada)

```
cognitive-refinery/
├── 25-anatomies/                    # Anatomias extraidas
│   ├── _index.md                    # MOC de anatomias
│   ├── ANAT-20251110-001.md         # Caderno Leonardo
│   ├── ANAT-20251111-002.md         # Artigo Educacional
│   ├── ANAT-YYYYMMDD-SEQ.md         # Novas anatomias
│   └── EXTERNAL-VERSION.md          # Tracking
│
├── 26-structural-templates/         # Templates parametrizados
│   ├── _index.md                    # MOC de templates
│   ├── TPL-EDUC-TRANS-001.yaml      # Artigo Educacional
│   ├── TPL-OBSERV-META-001.yaml     # Caderno Observacional
│   └── TPL-[TYPE]-YYYYMMDD-SEQ.yaml # Novos templates
│
├── agents/
│   ├── anatomista-dissector.md      # NOVO
│   ├── anatomista-abstraidor.md     # NOVO
│   ├── anatomista-matcher.md        # NOVO
│   ├── anatomista-aplicador.md      # NOVO
│   ├── anatomista-validator.md      # NOVO
│   └── ...
│
├── .claude/commands/AURUM/tasks/
│   ├── dissect.md                   # EXISTE
│   ├── abstract.md                  # NOVO
│   ├── create-template.md           # NOVO
│   ├── list-templates.md            # NOVO
│   ├── view-template.md             # NOVO
│   ├── search-templates.md          # NOVO
│   ├── match-template.md            # NOVO
│   ├── apply-template.md            # NOVO
│   ├── transform.md                 # NOVO
│   ├── validate-structure.md        # NOVO
│   └── refine.md                    # ATUALIZAR (MODE_3)
```

---

## Metricas de Sucesso

```yaml
SUCCESS_METRICS:

  KB_population:
    target: "10+ anatomias, 10+ templates"
    measurement: "Glob count"

  template_usage:
    target: "50%+ extracoes usando template"
    measurement: "STATE.yaml tracking"

  compliance_improvement:
    target: "+40% consistencia estrutural"
    baseline: "68% (baseline-metrics-20260129.md)"
    target_score: "95%"
    measurement: "avg compliance_score"

  user_satisfaction:
    target: "Usuario prefere MODE_3 para docs complexos"
    measurement: "Feedback qualitativo"

  learning_integration:
    target: "5+ PAT-STRUCT-* detectados"
    measurement: "Glob 60-meta-learning/patterns/PAT-STRUCT-*"
```

---

## Implementacao Faseada

### Phase 1: Foundation (FEITO)
- [x] Pasta 25-anatomies/
- [x] Pasta 26-structural-templates/
- [x] /dissect command
- [x] 2 anatomias importadas
- [x] G-MODE gate (FULL/LITE)

### Phase 2: Abstraction (PROXIMO)
- [ ] Agent anatomista-abstraidor
- [ ] /abstract command
- [ ] /create-template command
- [ ] Converter ANAT-* existentes em TPL-*

### Phase 3: Matching
- [ ] Agent anatomista-matcher
- [ ] /list-templates command
- [ ] /match-template command
- [ ] Scoring 5-dimensional

### Phase 4: Application
- [ ] Agent anatomista-aplicador
- [ ] /apply-template command
- [ ] /transform command
- [ ] TEMPLATE_CONTEXT propagation

### Phase 5: Validation
- [ ] Agent anatomista-validator
- [ ] /validate-structure command
- [ ] Compliance scoring
- [ ] Integration with G3

### Phase 6: Full Integration
- [ ] MODE_3_TRANSFER em refine.md
- [ ] MODE_4_GENESIS em refine.md
- [ ] Meta-learning integration
- [ ] Documentation update

---

## Riscos e Mitigacoes

| Risco | Probabilidade | Impacto | Mitigacao |
|-------|---------------|---------|-----------|
| Over-engineering | Alta | Alto | Implementar faseado, testar cada phase |
| KB vazia | Media | Alto | Popular KB antes de usar matching |
| Templates rigidos | Media | Medio | Slots flexiveis, adaptation notes |
| Complexidade para usuario | Media | Alto | Defaults inteligentes, G-MODE claro |
| Performance | Baixa | Medio | Caching de templates, lazy loading |

---

## Approval Checklist

- [ ] Dream Team review
- [ ] Usuario aprova arquitetura
- [ ] Usuario aprova fases de implementacao
- [ ] Baseline metrics confirmadas
- [ ] Rollback plan definido

---

*PRD-005 - ANATOMISTA Full Integration*
*"Excelencia estrutural e conhecimento transferivel"*
