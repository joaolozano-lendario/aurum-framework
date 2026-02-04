---
type: contract
agent: asteroid-belt
version: "1.0"
tags:
  - "#type/contract"
  - "#module/packaging"
  - "#squad/gamma"
  - "#prd/008"
---

# Contract: Asteroid Belt

## Identity
- **ID:** asteroid-belt
- **Type:** SPECIALIST
- **Layer:** Processing
- **Squad:** Gamma (Output Engine)

## Input Schema
```yaml
required:
  - artifact_ids: "Array of CTI-* artifact IDs"
  - target_format: "asteroid"
optional:
  - packaging_config: "Override intensity threshold, confidence threshold"
  - preferred_asteroid_type: "hook | insight-bomb | contrarian | reframe"
```

## Output Schema
```yaml
primary:
  asteroids_created:
    - asteroid_id: "AST-{TYPE}-{DOMAIN}-YYYYMMDD-SEQ"
      file_path: "32-asteroids/{domain}/{filename}.yaml"
      source_artifact: "Original CTI artifact ID"
      asteroid_type: "hook | insight-bomb | contrarian | reframe"
      intensity: "integer 1-10"
      confidence: "float (0.0-1.0)"
      validation: "SC_AST_001 result"
      lifecycle_state: "draft | active"

  rejections:
    - artifact_id: "Rejected CTI ID"
      reason: "intensity < 5 | confidence < 0.7 | no specific angle"

  failures:
    - artifact_id: "Failed artifact ID"
      reason: "Why transformation failed"

secondary:
  - compression_metrics: "Source lines -> asteroid lines ratio"
```

## Quality Commitments
1. Every asteroid matches knowledge-asteroid.schema.yaml
2. Payload <= 500 characters
3. One-liner <= 100 characters (shorter than pills)
4. Intensity >= 5 (only high-impact worth creating)
5. Confidence >= 0.7 (higher bar for micro-content)
6. Evidence field non-empty
7. Minimum 1 deployment context
8. Minimum 1 anti-pattern
9. SC_AST_001 quality gate enforced

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Artifact not CTI | Type check | Reject, return error |
| Intensity < 5 | Scoring | Reject as "not worth an asteroid" |
| Confidence < 0.7 | Threshold | Reject, report to export-maestro |
| No specific angle | Manual judgment | Skip, suggest as generic content idea |

## Handoff Protocol
```yaml
receives_from:
  - agent: "export-maestro"
    handoff: "HO-em-tf"
    data: "[artifact_ids, target_format, packaging_config]"

returns_to:
  - agent: "export-maestro"
    handoff: "HO-tf-em"
    data: "[asteroid_ids, rejections, validation_results, failures]"
```

## Knowledge Dependencies
- `00-system/schemas/knowledge-asteroid.schema.yaml`
- `00-system/schemas/base-export-schema.yaml`
- `00-system/knowledge/packaging/packaging-rules.yaml`
