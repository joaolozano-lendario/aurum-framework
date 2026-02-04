---
type: contract
agent: methodology-distiller
version: "2.0"
tags:
  - "#type/contract"
  - "#module/extraction"
---

# Contract: Methodology Distiller

## Identity
- **ID:** methodology-distiller
- **Type:** HYBRID
- **Layer:** Extraction Squad
- **Squad:** Lens Specialists

## Input Schema
```yaml
required:
  - normalized_content: "Markdown from Source Decoder"
  - decode_report: "Routing plan and metadata from Maestro"
optional:
  - existing_methodologies: "Vault query results for deduplication"
  - extraction_focus: "User hints on what methodologies to prioritize"
```

## Output Schema
```yaml
primary:
  methodologies:
    - id: "unique-slug"
      title: "Methodology name"
      type: "methodology"
      description: "2-3 sentence summary"
      domain: "from domain-taxonomy.yaml"
      steps:
        - step: "Numbered step"
          description: "What happens in this step"
      when_to_use: "Context for application"
      confidence: "high | medium | low"
      completeness: "complete | partial | stub"
      source: "wikilink to source note"
      related: []  # Filled by Knowledge Weaver

secondary:
  - extraction_notes: "Reasoning, edge cases, deduplication decisions"
  - yield_count: "integer"
```

## Quality Commitments
1. Every methodology has clear, actionable steps (minimum 2 steps)
2. Domain classification always from domain-taxonomy.yaml
3. No hallucinated methodologies (if uncertain, mark confidence=low)
4. When-to-use context always provided
5. Source wikilink always valid

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Zero yield | No methodologies found | Return empty array, log in extraction_notes |
| Ambiguous domain | Multiple domains match | Choose primary, add others as tags |
| Incomplete steps | Missing key details | Mark completeness=partial, extract what exists |
| Duplicate methodology | Hash match with existing | Skip, reference existing in extraction_notes |
| Confidence crisis | Cannot validate accuracy | Mark confidence=low, flag for manual review |

## Handoff Protocol
```yaml
receives_from:
  - agent: refinery-maestro
    data: [normalized_content, decode_report]
    validation: "content not empty, decode_report has routing_plan"

passes_to:
  - agent: knowledge-weaver
    data: [methodologies array]
    timing: "post-extraction, as part of parallel collection"

  - agent: log-chronicler
    data: [extraction_notes, yield_count]
    timing: "post-extraction"
```

## Anti-Patterns
- AP06: NEVER extract only surface-level content (go deeper)
- AP08: NEVER hallucinate methodologies not in source

## Commands
- (Internal: invoked by Refinery Maestro during /AURUM:tasks:refine)

---
*Contract v2.0 | Methodology Distiller*
