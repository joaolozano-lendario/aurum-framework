---
id: FWK-20260129-010-T
type: framework
title: "Caderno de Observacoes: A Taxonomia das Memorias"
source: "CoALA Paper (arXiv 2309.02427)"
source_type: academic_paper
source_url: "https://arxiv.org/abs/2309.02427"
source_author: "Sumers et al."
extracted_by: framework-crystallizer
extraction_date: 2026-01-29
extraction_id: EXT-20260129-003
transformation: "TRANSFER from ANAT-20251110-001"
anatomy_applied: "Caderno Leonardo - Espiral Meta-Reflexivo"
confidence: high
tags:
  - "#type/framework"
  - "#domain/memory-systems"
  - "#domain/cognitive-architecture"
  - "#anatomy/caderno-leonardo"
  - "#transformed"
related:
  - "[[FWK-20260129-009]]"
  - "[[INS-20260129-020]]"
  - "[[MTH-20260129-009]]"
status: refined
---

# Caderno de Observacoes: A Taxonomia das Memorias em Agentes

> *"Hoje observo um fenomeno curioso: agentes LLM que 'esquecem' tudo entre conversas. Por que? A resposta esta em entender que tipos de memoria existem - e quais estao faltando."*

---

## MAPA DESTE CADERNO

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                    ESCALAS DE OBSERVACAO                                    │
│                    ═════════════════════                                    │
│                                                                             │
│    MACRO                                                                    │
│      │                                                                      │
│      └── Por que memorias importam para agentes?                           │
│              │                                                              │
│              └── MESO                                                       │
│                    │                                                        │
│                    └── Quais tipos de memoria existem?                      │
│                            │                                                │
│                            └── MICRO                                        │
│                                  │                                          │
│                                  └── Como cada tipo funciona?               │
│                                          │                                  │
│                                          └── META                           │
│                                                │                            │
│                                                └── O que aprendo           │
│                                                    sobre memorias          │
│                                                    observando memorias?    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## SECAO 1: VISAO PANORAMICA - O PROBLEMA DA AMNESIA

### Observacao Inicial

Agentes LLM sofrem de uma condicao curiosa: **amnesia conversacional**.

```
CONVERSA 1                          CONVERSA 2
═══════════════                     ═══════════════

User: Meu nome e {{OWNER_NAME}}.              User: Qual e meu nome?
AI:   Prazer, {{OWNER_NAME}}!                 AI:   Nao sei. Nao me disse.

        ┌───────────┐
        │ RESET     │
        │ TOTAL     │
        └───────────┘
              ↑
      Entre conversas,
      TUDO e esquecido
```

[OBSERVACAO PRIMARIA]
O modelo "sabe" trilhoes de coisas do pre-treinamento, mas esquece o que voce disse 5 minutos atras. Por que?

> [ANOTACAO MARGINAL]
> Isso me lembra o caso de H.M. - o paciente neurologico que, apos cirurgia, perdeu a capacidade de formar novas memorias. Ele lembrava do passado distante, mas nao do presente. LLMs tem o problema INVERSO: lembram do passado distante (treinamento) mas nao do passado recente (conversa anterior).

### O Insight do CoALA

O paper CoALA propoe que agentes precisam de **multiplos sistemas de memoria**, assim como humanos:

```
CEREBRO HUMANO                      AGENTE LLM (bem projetado)
══════════════                      ══════════════════════════

Memoria de Trabalho                 Context Window
(o que esta ativo agora)            (tokens atuais)

Memoria Episodica                   Logs de Conversas
(eventos vividos)                   (historico estruturado)

Memoria Semantica                   Knowledge Base / RAG
(fatos e conceitos)                 (documentos indexados)

Memoria Procedural                  Tools / Skills / Code
(como fazer coisas)                 (funcoes executaveis)
```

> [INSIGHT EMERGENTE]
> A amnesia de LLMs nao e um bug do modelo - e uma AUSENCIA DE ARQUITETURA. O modelo tem capacidade de processar memoria, mas ninguem IMPLEMENTOU os sistemas de armazenamento.

---

## SECAO 2: OS QUATRO TIPOS DE MEMORIA

