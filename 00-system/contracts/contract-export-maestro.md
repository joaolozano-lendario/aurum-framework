---
type: contract
agent: export-maestro
version: "1.0"
tags:
  - "#type/contract"
  - "#module/packaging"
  - "#squad/gamma"
  - "#prd/008"
---

# Contract: Export Maestro

## Identity
- **ID:** export-maestro
- **Type:** ORCHESTRATOR
- **Layer:** Coordination
- **Squad:** Gamma (Output Engine)

## Input Schema
```yaml
required:
  - artifact_ids: "Array of artifact IDs to package (INS-*, FWK-*, MTH-*, PAT-*, CTI-*)"
optional:
  - batch_id: "Extraction batch to package all artifacts from"
  - packaging_mode: "auto | manual | suggest (default: suggest)"
  - target_formats: "Array of formats to produce (pill, skill, asteroid)"
```

## Output Schema
```yaml
primary:
  packaging_report:
    pills_created: "Array of PILL IDs"
    skills_created: "Array of SKILL IDs"
    asteroids_created: "Array of AST IDs"
    failures: "Array of {artifact_id, reason}"
    quality_scores: "Per-export quality gate results"

secondary:
  - metrics: "Packaging statistics (counts, compression ratios)"
  - lifecycle_updates: "State transitions performed"
  - registry_updates: "Registries modified"
```

## Quality Commitments
1. Every export traces back to source artifact (L01)
2. Confidence never inflated during transformation
3. GP0 and GP1 gates enforced without exception
4. Registry files updated after every successful packaging
5. All failures logged with reasons
6. Parallel execution via Task tool for transformers
7. STATE.yaml updated with packaging metrics

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| No packageable artifacts | GP0 fails | Report to user, suggest manual selection |
| Transformer agent fails | Task tool returns error | Log failure, continue with remaining |
| Schema validation fails | GP1 fails | Auto-fix if possible (max 2 retries), else flag |
| Registry update fails | Write error | Report, manual intervention |

## Handoff Protocol
```yaml
receives_from:
  - agent: "refinery-maestro"
    handoff: "HO-rm-em"
    data: "[extraction_id, artifacts_created, packaging_mode]"
    timing: "post-P5 (opt-in hook)"
  - agent: "user"
    data: "[artifact_ids, packaging_mode]"
    timing: "on-demand commands (/package, /create-pill, /create-skill)"

passes_to:
  - agent: "pill-forge"
    handoff: "HO-em-tf"
    data: "[INS/FWK artifact_ids, packaging_config]"
  - agent: "skill-smith"
    handoff: "HO-em-tf"
    data: "[MTH/PAT artifact_ids, packaging_config]"
  - agent: "asteroid-belt"
    handoff: "HO-em-tf"
    data: "[CTI artifact_ids, packaging_config]"
  - agent: "log-chronicler"
    handoff: "HO-em-lc"
    data: "[packaging_report, metrics]"
```

## Commands
| Command | Description |
|---------|-------------|
| `/package` | Batch packaging from extraction or manual selection |
| `/create-pill` | Single INS/FWK -> pill |
| `/create-skill` | Single MTH/PAT -> skill |
| `/package-status` | Report packaging state |

## Gates Enforced
| Gate | Phase | Criteria |
|------|-------|----------|
| GP0 | P5 -> P6 | packageable_count >= 1 |
| GP1 | P6-TRANSFORM -> P6-COMPLETE | all exports pass schema validation |
