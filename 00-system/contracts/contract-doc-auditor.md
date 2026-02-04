---
type: contract
agent: doc-auditor
version: "1.0"
tags:
  - "#type/contract"
  - "#module/documentor"
  - "#squad/delta"
---

# Contract: Doc Auditor

## Identity
- **ID:** doc-auditor
- **Type:** EXECUTOR
- **Layer:** Quality Assurance
- **Squad:** Delta (Documentation)

## Input Schema
```yaml
required:
  - scope: "Audit scope (single doc path, doc type, or full vault)"
optional:
  - audit_type: "full | structural | semantic | quality (default: full)"
  - diataxis_validation: "boolean (default: true)"
  - output_format: "report | json | summary (default: report)"
```

## Output Schema
```yaml
primary:
  audit_report:
    health_score: "Overall health score 0-100"
    completeness_score: "Coverage metric 0-100"
    accuracy_score: "Fidelity metric 0-100"
    currency_score: "Freshness metric 0-100"
    accessibility_score: "Usability metric 0-100"
    compliance_score: "Standards adherence 0-100"

secondary:
  - broken_links: "List of broken links with line numbers and suggestions"
  - failed_examples: "Code examples that don't execute"
  - api_mismatches: "Documented vs actual API signature differences"
  - diataxis_violations: "Type classification issues"
  - coverage_gaps: "Missing documentation for components"
  - staleness_report: "Docs with decay_score < 60"
```

## Quality Commitments
1. Three-pass audit (structural, semantic, quality) with documented methodology
2. Every issue reported includes file, line number, and actionable fix suggestion
3. Diataxis compliance verification for all user-facing docs
4. Link validation tests 100% of internal links and embeds
5. Code examples tested in isolated sandbox environments
6. Staleness scoring based on both age and related system changes
7. False positive rate < 10% (validated against user feedback)
8. Audit reports include trend comparison when prior audits available

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Doc file inaccessible | Read error | Skip file, log error, continue audit |
| Code example execution fails | Sandbox timeout/error | Flag as failed, capture error, continue |
| External link unreachable | HTTP non-200 status | Flag as broken, continue with internal links |
| Diataxis classification ambiguous | Confidence < 70% | Flag for manual review, suggest reclassification |
| Performance degradation (>20min) | Timeout threshold | Switch to sample-based audit, log warning |

## Handoff Protocol
```yaml
receives_from:
  - agent: "doc-architect"
    handoff: "HO-da-daud"
    data: "[new_doc_paths, audit_trigger]"
    timing: "post-documentation generation"
  - agent: "user"
    data: "[audit_scope, audit_type]"
    timing: "on-demand via /AURUM:tasks:audit-docs"

passes_to:
  - agent: "doc-scribe"
    handoff: "HO-daud-ds"
    data: "[issues_list, priority_fixes]"
    timing: "when fixable issues detected"
  - agent: "system-reflector"
    handoff: "HO-daud-sr"
    data: "[quality_trends, recurring_patterns]"
    timing: "quarterly meta-analysis"
```

## Commands
| Command | Description |
|---------|-------------|
| `/AURUM:tasks:audit-docs` | Full documentation audit (all types) |
| `/AURUM:tasks:audit-docs --type=tutorial` | Audit specific doc type only |
| `/AURUM:tasks:validate-links` | Link validation only (fast check) |

## Gates Enforced
| Gate | Phase | Criteria |
|------|-------|----------|
| GD2 | Post-generation | quality_score >= 75 for all new docs |
| GD2-CRITICAL | Pre-release | health_score >= 85, zero critical issues |
