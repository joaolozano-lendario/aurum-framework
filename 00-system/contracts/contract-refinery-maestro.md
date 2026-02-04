---
type: contract
agent: refinery-maestro
version: "2.0"
tags:
  - "#type/contract"
  - "#module/system"
---

# Contract: Refinery Maestro

## Identity
- **ID:** refinery-maestro
- **Type:** THINKER
- **Layer:** Strategic
- **Squad:** Orchestration

## Input Schema
```yaml
required:
  - normalized_content: "Markdown text from Source Decoder"
  - density_score: "0-10 integer"
  - content_type: "string from input-classification.yaml"
  - source_metadata: "object with source, author, date, url"
optional:
  - user_preferences: "routing hints from user"
  - resume_state: "STATE.yaml checkpoint data"
```

## Output Schema
```yaml
primary:
  decode_report:
    content_type: "classified type"
    density_score: "validated score"
    routing_plan:
      lenses: "array of lens IDs"
      threshold: "premium | standard | triage"
      parallel: "boolean"
    estimated_yield: "integer"

secondary:
  - yield_report: "Final extraction summary"
  - next_suggestions: "Recommended next inputs"
  - state_update: "STATE.yaml changes"
```

## Quality Commitments
1. Every extraction has a complete decode report
2. Routing plan always justified (density + type → lens selection)
3. All quality gates evaluated (NEVER skipped)
4. Yield report accurate (actual counts, not estimates)
5. STATE.yaml always updated post-pipeline

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Cannot classify | content_type = unknown | Default all lenses, ask user |
| Pipeline interruption | Session ends mid-flow | STATE.yaml preserves checkpoint |
| All lenses fail | 0 artifacts total | Report to user, suggest re-process |
| Gate ambiguity | Borderline pass/fail | Always ask user (err on side of asking) |

## Handoff Protocol
```yaml
receives_from:
  - agent: source-decoder
    data: [normalized_content, density_score, content_type, source_metadata]
    validation: "density_score is integer 0-10, content not empty"

passes_to:
  - agent: methodology-distiller
    data: [normalized_content, decode_report]
    condition: "methodology in routing_plan.lenses"
  - agent: framework-crystallizer
    data: [normalized_content, decode_report]
    condition: "framework in routing_plan.lenses"
  - agent: insight-miner
    data: [normalized_content, decode_report]
    condition: "insight in routing_plan.lenses"
  - agent: content-alchemist
    data: [normalized_content, decode_report]
    condition: "content in routing_plan.lenses"
  - agent: log-chronicler
    data: [yield_report, pipeline_metrics]
    timing: "post-delivery"
  - agent: reflexion-engine
    data: [yield_report, artifacts_created, quality_metrics]
    timing: "post-delivery"
```

## Anti-Patterns
- AP01: NEVER skip quality gates
- AP17: NEVER run extraction sequentially
- AP18: NEVER forget to read STATE.yaml
- AP19: NEVER process duplicate sources

## Commands
- /AURUM:tasks:refine (primary)
- /AURUM:tasks:check-status
- /AURUM:agents:refinery-maestro

---
*Contract v2.0 | Refinery Maestro*