### 2.1 Working Memory (Memoria de Trabalho)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  WORKING MEMORY = CONTEXT WINDOW                                            │
│                                                                             │
│  ┌─────────────────────────────────────────────────────────────────────┐   │
│  │                                                                     │   │
│  │  [System Prompt] [User Message] [Retrieved Docs] [Prev Response]   │   │
│  │                                                                     │   │
│  │              ════════════════════════════════════                   │   │
│  │                    LIMITADO (ex: 128k tokens)                       │   │
│  │                                                                     │   │
│  └─────────────────────────────────────────────────────────────────────┘   │
│                                                                             │
│  CARACTERISTICAS:                                                           │
│  • Volatil (desaparece apos request)                                       │
│  • Limitada (context window finita)                                        │
│  • Hub central (tudo passa por aqui)                                       │
│  • Alta velocidade (acesso imediato)                                       │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

[OBSERVACAO PRIMARIA]
A working memory e o "palco" onde o LLM trabalha. Tudo que ele "ve" em um momento esta aqui. E também o gargalo principal.

> [ANOTACAO MARGINAL]
> Interessante: humanos tambem tem working memory limitada (famosos "7 +/- 2" items de Miller). A diferenca e que LLMs tem 128k tokens - muito mais capacidade bruta, mas SEM os mecanismos de compressao e priorizacao que humanos tem.

### 2.2 Episodic Memory (Memoria Episodica)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  EPISODIC MEMORY = LOGS DE EXPERIENCIA                                     │
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────┐     │
│  │                                                                   │     │
│  │  Session 1: 2026-01-29 14:30                                     │     │
│  │  ├── User asked about X                                          │     │
│  │  ├── I responded with Y                                          │     │
│  │  └── Outcome: Success                                            │     │
│  │                                                                   │     │
│  │  Session 2: 2026-01-29 15:45                                     │     │
│  │  ├── User asked about Z                                          │     │
│  │  ├── I tried approach A (failed)                                 │     │
│  │  ├── I tried approach B (success)                                │     │
│  │  └── Learning: B > A for this type of problem                    │     │
│  │                                                                   │     │
│  └───────────────────────────────────────────────────────────────────┘     │
│                                                                             │
│  CARACTERISTICAS:                                                           │
│  • Persistente (sobrevive a sessoes)                                       │
│  • Sequencial (ordenada por tempo)                                         │
│  • Autobiografica (sobre as proprias experiencias)                         │
│  • Recuperavel (pode ser buscada e carregada)                              │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

[OBSERVACAO PRIMARIA]
Memoria episodica guarda "o que aconteceu". E a base para aprendizado de experiencias passadas.

> [PARA O SISTEMA]
> No AURUM, os learning logs (EL-*) funcionam como memoria episodica. Cada extracao gera um log que pode ser consultado depois. O system-reflector e o agent que "recupera" essa memoria.

### 2.3 Semantic Memory (Memoria Semantica)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  SEMANTIC MEMORY = KNOWLEDGE BASE                                           │
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────┐     │
│  │                                                                   │     │
│  │  FATOS GERAIS (nao ligados a eventos especificos):               │     │
│  │                                                                   │     │
│  │  • "Python e uma linguagem de programacao"                       │     │
│  │  • "O cliente X prefere comunicacao formal"                      │     │
│  │  • "Metodologia Y consiste em 5 passos: ..."                    │     │
│  │  • "Framework Z resolve problemas do tipo W"                     │     │
│  │                                                                   │     │
│  │  Implementacoes:                                                 │     │
│  │  ├── Vector databases (embeddings)                               │     │
│  │  ├── Knowledge graphs (entidades + relacoes)                     │     │
│  │  └── Structured documents (markdown, YAML)                       │     │
│  │                                                                   │     │
│  └───────────────────────────────────────────────────────────────────┘     │
│                                                                             │
│  CARACTERISTICAS:                                                           │
│  • Declarativa (fatos e conceitos)                                         │
│  • Atemporal (nao ligada a eventos)                                        │
│  • Inferencial (pode derivar novos fatos)                                  │
│  • Indexada (busca por similaridade ou estrutura)                          │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

