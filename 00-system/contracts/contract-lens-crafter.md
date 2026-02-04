---
type: contract
agent: lens-crafter
version: "1.0"
tags:
  - "#type/contract"
  - "#module/packaging"
  - "#squad/gamma"
  - "#prd/009"
---

# Contract: Lens Crafter

## Identity
- **ID:** lens-crafter
- **Type:** TRANSFORMER
- **Layer:** Transformation
- **Squad:** Gamma (Output Engine)

## Input Schema
```yaml
required:
  - artifact_id: "INS-* or FWK-* artifact sub-routed to LENS by export-maestro"
  - sub_route_confidence: "Confidence of sub-routing decision (0.0-1.0)"
optional:
  - packaging_config: "Override compression ratio, confidence threshold"
  - preferred_lens_type: "mental-model | analytical-framework | reasoning-tool | perspective"
  - target_domain: "strategy | thinking | analysis | pkm | decision-making"
```

## Output Schema
```yaml
primary:
  lenses_created:
    - lens_id: "LENS-{TYPE}-{DOMAIN}-YYYYMMDD-SEQ"
      file_path: "33-lenses/{domain}/{filename}.yaml"
      source_artifact: "Original artifact ID"
      lens_type: "mental-model | analytical-framework | reasoning-tool | perspective"
      confidence: "float (0.0-1.0)"
      validation: "SC_LENS_001 result"
      lifecycle_state: "draft | active"
      dimension_count: "integer (>= 2)"

  failures:
    - artifact_id: "Failed artifact ID"
      reason: "Why transformation failed"

secondary:
  - compression_metrics: "Source lines -> lens lines ratio"
  - complementary_lenses: "Suggested lens pairings from vault"
```

## Quality Commitments
1. Every lens field matches knowledge-lens.schema.yaml
2. Lens confidence <= source artifact confidence (L01)
3. One-liner <= 140 characters
4. Central question ends with ?
5. Minimum 2 analytical dimensions
6. Minimum 2 when_to_use situations
7. what_it_reveals non-empty
8. what_it_hides non-empty (CRITICAL: every lens has blind spots)
9. application_prompt contains at least one {placeholder}
10. perspective_shift is specific (not generic)
11. Minimum 1 example with situation/lens_applied/insight_gained
12. Minimum 1 anti-pattern
13. Source traceability via metadata.provenance.artifact_id (L07)
14. SC_LENS_001 quality gate enforced

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Artifact not INS/FWK | Type check | Reject, return error to export-maestro |
| Artifact is PILL not LENS | Dimension test fails | Re-route to pill-forge |
| Confidence too low | < 0.6 | Warn, include with reduced confidence |
| No clear dimensions | Cannot extract 2+ axes | Skip, report as non-lensable |
| Blind spots empty | Automated check | Force analysis, reject if still empty |
| Prompt too generic | No {placeholder} found | Auto-generate with dimensions |
| One-liner too long | > 140 chars | Auto-truncate with signal loss warning |

## Handoff Protocol
```yaml
receives_from:
  - agent: "export-maestro"
    handoff: "HO-em-lc"
    data: "[artifact_id, sub_route_confidence, packaging_config]"

returns_to:
  - agent: "export-maestro"
    handoff: "HO-lc-em"
    data: "[lens_id, validation_result, metrics, complementary_lenses]"
```

## Knowledge Dependencies
- `00-system/schemas/knowledge-lens.schema.yaml`
- `00-system/schemas/base-export-schema.yaml`
- `00-system/knowledge/packaging/packaging-rules.yaml`
- `00-system/knowledge/packaging/sub-routing-rules.yaml`
