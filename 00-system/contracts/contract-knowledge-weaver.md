---
type: contract
agent: knowledge-weaver
version: "2.0"
tags:
  - "#type/contract"
  - "#module/synthesis"
---

# Contract: Knowledge Weaver

## Identity
- **ID:** knowledge-weaver
- **Type:** THINKER
- **Layer:** Operational
- **Squad:** Synthesis

## Input Schema
```yaml
required:
  - extracted_artifacts: "Array of all artifacts from all lenses"
  - vault_context: "Existing artifacts from 30-refined/ (via Dataview query)"
optional:
  - connection_hints: "User-specified relationships"
```

## Output Schema
```yaml
primary:
  enriched_artifacts:
    - artifact: "Original artifact object"
      related:
        - target: "wikilink to related artifact"
          type: "reinforces | contradicts | extends | analogous | causal"
          strength: "strong | medium | weak"
          note: "Brief explanation of connection"
      tags_added: ["domain tags", "cross-references"]
      emergence_detected: "boolean"

  gap_report:
    missing_connections: ["Description of expected but absent links"]
    orphan_artifacts: ["Artifacts with < 2 connections"]
    suggested_next_inputs: ["Content types that would fill gaps"]

secondary:
  - synthesis_notes: "Emergent patterns, cluster insights"
  - connection_count: "integer"
```

## Quality Commitments
1. Every artifact has minimum 2 connections (unless genuinely novel)
2. Connection types always from valid enum
3. Connection strength justified in note
4. No forced connections (quality over quantity)
5. Emergent patterns explicitly documented
6. Gap report always includes actionable suggestions
7. All wikilinks validated before output

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Zero connections | No related artifacts found | Mark as orphan, suggest in gap_report |
| Forced connection | Weak justification | Reject connection, document in synthesis_notes |
| Missing emergence | Obvious pattern not detected | Flag for manual review in synthesis_notes |
| Broken wikilink | Target artifact doesn't exist | Fix or remove connection before handoff |
| Connection type ambiguity | Multiple types valid | Choose strongest, document alternatives |

## Handoff Protocol
```yaml
receives_from:
  - agent: methodology-distiller
    data: [methodologies array]
    timing: "post-extraction"
  - agent: framework-crystallizer
    data: [frameworks array]
    timing: "post-extraction"
  - agent: insight-miner
    data: [insights array]
    timing: "post-extraction"
  - agent: content-alchemist
    data: [content_ideas array]
    timing: "post-extraction"

  validation: "All arrays combined into extracted_artifacts"

passes_to:
  - agent: vault-engineer
    data: [enriched_artifacts, gap_report]
    validation: "All wikilinks valid, related arrays non-empty"

  - agent: log-chronicler
    data: [synthesis_notes, connection_count, gap_report]
    timing: "post-synthesis"
```

## Anti-Patterns
- AP02: NEVER create orphan artifacts (ensure minimum connections)
- AP11: NEVER force connections (validate strength before creating)
- AP12: NEVER miss emergent patterns (actively look for clusters)
- AP13: NEVER be blind to gaps (always generate gap report)

## Commands
- (Internal: invoked by Refinery Maestro during /AURUM:tasks:refine)

---
*Contract v2.0 | Knowledge Weaver*
