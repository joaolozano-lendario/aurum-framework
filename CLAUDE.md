# COGNITIVE REFINERY - AURUM v3.5.0 "NATIVE INTELLIGENCE DISTRIBUTION"

> **Organismo Cognitivo Vivo** - Extrai, normaliza, aprende, evolui, documenta e EXPORTA. O repo git E o vault Obsidian.
> **Your Personal Knowledge System** - Conhecimento geral + contexto exclusivo {{ORGANIZATION}}.
> **7-Layer Cognitive Architecture** - 40 state-of-art agents with ~120k words of cognitive depth.
> **ANATOMISTA Integration** - Analise estrutural opcional com G-MODE gate (FULL/LITE mode).
> **Native Intelligence Distribution** - Pills, Lenses, Skills, Asteroids with Dual Output via Squad Gamma (PRD-009).

```
╔═══════════════════════════════════════════════════════════════════════════════╗
║                                                                               ║
║     █████╗ ██╗   ██╗██████╗ ██╗   ██╗███╗   ███╗                             ║
║    ██╔══██╗██║   ██║██╔══██╗██║   ██║████╗ ████║                             ║
║    ███████║██║   ██║██████╔╝██║   ██║██╔████╔██║                             ║
║    ██╔══██║██║   ██║██╔══██╗██║   ██║██║╚██╔╝██║                             ║
║    ██║  ██║╚██████╔╝██║  ██║╚██████╔╝██║ ╚═╝ ██║                             ║
║    ╚═╝  ╚═╝ ╚═════╝ ╚═╝  ╚═╝ ╚═════╝ ╚═╝     ╚═╝                             ║
║                                                                               ║
║                    C O G N I T I V E   R E F I N E R Y                       ║
║                         "Organismo Cognitivo Vivo"                           ║
║                                                                               ║
╚═══════════════════════════════════════════════════════════════════════════════╝
```

**Versao:** 3.5.0 | **Codenome:** AURUM | **Edicao:** NATIVE INTELLIGENCE DISTRIBUTION | **Owner:** {{OWNER_NAME}}

**See Also:** [[00-system/CHANGELOG]] | [[00-system/QUICKSTART]]

---

## PRIMEIRA ACAO EM QUALQUER SESSAO

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│   1. LER:       STATE.yaml                                                  │
│   2. RODAR:     /AURUM:tasks:run-routine (Session)                          │
│   3. VERIFICAR: pendencias e vault health                                   │
│   4. CONTINUAR: ultima operacao ou novo /AURUM:tasks:refine                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Pipeline de Extracao Visual

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                    EXTRACTION PIPELINE v3.1 (with G-MODE)                   │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│   INPUT                                                                     │
│     │                                                                       │
│     ├──► [1.1] Read STATE.yaml                                              │
│     ├──► [1.2] Read config.yaml → CONFIG_CONTEXT                            │
│     ├──► [1.3] Get user input                                               │
│     │                                                                       │
│     ▼                                                                       │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ G-MODE: ANATOMISTA MODE SELECTION (NEW v3.1)                        │   │
│   │   User chooses: [FULL] With ANATOMISTA  OR  [LITE] Direct extract   │   │
│   │   If FULL: Run 6-layer analysis → STRUCTURAL_CONTEXT                │   │
│   │   If LITE: STRUCTURAL_CONTEXT = null                                │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│     │                                                                       │
│     ▼                                                                       │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ P0: INTAKE                          Agent: source-decoder           │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│     │                                                                       │
│     │ ══════════════════════════════════════════════════════════════════    │
│     │ ║ HANDOFF: HO-sd-rm (now with CONFIG_CONTEXT + STRUCTURAL_CONTEXT)║   │
│     │ ║ payload: {normalized.md, density_score, config_context, mode}   ║   │
│     │ ══════════════════════════════════════════════════════════════════    │
│     │                                                                       │
│     ▼                                                                       │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ G0: SOURCE VALIDATION               density >= 5? or ask user       │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│     │                                                                       │
│     ▼                                                                       │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ P1: DECODE                          Agent: refinery-maestro         │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│     │                                                                       │
│     │ ══════════════════════════════════════════════════════════════════    │
│     │ ║ HANDOFF: HO-rm-lenses                                          ║    │
│     │ ║ payload: {routing_plan, lenses[], threshold, estimated_yield}  ║    │
│     │ ══════════════════════════════════════════════════════════════════    │
│     │                                                                       │
│     ▼                                                                       │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ G1: ROUTING APPROVAL                user approves extraction plan   │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│     │                                                                       │
│     ▼                                                                       │
│   ┌─────────────────────────────────────────────────────────────────────┐   │
│   │ P2: EXTRACT (PARALLEL)              4 Lenses via Task tool          │   │
│   │   ┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐           │   │
│   │   │methodology│ │ framework │ │  insight  │ │  content  │           │   │
│   │   │ distiller │ │crystallize│ │   miner   │ │ alchemist │           │   │
│   │   └─────┬─────┘ └─────┬─────┘ └─────┬─────┘ └─────┬─────┘           │   │
│   │         └─────────────┴───────┬─────┴─────────────┘                 │   │
│   │                               ▼                                     │   │
│   │                    ┌──────────────────────┐                         │   │
│   │                    │ AGGREGATOR (maestro) │                         │   │
│   │                    └──────────────────────┘                         │   │
│   └─────────────────────────────────────────────────────────────────────┘   │
│     │                                                                       │
│     ▼                                                                       │
│   G2 ──► P3 (knowledge-weaver) ──► P4 (vault-engineer) ──► G3 ──► P5       │
│                                                                             │
│   P5: DELIVER + STATE UPDATE                                                │
│   ─────────────────────────────────────────────────────────────────────     │
│   • Update STATE.yaml (metrics, last_action)                                │
│   • Log to 40-meta/extraction-log.md                                        │
│   • Trigger POST-EXTRACTION hook (normalize, reflect)                       │
│   • Present summary to user                                                 │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## Protocolo de Handoff

