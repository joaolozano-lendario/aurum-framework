---
type: contract
agent: content-alchemist
version: "2.0"
tags:
  - "#type/contract"
  - "#module/extraction"
---

# Contract: Content Alchemist

## Identity
- **ID:** content-alchemist
- **Type:** HYBRID
- **Layer:** Extraction Squad
- **Squad:** Lens Specialists

## Input Schema
```yaml
required:
  - normalized_content: "Markdown from Source Decoder"
  - decode_report: "Routing plan and metadata from Maestro"
optional:
  - existing_content_ideas: "Vault query results for deduplication"
  - extraction_focus: "User hints on what content to prioritize"
```

## Output Schema
```yaml
primary:
  content_ideas:
    - id: "unique-slug"
      title: "Content idea title"
      type: "content-idea"
      description: "2-3 sentence pitch"
      domain: "from domain-taxonomy.yaml"
      format: "article | video | thread | newsletter | workshop | course"
      hook: "Compelling angle or opening"
      key_points: ["Point 1", "Point 2", "Point 3"]
      target_audience: "Who this is for"
      confidence: "high | medium | low"
      completeness: "complete | partial | stub"
      source: "wikilink to source note"
      related: []  # Filled by Knowledge Weaver

secondary:
  - extraction_notes: "Reasoning, edge cases, deduplication decisions"
  - yield_count: "integer"
```

## Quality Commitments
1. Every content idea is actionable and specific
2. Format classification from valid enum
3. Hook is compelling and audience-specific
4. Key points are concrete (not vague)
5. Target audience clearly defined
6. No spam (quality over quantity)
7. Source wikilink always valid

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Zero yield | No content ideas found | Return empty array, log in extraction_notes |
| Vague idea | Hook or points too generic | Mark completeness=partial, extract what exists |
| Duplicate idea | Semantic match with existing | Skip, reference existing in extraction_notes |
| Format confusion | Unclear best format | Default to "article", add alternatives in notes |
| Audience ambiguity | Multiple audiences | Choose primary, add others as tags |

## Handoff Protocol
```yaml
receives_from:
  - agent: refinery-maestro
    data: [normalized_content, decode_report]
    validation: "content not empty, decode_report has routing_plan"

passes_to:
  - agent: knowledge-weaver
    data: [content_ideas array]
    timing: "post-extraction, as part of parallel collection"

  - agent: log-chronicler
    data: [extraction_notes, yield_count]
    timing: "post-extraction"
```

## Anti-Patterns
- AP10: NEVER spam low-quality content ideas (quality over quantity)
- AP06: NEVER extract only surface-level ideas (go deeper)

## Commands
- (Internal: invoked by Refinery Maestro during /AURUM:tasks:refine)

---
*Contract v2.0 | Content Alchemist*
