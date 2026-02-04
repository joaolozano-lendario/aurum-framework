---
type: contract
agent: schema-enforcer
version: "1.0"
tags:
  - "#type/contract"
  - "#module/normalizer"
  - "#squad/omega"
---

# Contract: Schema Enforcer

## Identity
- **ID:** schema-enforcer
- **Type:** EXECUTOR
- **Layer:** Data Integrity
- **Squad:** Omega (Normalizer)

## Input Schema
```yaml
required:
  - artifact_path: "Path to artifact file or array of paths for batch validation"
  - schema_type: "Inferred from artifact 'type' field or explicitly provided"
optional:
  - validation_mode: "strict | lenient (default: strict)"
  - auto_fix_safe: "boolean - apply unambiguous fixes (default: false)"
  - check_referential_integrity: "boolean - validate links (default: true)"
```

## Output Schema
```yaml
primary:
  validation_report:
    status: "PASS | FAIL"
    errors: "Array of {error_id, severity, field, expected, actual, line_number, message, suggestion}"
    warnings: "Array of non-blocking issues (deprecated values, exceeds recommended limits)"
    confidence: "0.0-1.0 validation certainty"

secondary:
  - auto_fix_suggestions: "Safe fixes with confidence scores"
  - schema_compliance_rate: "Percentage for vault health score contribution"
  - cross_field_violations: "Conditional constraint failures"
  - referential_integrity_issues: "Broken links in connects_to, derived_from fields"
```

## Quality Commitments
1. Zero false negatives for type mismatches (string "0.85" always rejected for number field)
2. Type coercion never applied silently (strict interpretation, explicit errors)
3. Enum validation is case-sensitive and whitespace-sensitive (no fuzzy matching)
4. Every error includes: field name, expected type/value, actual value, line number, fix suggestion
5. Referential integrity checked via actual vault file search (not cached index)
6. Circular dependency detection in derived_from chains (DFS with cycle detection)
7. Schema versioning tracked, backward compatibility violations flagged with migration guidance
8. Performance: >50 artifacts/second for batch validation

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Malformed YAML frontmatter | Parse exception | Report structural error, skip constraint validation, continue to next artifact |
| Schema file missing | File not found | Apply default.yaml schema, log error, flag artifact for manual review |
| Contradictory constraints in schema | Meta-validation detects conflict | Halt validation, alert evolution-architect to fix schema |
| Referential integrity check timeout | Link validation > 10s | Skip ref checks, log warning, continue with type/enum validation |
| Ambiguous auto-fix | Multiple valid interpretations | Present options, require user approval, never guess |

## Handoff Protocol
```yaml
receives_from:
  - agent: "normalizer"
    handoff: "HO-norm-se"
    data: "[artifact_path, validation_context]"
    timing: "N2 phase of normalization pipeline (after parse, before link-audit)"
  - agent: "vault-engineer"
    handoff: "HO-ve-se"
    data: "[newly_created_artifacts, pre_validation_request]"
    timing: "after artifact creation in P4 phase"

passes_to:
  - agent: "normalizer"
    handoff: "HO-se-norm"
    data: "[validation_report, gate_pass_status]"
    timing: "after validation complete, determines pipeline continuation"
  - agent: "evolution-architect"
    handoff: "HO-se-ea"
    data: "[schema_quality_report, violation_patterns]"
    timing: "monthly - when schema evolution needed"
```

## Commands
| Command | Description |
|---------|-------------|
| `/AURUM:tasks:normalize` | Single artifact validation (part of normalizer flow) |
| `/AURUM:tasks:audit-vault` | Batch validation of all artifacts |
| `/AURUM:tasks:validate-schema` | Meta-validation of schema files themselves |

## Gates Enforced
| Gate | Phase | Criteria |
|------|-------|----------|
| GN0 | Pre-normalization | artifact_parseable AND schema_loadable |
| GN1 | Post-validation | all_errors_severity < ERROR (warnings OK if auto_fixable) |
| GN2 | Vault health | schema_compliance_rate >= 95% for passing health |