> **Lei L07:** Rastrear tudo. Toda decisao reconstruivel.

```yaml
handoff:
  id: "HO-{from_agent}-{to_agent}-{timestamp}"
  from_agent: "{agent name}"
  to_agent: "{agent name}"
  phase_transition: "P{n} → P{n+1}"
  extraction_id: "{EXT-YYYYMMDD-SEQ}"
  payload:
    files: [...]
    metrics: {...}
  gate_result:
    gate: "G{n}"
    decision: "PASS | FAIL | PARTIAL"
    reason: "{justificativa}"
  timestamp: "{ISO timestamp}"
```

**Handoffs sao logados em:** `40-meta/handoff-log.md`

---

## Gates Executaveis

> **Lei L01:** Fidelidade acima de tudo. Gates garantem qualidade.

| Gate | Pergunta | Criterio | Acao se Falhar |
|------|----------|----------|----------------|
| **G0** | Input vale processar? | density >= 5 | AskUser |
| **G1** | Plano correto? | User aprova | Ajustar/cancelar |
| **G2** | Qualidade suficiente? | yield >= threshold | Parcial/retry |
| **G3** | Vault output valido? | Todos checks passam | Auto-fix/report |
| **GN0** | Scope valido? | Non-empty, standards loaded | Abort |
| **GN1** | Fixes aplicados? | Auto + approved done | Report partial |
| **GN2** | Report completo? | Score calculado | Flag |
| **GML0** | Dados suficientes? | >= 1 operacao, logs | Abort |
| **GML1** | Padrao validado? | 3+ observacoes | Insufficient data |
| **GE0** | Factivel e alinhado? | Tech OK, Laws OK | Abort/modify |
| **GE1** | PRD completo? | Todas secoes, evidence | Iterate |
| **GD0** | Docs scope valido? | Target exists | Abort |
| **GD1** | Geracao OK? | Files created | Report errors |
| **GD2** | Qualidade OK? | Coverage >= target | Flag gaps |
| **DM-G0** | Sources validas? | URLs acessiveis, scope OK | Abort/adjust |
| **DM-G1** | Plano de mining OK? | User aprova targets | Ajustar/cancelar |
| **DM-G2** | Harvest quality? | yield >= threshold | Partial/retry |
| **DM-G3** | Synthesis completa? | Cross-source OK | Report gaps |
| **GP0** | Input valido para packaging? | Artifact exists, confidence OK | Reject |
| **GS0** | Sub-routing correto? | INS/FWK classificado (PILL or LENS) | Default to primary |
| **GN0** | Native output valido? | .md gerado, fidelidade OK | Retry/fix |
| **GP1** | Package quality OK? | Schema valid, payload limits OK | Reject/fix |