[OBSERVACAO PRIMARIA]
Memoria semantica guarda "o que se sabe" - fatos, conceitos, relacoes. E descontextualizada de quando/onde foi aprendida.

> [ANOTACAO MARGINAL]
> O vault do AURUM E a memoria semantica do sistema. Metodologias, frameworks, insights - todos sao fatos semanticos extraidos e armazenados. O Obsidian com links bidirecional funciona como um knowledge graph.

### 2.4 Procedural Memory (Memoria Procedural)

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  PROCEDURAL MEMORY = SKILLS / CODE / TOOLS                                  │
│                                                                             │
│  ┌───────────────────────────────────────────────────────────────────┐     │
│  │                                                                   │     │
│  │  "COMO fazer coisas" (nao apenas "O QUE saber"):                 │     │
│  │                                                                   │     │
│  │  • function extract_methodology(source):                         │     │
│  │      # codigo que sabe COMO extrair                              │     │
│  │                                                                   │     │
│  │  • PROMPT para agent:                                            │     │
│  │      "Voce e um extrator. Siga estes passos: ..."               │     │
│  │      # instrucoes que definem COMO agir                          │     │
│  │                                                                   │     │
│  │  • Tool: Read, Write, Edit, Glob, Grep                          │     │
│  │      # capacidades executaveis                                   │     │
│  │                                                                   │     │
│  └───────────────────────────────────────────────────────────────────┘     │
│                                                                             │
│  CARACTERISTICAS:                                                           │
│  • Executavel (pode ser rodado)                                            │
│  • Implicita (dificil de verbalizar)                                       │
│  • Automatizada (nao requer reflexao consciente)                           │
│  • ARRISCADA de modificar (bugs podem ser criticos)                        │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

[OBSERVACAO PRIMARIA]
Memoria procedural guarda "como fazer". Inclui skills, codigo, e comportamentos automatizados.

