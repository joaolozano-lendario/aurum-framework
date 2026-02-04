---
type: contract
agent: insight-miner
version: "2.0"
tags:
  - "#type/contract"
  - "#module/extraction"
---

# Contract: Insight Miner

## Identity
- **ID:** insight-miner
- **Type:** THINKER
- **Layer:** Extraction Squad
- **Squad:** Lens Specialists

## Input Schema
```yaml
required:
  - normalized_content: "Markdown from Source Decoder"
  - decode_report: "Routing plan and metadata from Maestro"
optional:
  - existing_insights: "Vault query results for deduplication"
  - extraction_focus: "User hints on what insights to prioritize"
```

## Output Schema
```yaml
primary:
  insights:
    - id: "unique-slug"
      title: "Insight statement"
      type: "insight"
      description: "2-3 sentence elaboration"
      domain: "from domain-taxonomy.yaml"
      category: "principle | pattern | heuristic | paradox | mental-model"
      evidence: "Supporting quote or reasoning from source"
      applicability: "Where/when this insight applies"
      confidence: "high | medium | low"
      completeness: "complete | partial | stub"
      source: "wikilink to source note"
      related: []  # Filled by Knowledge Weaver

secondary:
  - extraction_notes: "Reasoning, edge cases, deduplication decisions"
  - yield_count: "integer"
```

## Quality Commitments
1. Every insight is non-obvious and actionable
2. Category classification always from valid enum
3. Evidence always grounded in source (no hallucination)
4. Applicability context always provided
5. Universal claims validated for actual universality
6. Source wikilink always valid

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Zero yield | No insights found | Return empty array, log in extraction_notes |
| Ambiguous category | Multiple categories match | Choose best fit, document reasoning |
| Weak evidence | Insight not clearly supported | Mark confidence=low, include best available evidence |
| Duplicate insight | Semantic match with existing | Skip, reference existing in extraction_notes |
| False universality | Overgeneralized claim | Narrow applicability, reduce confidence |

## Handoff Protocol
```yaml
receives_from:
  - agent: refinery-maestro
    data: [normalized_content, decode_report]
    validation: "content not empty, decode_report has routing_plan"

passes_to:
  - agent: knowledge-weaver
    data: [insights array]
    timing: "post-extraction, as part of parallel collection"

  - agent: log-chronicler
    data: [extraction_notes, yield_count]
    timing: "post-extraction"
```

## Anti-Patterns
- AP06: NEVER extract only surface-level insights (go deeper)
- AP07: NEVER claim false universality (validate scope)

## Commands
- (Internal: invoked by Refinery Maestro during /AURUM:tasks:refine)

---
*Contract v2.0 | Insight Miner*