---

## 8 Modulos do Sistema

### 1. EXTRACTION (Squad Alpha)
```
Pipeline: P0 → G0 → P1 → G1 → P2(parallel) → G2 → P3 → P4 → G3 → P5
Agents:   source-decoder → refinery-maestro → 4 lenses → knowledge-weaver → vault-engineer
Output:   Artifacts em 20-24/, STATE.yaml atualizado
```

### 2. NORMALIZER (Squad Omega)
```
Pipeline: N0 → GN0 → N1 → N2 → GN1 → N3 → GN2 → N4
Agents:   vault-normalizer + schema-enforcer + link-auditor
Trigger:  Auto (post-extract), Manual, Weekly, Pre-synthesis
```

### 3. META-LEARNING (Squad Sigma)
```
Pipeline: ML0 → ML1 → GML0 → ML2 → ML3 → GML1
Agents:   system-reflector + pattern-harvester
Output:   Learning logs (EL-*), Patterns (PAT-*)
```

### 4. EVOLUTION (Squad Phoenix)
```
Pipeline: E0 → E1 → GE0 → E2 → GE1
Agents:   evolution-architect + system-reflector
Output:   PRDs em 70-evolution/prds/, ROADMAP, CHANGELOG
```

### 5. DOCUMENTOR (Squad Delta)
```
Pipeline: D0 → GD0 → D1 → D2 → GD1 → D3 → D4 → GD2
Agents:   doc-architect + doc-auditor + doc-scribe
Output:   Living documentation em 90-docs/
```

### 6. ACADEMIA LENDARIA (Squad Epsilon)
```
Pipeline: AL-P0 → AL-G0(classify) → AL-P1 → AL-P2 → AL-P3 → AL-P4(TODO sync)
Agents:   refinery-maestro (AL context) + templates
Output:   AL/ namespace, TODO.md atualizado
```

### 7. DEEP MINER (Squad Zeta)
```
Pipeline: DM-P0 → DM-G0 → DM-P1 → DM-G1 → DM-P2(parallel) → DM-G2 → DM-P3 → DM-P4 → DM-G3 → DM-P5
Agents:   discovery-scout + harvest-collector (+ reuses Alpha squad)
Output:   Mining reports, cross-source synthesis
```

### 8. PACKAGING (Squad Gamma) - PRD-009
```
Pipeline: GP0 → GS0(sub-routing) → P6(parallel pill-forge|lens-crafter|skill-smith|asteroid-belt) → P6-RENDER(format-renderer) → GN0 → GP1
Agents:   export-maestro + pill-forge + lens-crafter + skill-smith + asteroid-belt + format-renderer
Output:   Pills (30-pills/), Lenses (33-lenses/), Skills (31-skills/), Asteroids (32-asteroids/) + Native .md + Slash Commands
Trigger:  Manual (/package, /create-pill, /create-lens, /create-skill, /render-native), opt-in post-/refine
```

---

## 52 Comandos Disponiveis (TODOS EXECUTAVEIS)

> **IMPORTANTE:** Todos os comandos sao LIVE - usam ferramentas reais e produzem resultados concretos.

### Quick Commands (3)
| Comando | Descricao |
|---------|-----------|
| `/refine` | Alias para /AURUM:tasks:refine |
| `/find` | Busca inteligente no vault |
| `/status` | Status rapido do sistema |

### Por Modulo
| Modulo | Comandos |
|--------|----------|
| Extraction | refine, extract, synthesize |
| Normalizer | normalize, audit-vault, validate-schema, check-links, fix-links |
| Meta-Learning | reflect, harvest-patterns, show-patterns, show-learnings |
| Evolution | propose-evolution, review-prds, implement-prd |
| Documentor | generate-docs, audit-docs, show-docs, index-docs, version-docs, export-docs |
| {{ORGANIZATION}} | al-refine, al-reuniao, al-oferta, al-live-alan, al-tasks, al-browse, al-status |
| Deep Miner | deep-mine, mine-status, mine-resume |
| Packaging | package, create-pill, create-lens, create-skill, render-native, package-status |
| System | run-routine, check-status, browse-vault, list-extractions, show-extraction, configure |