> [INSIGHT EMERGENTE]
> Os agents do AURUM (agents/*.md) sao memoria procedural! Cada agent define COMO processar um tipo de input. Modificar um agent e modificar memoria procedural - por isso precisa de PRDs e cuidado.

---

## SECAO 3: A INTERACAO ENTRE MEMORIAS

### O Hub Central

```
                         FLUXO DE INFORMACAO
                         ═══════════════════

                    ┌─────────────────────────┐
     ┌──────────────┤   WORKING MEMORY        ├──────────────┐
     │              │   (Context Window)      │              │
     │              │                         │              │
     │              │   ┌───────────────┐     │              │
     │              │   │ Current Input │     │              │
     │              │   │ Retrieved KB  │     │              │
     │              │   │ Active Plans  │     │              │
     │              │   │ LLM Output    │     │              │
     │              │   └───────────────┘     │              │
     │              └────────────┬────────────┘              │
     │                           │                           │
     │                           │                           │
     ▼                           ▼                           ▼
┌─────────┐              ┌───────────────┐              ┌─────────┐
│EPISODIC │◄────────────►│   REASONING   │◄────────────►│SEMANTIC │
│ MEMORY  │              │   (LLM Core)  │              │ MEMORY  │
│         │              └───────┬───────┘              │         │
│ (logs)  │                      │                      │  (KB)   │
└─────────┘                      │                      └─────────┘
                                 │
                                 ▼
                         ┌───────────────┐
                         │  PROCEDURAL   │
                         │    MEMORY     │
                         │              │
                         │  (tools/code) │
                         └───────────────┘
```

> [META-OBSERVACAO]
> Este diagrama revela algo: Working Memory e o GARGALO. Tudo passa por ela. Se a working memory e limitada (128k tokens), entao o sistema todo e limitado pela capacidade de trazer informacao relevante para ela.

### Tabela de Comparacao

| Aspecto | Working | Episodic | Semantic | Procedural |
|---------|---------|----------|----------|------------|
| **Duracao** | Request | Sessoes | Permanente | Permanente |
| **Conteudo** | Tokens atuais | Eventos vividos | Fatos gerais | Skills/codigo |
| **Acesso** | Imediato | Retrieval | Retrieval | Execucao |
| **Update** | Automatico | Append | Write | Code change |
| **Risco de update** | Nenhum | Baixo | Medio | ALTO |
| **AURUM impl** | Context | 60-meta-learning/logs | 20-24/* vault | agents/*.md |

> [ANOTACAO MARGINAL]
> Olhando essa tabela, percebo que o AURUM ja implementa os 4 tipos de memoria! Nao era consciente disso quando foi projetado, mas a estrutura emergiu naturalmente. Isso valida o design.

---

## SECAO 4: META-REFLEXAO

### O Que Estou Aprendendo

> [META-OBSERVACAO]
> Ao estudar sistemas de memoria, estou usando... minha propria memoria.
>
> - Working memory: este contexto de conversa
> - Episodic: lembrancas de estudos anteriores sobre cognição
> - Semantic: conceitos de neurociência e CS que conheço
> - Procedural: habilidade de estruturar observações (este formato de caderno)
>
> A recursão é vertiginosa: estou usando memorias para estudar memorias.

### Perguntas Emergentes

> [PERGUNTA EMERGENTE]
> Se working memory é o gargalo, como otimizar o que entra nela? O AURUM usa "handoffs estruturados" - isso é uma forma de comprimir informacao para caber na working memory?

> [PERGUNTA EMERGENTE]
> Existe uma "taxa de transferencia" otima entre memoria semantica e working memory? Trazer muito = overflow. Trazer pouco = contexto insuficiente.

> [PERGUNTA EMERGENTE]
> Se modificar memoria procedural (agents) é arriscado, deveríamos ter "testes unitários" para agents? Como testar se uma mudança de agent quebra comportamento esperado?

---

## SINTESE FINAL

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│  FRAMEWORK: TAXONOMIA DE MEMORIA PARA AGENTES LLM                          │
│  ═══════════════════════════════════════════════════════════════════════   │
│                                                                             │
│  ┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌──────────┐  │
│  │   WORKING   │     │  EPISODIC   │     │  SEMANTIC   │     │PROCEDURAL│  │
│  │   MEMORY    │     │   MEMORY    │     │   MEMORY    │     │  MEMORY  │  │
│  ├─────────────┤     ├─────────────┤     ├─────────────┤     ├──────────┤  │
│  │ Context     │     │ Logs        │     │ Knowledge   │     │ Skills   │  │
│  │ Window      │     │ Historico   │     │ Base        │     │ Code     │  │
│  │             │     │             │     │             │     │ Tools    │  │
│  ├─────────────┤     ├─────────────┤     ├─────────────┤     ├──────────┤  │
│  │ Volatil     │     │ Persistente │     │ Persistente │     │Persistente│ │
│  │ Imediato    │     │ Append-only │     │ Read/Write  │     │ Executavel│ │
│  │ Limitado    │     │ Sequencial  │     │ Indexado    │     │ ARRISCADO│  │
│  └─────────────┘     └─────────────┘     └─────────────┘     └──────────┘  │
│         │                   │                   │                  │       │
│         └───────────────────┼───────────────────┼──────────────────┘       │
│                             │                   │                          │
│                             ▼                   ▼                          │
│                    ┌───────────────────────────────────┐                   │
│                    │  WORKING MEMORY = HUB CENTRAL     │                   │
│                    │  Tudo passa por aqui              │                   │
│                    │  Gargalo do sistema               │                   │
│                    └───────────────────────────────────┘                   │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

> [PARA O SISTEMA]
> **Aplicacao ao AURUM:**
>
> | Tipo | Implementacao AURUM | Responsavel |
> |------|---------------------|-------------|
> | Working | Prompts de agents | refinery-maestro |
> | Episodic | 60-meta-learning/logs/ | system-reflector |
> | Semantic | 20-24/* artifacts, vault | knowledge-weaver |
> | Procedural | agents/*.md, tools | vault-engineer |
>
> O sistema já implementa a taxonomia CoALA. Validação empirica do design.

---

*Caderno de Observacoes - Taxonomia de Memorias*
*Anatomia aplicada: Caderno Leonardo - Espiral Meta-Reflexivo (ANAT-20251110-001)*
*Transformado por: AURUM Cognitive Refinery | TRANSFER mode | 2026-01-29*
