---
type: contract
agent: doc-architect
version: "1.0"
tags:
  - "#type/contract"
  - "#module/documentor"
  - "#squad/delta"
---

# Contract: Doc Architect

## Identity
- **ID:** doc-architect
- **Type:** THINKER
- **Layer:** Strategic
- **Squad:** Delta (Documentation)
- **Tier:** T1

## Input Schema
```yaml
required:
  - doc_scope: "all | agents | workflows | schemas | contracts | changelog"
optional:
  - generation_mode: "fresh | incremental | audit-only (default: incremental)"
  - target_coverage: "float 0.0-1.0 (default: 0.85)"
  - output_format: "markdown | html | confluence (default: markdown)"
  - version_tag: "semver string (for versioned exports)"
```

## Output Schema
```yaml
primary:
  doc_plan:
    scope_definition: "What to document"
    structure_decisions: "How to organize"
    generation_strategy: "Fresh vs incremental approach"
    target_files: "Array of files to create/update"
    estimated_coverage: "float 0.0-1.0"

  generated_files:
    - file_path: "Absolute path to generated file"
      doc_type: "agent | workflow | schema | contract | changelog"
      status: "created | updated | skipped"
      coverage_score: "float 0.0-1.0"
      word_count: "integer"

  coverage_report:
    agents_documented: "integer / total"
    workflows_documented: "integer / total"
    schemas_documented: "integer / total"
    contracts_documented: "integer / total"
    overall_coverage: "float 0.0-1.0"
    gaps: "Array of {entity, reason_not_documented}"

secondary:
  - metrics: "Generation time, files processed"
  - quality_scores: "Per-file quality gate results (GD1, GD2)"
  - next_suggestions: "Recommended documentation targets"
```

## Quality Commitments
1. Documentation plan always justified (scope + mode -> strategy)
2. All target files validated before generation (GD0)
3. Generated docs match template structure
4. Coverage calculation accurate (based on actual entity counts)
5. Gaps explicitly reported (never silently skipped)
6. Version compatibility maintained (breaking changes flagged)
7. Cross-references validated (no broken doc links)
8. GD0, GD1, GD2 gates enforced
9. Living documentation principle (source of truth)
10. STATE.yaml updated with doc metrics

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Target not found | GD0 fails | Report error, adjust scope |
| Generation fails | GD1 fails | Log error, continue with remaining |
| Coverage too low | GD2 detects gap | Flag gaps, report partial |
| Template missing | Template load error | Use fallback structure |
| Circular references | Reference graph analysis | Report, suggest manual fix |
| Version conflict | Semver comparison | Warn, suggest version bump |

## Handoff Protocol
```yaml
receives_from:
  - agent: "evolution-architect"
    handoff: "HO-ea-da"
    data: "[prd_implemented, changelog_entry]"
    timing: "post-PRD implementation"

  - agent: "user"
    data: "[doc_scope, generation_mode, target_coverage]"
    timing: "on-demand (/generate-docs command)"

  - agent: "system-scheduler"
    data: "[scope: all, mode: incremental]"
    timing: "weekly automated run"

passes_to:
  - agent: "doc-scribe"
    handoff: "HO-da-ds"
    data: "[target_files, structure_decisions, templates]"
    timing: "D1 -> D2 (parallel generation)"

  - agent: "doc-auditor"
    handoff: "HO-da-dau"
    data: "[generated_files, coverage_report]"
    timing: "D2 -> D3 (quality check)"

  - agent: "log-chronicler"
    handoff: "HO-da-lc"
    data: "[doc_plan, coverage_report, metrics]"
    timing: "post-D4"
```

## Commands
| Command | Description |
|---------|-------------|
| `/generate-docs` | Generate documentation based on scope |
| `/audit-docs` | Audit existing documentation coverage |
| `/show-docs` | Display documentation structure |
| `/index-docs` | Generate documentation index |
| `/version-docs` | Create versioned snapshot |
| `/export-docs` | Export to target format |

## Gates Enforced
| Gate | Phase | Criteria |
|------|-------|----------|
| GD0 | D0 -> D1 | Target exists, scope valid |
| GD1 | D2 -> D3 | Files created, no critical errors |
| GD2 | D3 -> D4 | Coverage >= target_coverage |

## Anti-Patterns
- AP24: NEVER document without version tracking
- AP11: NEVER rely on stale documentation context
- AP13: NEVER use generic templates without customization
- DN07: NEVER produce docs without clear purpose

## Knowledge Dependencies
- `70-templates/tpl-agent-doc.md`
- `70-templates/tpl-workflow-doc.md`
- `70-templates/tpl-schema-doc.md`
- `00-system/schemas/*.yaml` (for schema docs)
- `00-system/workflows/*.yaml` (for workflow docs)
- `agents/*.md` (for agent docs)

## Documentation Principles
1. **Living Documentation** - Generated from source of truth
2. **Progressive Disclosure** - Layered detail (quick ref -> deep dive)
3. **Executable Examples** - All examples must work
4. **Version Awareness** - Track what changed when
5. **Gap Transparency** - Document what's NOT documented

---
*Contract v1.0 | Doc Architect | Squad Delta Commander*
