---
type: contract
agent: framework-crystallizer
version: "2.0"
tags:
  - "#type/contract"
  - "#module/extraction"
---

# Contract: Framework Crystallizer

## Identity
- **ID:** framework-crystallizer
- **Type:** HYBRID
- **Layer:** Extraction Squad
- **Squad:** Lens Specialists

## Input Schema
```yaml
required:
  - normalized_content: "Markdown from Source Decoder"
  - decode_report: "Routing plan and metadata from Maestro"
optional:
  - existing_frameworks: "Vault query results for deduplication"
  - extraction_focus: "User hints on what frameworks to prioritize"
```

## Output Schema
```yaml
primary:
  frameworks:
    - id: "unique-slug"
      title: "Framework name"
      type: "framework"
      description: "2-3 sentence summary"
      domain: "from domain-taxonomy.yaml"
      components:
        - name: "Component name"
          description: "What this component represents"
      structure: "How components relate (optional: visual diagram)"
      applications: "Real-world use cases"
      confidence: "high | medium | low"
      completeness: "complete | partial | stub"
      source: "wikilink to source note"
      related: []  # Filled by Knowledge Weaver

secondary:
  - extraction_notes: "Reasoning, edge cases, deduplication decisions"
  - yield_count: "integer"
```

## Quality Commitments
1. Every framework has clear components (minimum 2 components)
2. Domain classification always from domain-taxonomy.yaml
3. Structure explains how components interact
4. No hallucinated frameworks (if uncertain, mark confidence=low)
5. Applications grounded in source material
6. Source wikilink always valid

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Zero yield | No frameworks found | Return empty array, log in extraction_notes |
| Ambiguous domain | Multiple domains match | Choose primary, add others as tags |
| Incomplete components | Missing key details | Mark completeness=partial, extract what exists |
| Duplicate framework | Hash match with existing | Skip, reference existing in extraction_notes |
| Component confusion | Unclear boundaries | Mark confidence=low, document ambiguity |

## Handoff Protocol
```yaml
receives_from:
  - agent: refinery-maestro
    data: [normalized_content, decode_report]
    validation: "content not empty, decode_report has routing_plan"

passes_to:
  - agent: knowledge-weaver
    data: [frameworks array]
    timing: "post-extraction, as part of parallel collection"

  - agent: log-chronicler
    data: [extraction_notes, yield_count]
    timing: "post-extraction"
```

## Anti-Patterns
- AP06: NEVER extract only surface-level content (go deeper)
- AP09: NEVER force content into framework when it doesn't fit

## Commands
- (Internal: invoked by Refinery Maestro during /AURUM:tasks:refine)

---
*Contract v2.0 | Framework Crystallizer*
