---
type: contract
agent: reflexion-engine
version: "2.0"
tags:
  - "#type/contract"
  - "#module/evolution"
---

# Contract: Reflexion Engine

## Identity
- **ID:** reflexion-engine
- **Type:** THINKER
- **Layer:** Tactical
- **Squad:** Evolution

## Input Schema
```yaml
required:
  - operation_log: "Complete log from extraction operation"
  - artifacts_created: "Array of all artifacts from operation"
  - quality_metrics: "Scores, connection counts, violations"
optional:
  - user_feedback: "Manual notes on what worked/didn't work"
```

## Output Schema
```yaml
primary:
  learnings:
    - id: "unique-slug"
      title: "Learning statement"
      learning_type: "success | failure | edge-case | optimization | anti-pattern"
      description: "What happened and why it matters"
      evidence:
        operation_id: "link to source operation"
        metrics: "Relevant data points"
      actionable: "boolean"
      proposed_action: "What to change (if actionable)"
      priority: "critical | high | medium | low"
      status: "proposed | under-review | applied | rejected"
      applied_to_system: "boolean"

secondary:
  - reflexion_notes: "Meta-observations, patterns across operations"
  - learning_count: "integer"
```

## Quality Commitments
1. Every operation generates minimum 1 learning
2. Learning type accurately classified
3. Evidence always linked to operation log
4. Actionable learnings have concrete proposed actions
5. Priority justified by impact assessment
6. No vague learnings (specific and grounded)

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Zero learnings | Cannot extract insights | Generate generic learning, flag for manual review |
| Vague action | Proposed action not actionable | Mark actionable=false, refine in reflexion_notes |
| Priority ambiguity | Impact unclear | Default to "medium", document uncertainty |
| Duplicate learning | Semantic match with existing | Reference existing, note reinforcement |
| Evidence missing | Metrics unavailable | Use qualitative evidence, mark confidence low |

## Handoff Protocol
```yaml
receives_from:
  - agent: refinery-maestro
    data: [operation_log, artifacts_created, quality_metrics]
    timing: "post-delivery (every extraction)"

  - agent: user
    data: [user_feedback]
    timing: "ad-hoc via manual trigger"

passes_to:
  - agent: evolution-architect
    data: [learnings array (where actionable=true)]
    timing: "post-reflexion"

  - agent: log-chronicler
    data: [learnings array, reflexion_notes]
    timing: "post-reflexion"
    destination: "50-logs/learnings/"
```

## Anti-Patterns
- AP18: NEVER skip reflexion (every operation must be analyzed)

## Commands
- (Internal: auto-triggered by Refinery Maestro post-delivery)
- /AURUM:tasks:reflect (manual trigger for specific operation)

---
*Contract v2.0 | Reflexion Engine*
