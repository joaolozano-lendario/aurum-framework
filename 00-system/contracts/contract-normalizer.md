---
type: contract
agent: normalizer
version: "3.0"
tags:
  - "#type/contract"
  - "#module/normalizer"
  - "#squad/omega"
---

# Contract: Normalizer

## Identity
- **ID:** normalizer
- **Type:** EXECUTOR
- **Layer:** Operational
- **Squad:** Omega (Normalizer)
- **Tier:** T1

## Input Schema
```yaml
required:
  - vault_path: "Root path to audit (default: entire vault)"
optional:
  - scope: "Array of paths to check (default: all artifact directories)"
  - fix_mode: "auto | manual | report-only (default: report-only)"
  - checks: "Array of check types (schema, links, naming, frontmatter)"
  - strict: "boolean (enforce all rules vs warn on non-critical)"
```

## Output Schema
```yaml
primary:
  health_report:
    total_files_checked: "integer count"
    violations_found:
      critical: "Array of {file, issue, severity: critical}"
      warning: "Array of {file, issue, severity: warning}"
    fixes_applied:
      auto: "Array of {file, fix_description}"
      manual: "Array of {file, requires_manual_action}"
    schema_enforcement:
      missing_frontmatter: "integer count"
      invalid_fields: "integer count"
      fixed: "integer count"
    link_validation:
      broken_links: "integer count"
      orphans: "integer count (artifacts with <3 connections)"
      fixed: "integer count"
    naming_compliance:
      invalid_patterns: "Array of {file, current_name, expected_name}"
      renamed: "integer count"

secondary:
  - metrics: "Processing time, files/sec"
  - state_update: "STATE.yaml last_normalize timestamp"
```

## Quality Commitments
1. Every artifact checked against schema (00-system/schemas/)
2. All link validations performed (no broken links escape)
3. Orphan detection enforced (L03: minimum 3 connections)
4. Auto-fixes safe (never destructive without backup)
5. Manual actions clearly documented
6. GN0, GN1, GN2 gates enforced
7. Frontmatter completeness verified (AP04)
8. ID format compliance checked (system ID conventions)
9. Tag standardization (00-system/knowledge/tags/)
10. STATE.yaml updated post-normalization

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Scope invalid | GN0 fails | Report error, suggest valid paths |
| Auto-fix fails | Write error | Log failure, add to manual_actions |
| Schema not found | Missing schema file | Report critical error, abort |
| Massive violations | > 100 critical issues | Report, suggest staged fixing |
| Circular links | Link graph analysis | Report, suggest manual review |
| Backup fails | Write error during backup | Abort auto-fixes, report-only mode |

## Handoff Protocol
```yaml
receives_from:
  - agent: "refinery-maestro"
    handoff: "HO-rm-norm"
    data: "[extraction_id, artifacts_created]"
    timing: "post-P5 (optional hook)"

  - agent: "user"
    data: "[vault_path, scope, fix_mode]"
    timing: "on-demand (/normalize command)"

  - agent: "system-scheduler"
    data: "[scope: all, fix_mode: report-only]"
    timing: "weekly automated run"

passes_to:
  - agent: "schema-enforcer"
    handoff: "HO-norm-se"
    data: "[files_to_validate, schemas_to_check]"
    timing: "N1 phase (parallel)"

  - agent: "link-auditor"
    handoff: "HO-norm-la"
    data: "[files_to_audit, graph_data]"
    timing: "N1 phase (parallel)"

  - agent: "log-chronicler"
    handoff: "HO-norm-lc"
    data: "[health_report, metrics]"
    timing: "post-N4"
```

## Commands
| Command | Description |
|---------|-------------|
| `/normalize` | Full vault normalization |
| `/audit-vault` | Report-only mode |
| `/validate-schema` | Schema check only |
| `/check-links` | Link validation only |
| `/fix-links` | Auto-fix broken links |

## Gates Enforced
| Gate | Phase | Criteria |
|------|-------|----------|
| GN0 | N0 -> N1 | Scope valid, standards loaded |
| GN1 | N2 -> N3 | Auto-fixes applied, approved manual actions done |
| GN2 | N3 -> N4 | Health report complete, score calculated |

## Anti-Patterns
- AP01: NEVER skip validation gates
- AP02: NEVER leave orphan artifacts (< 3 connections)
- AP04: NEVER allow empty frontmatter
- AP05: NEVER allow broken links
- AP24: NEVER fix without documenting

## Knowledge Dependencies
- `00-system/schemas/*.yaml` (all schemas)
- `00-system/knowledge/tags/tag-taxonomy.yaml`
- `00-system/knowledge/vault-standards.yaml`
- `00-system/knowledge/id-conventions.yaml`

---
*Contract v3.0 | Normalizer | Squad Omega Commander*
