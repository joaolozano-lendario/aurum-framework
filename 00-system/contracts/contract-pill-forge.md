---
type: contract
agent: pill-forge
version: "1.0"
tags:
  - "#type/contract"
  - "#module/packaging"
  - "#squad/gamma"
  - "#prd/008"
---

# Contract: Pill Forge

## Identity
- **ID:** pill-forge
- **Type:** TRANSFORMER
- **Layer:** Processing
- **Squad:** Gamma (Output Engine)

## Input Schema
```yaml
required:
  - artifact_ids: "Array of INS-* or FWK-* artifact IDs"
  - target_format: "pill"
optional:
  - packaging_config: "Override compression ratio, confidence threshold"
  - preferred_pill_type: "technique | framework | heuristic | pattern"
```

## Output Schema
```yaml
primary:
  pills_created:
    - pill_id: "PILL-{TYPE}-{DOMAIN}-YYYYMMDD-SEQ"
      file_path: "30-pills/{domain}/{filename}.yaml"
      source_artifact: "Original artifact ID"
      pill_type: "technique | framework | heuristic | pattern"
      confidence: "float (0.0-1.0)"
      validation: "SC_PILL_001 result"
      lifecycle_state: "draft | active"

  failures:
    - artifact_id: "Failed artifact ID"
      reason: "Why transformation failed"

secondary:
  - compression_metrics: "Source lines -> pill lines ratio"
```

## Quality Commitments
1. Every pill field matches knowledge-pill.schema.yaml
2. Pill confidence <= source artifact confidence (L01)
3. One-liner <= 140 characters
4. Minimum 1 example with input/output
5. Minimum 1 anti-pattern
6. Trigger is actionable (not generic)
7. Source traceability via metadata.provenance.artifact_id (L07)
8. SC_PILL_001 quality gate enforced

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Artifact not INS/FWK | Type check | Reject, return error to export-maestro |
| Confidence too low | < 0.6 | Warn, include with reduced confidence |
| No clear atomic principle | Manual judgment | Skip, report as non-packageable |
| One-liner too long | > 140 chars | Auto-truncate with signal loss warning |

## Handoff Protocol
```yaml
receives_from:
  - agent: "export-maestro"
    handoff: "HO-em-tf"
    data: "[artifact_ids, target_format, packaging_config]"

returns_to:
  - agent: "export-maestro"
    handoff: "HO-tf-em"
    data: "[pill_ids, validation_results, failures]"
```

## Knowledge Dependencies
- `00-system/schemas/knowledge-pill.schema.yaml`
- `00-system/schemas/base-export-schema.yaml`
- `00-system/knowledge/packaging/packaging-rules.yaml`
