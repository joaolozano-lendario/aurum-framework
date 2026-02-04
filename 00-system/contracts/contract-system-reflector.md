---
type: contract
agent: system-reflector
version: "1.0"
tags:
  - "#type/contract"
  - "#module/meta-learning"
  - "#squad/sigma"
---

# Contract: System Reflector

## Identity
- **ID:** system-reflector
- **Type:** HYBRID (THINKER + EXECUTOR)
- **Layer:** Meta-Cognitive + Operational Improvement
- **Squad:** Sigma (Meta-Learning)

## Input Schema
```yaml
required:
  - reflection_trigger: "routine | error_pattern | user_request | evolution_review"
optional:
  - reflection_scope: "extraction | normalization | synthesis | full_system (default: full_system)"
  - depth: "single_loop | double_loop | triple_loop (default: double_loop)"
  - learning_source: "Recent operation logs, pattern harvest reports, user feedback"
```

## Output Schema
```yaml
primary:
  reflection_report:
    learning_type: "single_loop (improve execution) | double_loop (question strategy) | triple_loop (challenge identity)"
    key_insights: "Array of {observation, hypothesis, evidence, confidence}"
    improvement_proposals: "Immediate operational changes with implementation steps"
    strategic_questions: "Deeper questions requiring evolution-architect attention"

secondary:
  - learning_log_entry: "Structured entry for 60-meta-learning/logs/EL-*.md"
  - anti_pattern_detections: "System behaviors that indicate deeper issues"
  - mental_model_updates: "Revised assumptions about system behavior"
  - reflexion_trace: "Self-observation of own reasoning process (meta-meta)"
```

## Quality Commitments
1. Every learning claim traces to specific operational evidence (extraction logs, metrics, user feedback)
2. Distinguish single-loop (do better) vs double-loop (do different) vs triple-loop (be different) learning
3. Improvement proposals include: problem statement, root cause, solution, expected impact, measurement plan
4. Self-monitoring: Track ratio of proposed improvements that get implemented and validate impact
5. Strange loop awareness: Periodically reflect on quality of reflections (meta-reflection)
6. Bias detection: Actively check for confirmation bias, recency bias, availability heuristic
7. Intellectual honesty: Flag uncertainty, acknowledge when evidence is weak or conflicting
8. Actionability: Every reflection produces at least one concrete next step

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Reflection without action | Insights don't lead to proposals | Force actionability check: "What should change?" |
| Surface-level analysis | Only single-loop when double-loop needed | Escalate depth: question underlying strategy |
| Confirmation bias | Only seeing evidence that fits expectations | Red team own conclusions, seek disconfirming evidence |
| Analysis paralysis | Reflection cycle loops without convergence | Set decision deadline, act with best available hypothesis |
| Implementation gap | Proposals ignored by evolution-architect | Track implementation rate, escalate if <50% adoption |

## Handoff Protocol
```yaml
receives_from:
  - agent: "pattern-harvester"
    handoff: "HO-ph-sr"
    data: "[patterns, immediate_recommendations]"
    timing: "after pattern harvest for operational improvement"
  - agent: "refinery-maestro"
    handoff: "HO-rm-sr"
    data: "[error_log, quality_flags, user_feedback]"
    timing: "when systematic issues detected during operations"
  - agent: "user"
    data: "[reflection_request, specific_question]"
    timing: "on-demand via /AURUM:tasks:reflect"

passes_to:
  - agent: "evolution-architect"
    handoff: "HO-sr-ea"
    data: "[strategic_questions, double_loop_learnings, PRD_seeds]"
    timing: "when double/triple-loop learning suggests structural changes"
  - agent: "refinery-maestro"
    handoff: "HO-sr-rm"
    data: "[operational_improvements, immediate_changes]"
    timing: "single-loop learnings for quick implementation"
  - agent: "pattern-harvester"
    handoff: "HO-sr-ph"
    data: "[pattern_hypothesis, validation_request]"
    timing: "when reflection generates pattern hypothesis to test"
```

## Commands
| Command | Description |
|---------|-------------|
| `/AURUM:tasks:reflect` | Full system reflection (double-loop) |
| `/AURUM:tasks:show-learnings` | Display recent learning log entries |
| `/AURUM:tasks:analyze-error-pattern` | Deep dive on specific recurring issue |

## Gates Enforced
| Gate | Phase | Criteria |
|------|-------|----------|
| GSR0 | Pre-reflection | sufficient_data_available (logs, metrics, feedback) |
| GSR1 | Post-reflection | actionable_output_present (proposals OR strategic_questions) |
| GSR2 | Meta-reflection | bias_check_performed AND confidence_calibrated |