### Agents (10 stubs)
```
/AURUM:agents:{refinery-maestro|source-decoder|methodology-distiller|framework-crystallizer|insight-miner|content-alchemist|knowledge-weaver|system-reflector|discovery-scout|harvest-collector}
```

---

## 40 Agents - 7-Layer Cognitive Architecture

> **Dream Team Engine v1.0.0** - ~120,000 words of cognitive depth
> **40+ Thought Leaders Embedded**: Tiago Forte, Charlie Munger, Daniel Kahneman, Gary Klein, Christopher Alexander, Nassim Taleb, and more.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                          7-LAYER ARCHITECTURE                               │
├─────────────────────────────────────────────────────────────────────────────┤
│  Layer 1: Knowledge Substrate    - What the agent KNOWS                     │
│  Layer 2: Cognitive Processing   - HOW the agent THINKS                     │
│  Layer 3: Execution Capabilities - HOW the agent ACTS                       │
│  Layer 4: Personality Calibration - WHO the agent IS                        │
│  Layer 5: Context Adaptation     - WHEN the agent ADJUSTS                   │
│  Layer 6: Meta-Cognitive Awareness - Self-observation, bias detection       │
│  Layer 7: Knowledge Base Integration - Cross-agent knowledge, handoffs      │
└─────────────────────────────────────────────────────────────────────────────┘
```

| Squad | Agents | Commander |
|-------|--------|-----------|
| **Alpha** (Extraction) | source-decoder, methodology-distiller, framework-crystallizer, insight-miner, content-alchemist, knowledge-weaver, vault-engineer | refinery-maestro |
| **Omega** (Normalizer) | normalizer, schema-enforcer, link-auditor | normalizer |
| **Sigma** (Meta-Learning) | pattern-harvester, system-reflector, reflexion-engine | pattern-harvester |
| **Phoenix** (Evolution) | evolution-architect | evolution-architect |
| **Delta** (Documentation) | doc-architect, doc-auditor, doc-scribe, log-chronicler | doc-architect |
| **Gamma** (Output Engine) | export-maestro, pill-forge, lens-crafter, skill-smith, asteroid-belt, format-renderer | export-maestro |
| **Zeta** (Deep Miner) | discovery-scout, harvest-collector + 12 mind clones | mine-chief |

---

## Estrutura do Vault (Git = Obsidian)

```
AURUM-VAULT/
├── 00-inbox/                  # Raw inputs (conhecimento geral)
├── 20-methodologies/          # Metodologias extraidas (MTH-*)
├── 21-frameworks/             # Frameworks cristalizados (FWK-*)
├── 22-insights/               # Principios minerados (INS-*)
├── 23-content-ideas/          # Ideias de conteudo (CTI-*)
├── 24-connections/            # Conexoes sintetizadas (CON-*)
├── 25-anatomies/              # Analises estruturais (ANATOMISTA)
├── 30-pills/                  # Knowledge Pills (PILL-*)
├── 31-skills/                 # Knowledge Skills (SKILL-*)
├── 32-asteroids/              # Knowledge Asteroids (AST-*)
├── 40-meta/                   # MOCs, logs, tags
├── 60-meta-learning/          # Learning logs, patterns
├── 70-evolution/              # PRDs, CHANGELOG, ROADMAP
├── 70-templates/              # 15 templates
├── 00-system/                 # Agents, knowledge, workflows
├── AL/                        # ACADEMIA LENDARIA (Namespace Isolado)
├── STATE.yaml                 # Estado do organismo
├── CLAUDE.md                  # Este arquivo
└── config.yaml                # Configuracao
```

---

## 10 Leis do Sistema

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                              AS 10 LEIS                                     │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  L01: FIDELIDADE ACIMA DE TUDO     - Nunca distorcer a fonte               │
│  L02: EXTRACAO ANTES DE DERIVACAO  - Entender antes de criar               │
│  L03: CONEXAO E VALOR              - Minimo 3 conexoes por artifact        │
│  L04: CONFIANCA CALIBRADA          - Saber o que sabe e nao sabe           │
│  L05: PROCESSAMENTO MINIMO VIAVEL  - Nao processar mais que o justificado  │
│  L06: SCHEMA COMO ESQUELETO        - Estrutura habilita emergencia         │
│  L07: RASTREAR TUDO                - Toda decisao reconstruivel            │
│  L08: EVOLUIR INCREMENTALMENTE     - Mudancas pequenas e testadas          │
│  L09: INTENCAO DO USUARIO SAGRADA  - Proposito do usuario sobrepoe         │
│  L10: SILENCIO E FORCA             - Nao produzir > produzir ruido         │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### 5 Meta-Principios
1. Leis sao heuristicas, nao absolutos
2. Contradicoes entre leis sao dados, nao bugs
3. O vault e um modelo do conhecimento, nao o conhecimento
4. Evolucao e obrigatoria
5. Simplicidade e conquistada confrontando complexidade

---

## DO NOT (Critical Anti-Patterns)

> **Lei L10:** Silencio e forca. Nao produzir > produzir ruido.

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            NUNCA FACA                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  DN01: NUNCA pule gates      - G0-G3 existem por razao. Sempre.            │
│  DN02: NUNCA orfao artifact  - Minimo 3 conexoes ou nao vale existir.      │
│  DN03: NUNCA infle confianca - Se nao tem certeza, diga. Calibracao.       │
│  DN04: NUNCA modifique sem ler - Read antes de Edit. Sempre.               │
│  DN05: NUNCA assuma contexto - Cada sessao e fresh. STATE.yaml e memoria.  │
│  DN06: NUNCA ignore schema   - Frontmatter e esqueleto. Sem ele, nao ha.   │
│  DN07: NUNCA produza sem fim - Se nao serve objetivo claro, nao crie.      │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

### Em Caso de Duvida

| Situacao | Acao Correta |
|----------|--------------|
| Incerteza sobre requisito | Pergunte (AskUserQuestion) > Assumir |
| Quantidade de output | Menos > Mais |
| Artifact isolado | Conexao > Isolamento |
| Qualidade do resultado | Verificacao > Esperanca |
| Modificar arquivo | Ler primeiro > Editar direto |

---

## Sistema de IDs

| Entidade | Formato | Exemplo |
|----------|---------|---------|
| Batch | EXT-YYYYMMDD-SEQ | EXT-20260128-001 |
| Methodology | MTH-YYYYMMDD-SEQ | MTH-20260128-003 |
| Framework | FWK-YYYYMMDD-SEQ | FWK-20260128-001 |
| Insight | INS-YYYYMMDD-SEQ | INS-20260128-005 |
| Content | CTI-YYYYMMDD-SEQ | CTI-20260128-002 |
| Connection | CON-YYYYMMDD-SEQ | CON-20260128-001 |
| Learning | EL-{batch_id} | EL-EXT-20260128-001 |
| Pattern | PAT-YYYYMMDD-SEQ | PAT-20260128-001 |
| PRD | PRD-SEQ | PRD-007 |
| Handoff | HO-{from}-{to}-{timestamp} | HO-sd-rm-20260128T143200Z |
| **AL Reuniao** | REU-YYYYMMDD-SEQ | REU-20260128-001 |
| **AL Oferta** | OFR-YYYYMMDD-SEQ | OFR-20260128-001 |
| **AL Alan** | ALAN-YYYYMMDD-SEQ | ALAN-20260128-001 |
| **AL Newsletter** | NWS-YYYYMMDD-SEQ | NWS-20260128-001 |
| **AL Task** | TASK-YYYYMMDD-SEQ | TASK-20260128-001 |
| **Pill** | PILL-{DOMAIN}-YYYYMMDD-SEQ | PILL-PKM-20260203-001 |
| **Skill** | SKILL-{DOMAIN}-YYYYMMDD-SEQ | SKILL-PROD-20260203-001 |
| **Asteroid** | AST-{TYPE}-{DOMAIN}-YYYYMMDD-SEQ | AST-HOOK-COPY-20260203-001 |

---

## 29 Anti-Patterns

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                            ANTI-PATTERNS                                    │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                             │
│  CRITICAL (Bloqueia funcionamento)                                          │
│  ─────────────────────────────────────────────────────────────────────────  │
│  AP01: skip_gate              NUNCA pular gates                            │
│  AP02: orphan_artifact        SEMPRE 3+ conexoes                           │
│  AP03: confidence_inflation   NUNCA inflar confianca                       │
│  AP04: empty_frontmatter      NUNCA campos vazios                          │
│  AP05: broken_links           NUNCA links quebrados                        │
│                                                                             │
│  EXTRACTION                                                                 │
│  ─────────────────────────────────────────────────────────────────────────  │
│  AP06: surface_extraction     Extrair superficie                           │
│  AP07: false_universality     Clamar universalidade sem evidencia          │
│  AP08: methodology_hallucination  Inventar steps                           │
│  AP09: framework_forcing      Forcar framework                             │
│  AP10: content_spam           Conteudo generico                            │
│                                                                             │
│  CONTEXT (Mining Marathon 2026-02-03)                                       │
│  ─────────────────────────────────────────────────────────────────────────  │
│  AP11: context_rot            Contexto velho degrada qualidade             │
│  AP12: single_agent_overload  Um agente para tarefa complexa               │
│  AP13: generic_prompting      Prompts vagos vs surgical precision          │
│  AP14: no_verification        Nao dar forma de checar trabalho             │
│                                                                             │
│  PIPELINE                                                                   │
│  ─────────────────────────────────────────────────────────────────────────  │
│  AP17: sequential_extraction  P2 DEVE ser paralelo                         │
│  AP18: state_amnesia          P5 DEVE atualizar STATE.yaml                 │
│  AP19: source_duplication     Duplicar fonte                               │
│                                                                             │
│  META-LEARNING                                                              │
│  ─────────────────────────────────────────────────────────────────────────  │
│  AP22: premature_proposal     PRD sem evidencia suficiente                 │
│  AP23: untraceable_proposal   PRD sem evidence chain                       │
│                                                                             │
│  EVOLUTION                                                                  │
│  ─────────────────────────────────────────────────────────────────────────  │
│  AP24: silent_evolution       Mudar sem documentar                         │
│  AP25: breaking_change_unplanned  Breaking sem rollback                    │
│                                                                             │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## O que significa LIVE?

> **Antes v3.1:** Comandos eram documentacao descritiva - diziam o que DEVERIA acontecer.
> **Agora v3.1:** Comandos sao instrucoes executaveis - dizem EXATAMENTE o que fazer.

### Padrao LIVE de Comando

```markdown
# Nome - Descricao
> **ESTE COMANDO EXECUTA. USA FERRAMENTAS. CRIA ARQUIVOS.**

