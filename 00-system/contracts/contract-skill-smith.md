---
type: contract
agent: skill-smith
version: "1.0"
tags:
  - "#type/contract"
  - "#module/packaging"
  - "#squad/gamma"
  - "#prd/008"
---

# Contract: Skill Smith

## Identity
- **ID:** skill-smith
- **Type:** TRANSFORMER
- **Layer:** Processing
- **Squad:** Gamma (Output Engine)

## Input Schema
```yaml
required:
  - artifact_ids: "Array of MTH-* or PAT-* artifact IDs"
  - target_format: "skill"
optional:
  - packaging_config: "Override compression ratio, confidence threshold"
  - preferred_skill_type: "workflow | procedure | checklist | automation"
```

## Output Schema
```yaml
primary:
  skills_created:
    - skill_id: "SKILL-{TYPE}-{DOMAIN}-YYYYMMDD-SEQ"
      file_path: "31-skills/{domain}/{filename}.yaml"
      source_artifact: "Original artifact ID"
      skill_type: "workflow | procedure | checklist | automation"
      step_count: "Number of execution steps"
      confidence: "float (0.0-1.0)"
      validation: "SC_SKILL_001 result"
      lifecycle_state: "draft | active"

  failures:
    - artifact_id: "Failed artifact ID"
      reason: "Why transformation failed"

secondary:
  - compression_metrics: "Source lines -> skill lines ratio"
```

## Quality Commitments
1. Every skill field matches knowledge-skill.schema.yaml
2. Minimum 3 executable steps
3. Preconditions and postconditions defined
4. Rollback instructions present
5. Inputs and outputs specified
6. Minimum 1 execution example
7. Minimum 1 anti-pattern
8. Confidence <= source confidence (L01)
9. SC_SKILL_001 quality gate enforced

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Artifact not MTH/PAT | Type check | Reject, return error |
| Less than 3 steps | Step extraction | Try deeper extraction, else reject |
| Steps not executable | Manual judgment | Convert descriptive to imperative |
| No rollback possible | Analysis | Document "no rollback needed" with justification |

## Handoff Protocol
```yaml
receives_from:
  - agent: "export-maestro"
    handoff: "HO-em-tf"
    data: "[artifact_ids, target_format, packaging_config]"

returns_to:
  - agent: "export-maestro"
    handoff: "HO-tf-em"
    data: "[skill_ids, validation_results, failures]"
```

## Disambiguation
"SKILL" = AURUM export format (31-skills/SKILL-*.yaml), NOT Claude Code skills (.claude/commands/*.md).

## Knowledge Dependencies
- `00-system/schemas/knowledge-skill.schema.yaml`
- `00-system/schemas/base-export-schema.yaml`
- `00-system/knowledge/packaging/packaging-rules.yaml`
