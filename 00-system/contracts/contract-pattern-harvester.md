---
type: contract
agent: pattern-harvester
version: "1.0"
tags:
  - "#type/contract"
  - "#module/meta-learning"
  - "#squad/sigma"
---

# Contract: Pattern Harvester

## Identity
- **ID:** pattern-harvester
- **Type:** THINKER
- **Layer:** Meta-Cognitive
- **Squad:** Sigma (Meta-Learning)

## Input Schema
```yaml
required:
  - corpus_scope: "Extraction batch range (last_n | all | date_range)"
optional:
  - pattern_types: "content | system | error | temporal | all (default: all)"
  - min_sample_size: "Minimum N for pattern validation (default: 10)"
  - confidence_threshold: "SPECULATIVE | PROVISIONAL | VALIDATED (default: PROVISIONAL)"
```

## Output Schema
```yaml
primary:
  pattern_harvest_report:
    patterns_detected: "Array of {name, type, confidence, n_observations, context, forces, solution, consequences, fragility}"
    temporal_trends: "Array of {metric, trend_type, magnitude, significance, causal_hypothesis}"
    system_dynamics: "Reinforcing loops, balancing loops, leverage points identified"

secondary:
  - actionable_recommendations: "For system-reflector (immediate) and evolution-architect (strategic)"
  - pattern_library_updates: "New patterns to add to knowledge/pattern-library.yaml"
  - meta_learnings: "Observations about pattern detection process itself"
  - statistical_validation: "Sample sizes, p-values, confidence intervals for all claims"
```

## Quality Commitments
1. Every pattern claim includes N (sample size) and confidence level (SPECULATIVE/PROVISIONAL/VALIDATED)
2. Statistical significance tested for all quantitative patterns (p < 0.05)
3. Causal mechanisms identified or explicitly flagged as correlation-only
4. Fragility classification (FRAGILE/ROBUST/ANTIFRAGILE) mandatory for all operational patterns
5. Pattern names follow Alexander's format: evocative, memorable, actionable
6. Control charts used for temporal trend detection (distinguishes common vs special cause)
7. False pattern rate < 15% (validated by checking predictions against future data)
8. Every pattern operationalizable (includes specific implementation recommendation)

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Insufficient sample size | N < min_threshold | Flag as SPECULATIVE, request more data before operationalizing |
| Overfitting (pattern too specific) | >4 conditions required to trigger | Simplify or discard as noise |
| Correlation without causation | No mechanism identified | Report as observation, not actionable pattern |
| Recency bias | Pattern only in last 5 observations | Check full historical corpus |
| Confirmation bias | Pattern aligns perfectly with expectations | Actively seek disconfirming evidence |

## Handoff Protocol
```yaml
receives_from:
  - agent: "refinery-maestro"
    handoff: "HO-rm-ph"
    data: "[extraction_logs, STATE.yaml, handoff_logs]"
    timing: "passive observation - maestro doesn't call, harvester reads outputs"
  - agent: "system-reflector"
    handoff: "HO-sr-ph"
    data: "[pattern_hypothesis, request_validation]"
    timing: "when reflector needs specific pattern tested"

passes_to:
  - agent: "system-reflector"
    handoff: "HO-ph-sr"
    data: "[patterns, immediate_recommendations]"
    timing: "for operational improvements (tactical)"
  - agent: "evolution-architect"
    handoff: "HO-ph-ea"
    data: "[patterns, system_dynamics_model, strategic_recommendations]"
    timing: "for structural evolution (strategic)"
```

## Commands
| Command | Description |
|---------|-------------|
| `/AURUM:tasks:harvest-patterns` | Full pattern harvest (all types, comprehensive) |
| `/AURUM:tasks:show-patterns` | Display current pattern library with stats |
| `/AURUM:tasks:analyze-trend` | Focused temporal analysis of specific metric |

## Gates Enforced
| Gate | Phase | Criteria |
|------|-------|----------|
| GML0 | Data collection | extraction_count >= 10, logs complete |
| GML1 | Pattern validation | N >= 10 for PROVISIONAL, N >= 30 for VALIDATED |
| GML2 | Operationalization | fragility_classified AND actionable_recommendation_present |