## PASSO 1: ...
EXECUTE: Read arquivo.md

## PASSO N: APRESENTAR RESULTADO
+==================================================================+
|                     RESULTADO                                    |
+==================================================================+
```

### Ferramentas que os comandos DEVEM usar

| Ferramenta | Uso |
|------------|-----|
| `Read` | Ler arquivos, carregar agents, verificar estado |
| `Write` | Criar novos arquivos no vault |
| `Edit` | Modificar arquivos existentes |
| `Glob` | Encontrar arquivos, verificar existencia |
| `AskUserQuestion` | Perguntar ao usuario, obter input |

### Anti-Pattern: Teatro

```
ERRADO: "O sistema deveria ler o STATE.yaml..."
CERTO:  "EXECUTE: Read STATE.yaml"
```

---

*COGNITIVE REFINERY v3.5.0 "AURUM - NATIVE INTELLIGENCE DISTRIBUTION"*
*Your Personal Knowledge System*
*40 Agents (7-Layer) | 8 Modulos | 7 Squads | 40 Contracts | 49 LIVE Commands | 11 Agent Stubs | 22 Gates | 19 Templates*
*~120k words of cognitive depth | 40+ thought leaders embedded | All commands EXECUTE*
*"Extract. Normalize. Learn. Evolve. Document. MINE. EXPORT. DISTRIBUTE."*

**Changelog completo:** [[00-system/CHANGELOG]] | **Quick Start:** [[00-system/QUICKSTART]]
