---
type: contract
agent: doc-scribe
version: "1.0"
tags:
  - "#type/contract"
  - "#module/documentor"
  - "#squad/delta"
---

# Contract: Doc Scribe

## Identity
- **ID:** doc-scribe
- **Type:** EXECUTOR
- **Layer:** Content Production
- **Squad:** Delta (Documentation)

## Input Schema
```yaml
required:
  - blueprint: "Doc-architect blueprint with outline, scope, tone, audience"
  - doc_type: "tutorial | howto | reference | explanation"
optional:
  - target_length: "word count target (default: determined by type)"
  - examples_required: "minimum number of examples (default: 2)"
  - revision_mode: "draft | revision | polish (default: draft)"
```

## Output Schema
```yaml
primary:
  documentation_file:
    path: "Vault location for generated doc"
    content: "Complete markdown with frontmatter"
    diataxis_type: "Declared type in frontmatter"
    word_count: "Actual word count"
    examples_count: "Number of executable examples included"

secondary:
  - tested_examples: "List of code examples with execution results"
  - internal_links: "List of cross-references created"
  - revision_notes: "Notes for future improvement"
  - quality_self_assessment: "Clarity, completeness, consistency scores"
```

## Quality Commitments
1. Frontmatter includes correct diataxis_type, status, version, last_updated
2. All code examples are tested and execute without error
3. All internal links resolve to existing pages (validated before write)
4. Tone matches target audience (novice: verbose, expert: terse)
5. Reading level appropriate to audience (8th grade for general docs)
6. Three-pass revision (structure, clarity, concision) before delivery
7. Examples progress from simple to complex with annotations
8. Every technical term defined on first use or linked to glossary

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Blueprint ambiguous | Missing required sections | Ask clarifying questions, don't assume |
| Example doesn't execute | Test failure | Debug, fix, retest (max 3 attempts), flag if persistent |
| Target length unrealistic | Blueprint requires 2x estimated | Negotiate scope with doc-architect |
| Link target doesn't exist | Pre-write validation fails | Create placeholder or adjust content |
| Tone inconsistency | Self-audit detects voice drift | Revise affected sections for consistency |

## Handoff Protocol
```yaml
receives_from:
  - agent: "doc-architect"
    handoff: "HO-da-ds"
    data: "[blueprint, target_audience, tone_guidance]"
    timing: "after documentation planning complete"
  - agent: "doc-auditor"
    handoff: "HO-daud-ds"
    data: "[issues_list, priority_fixes]"
    timing: "when existing docs need updates"

passes_to:
  - agent: "doc-auditor"
    handoff: "HO-ds-daud"
    data: "[new_doc_path, request_validation]"
    timing: "after doc completion for quality check"
  - agent: "vault-engineer"
    handoff: "HO-ds-ve"
    data: "[doc_path, index_updates_needed]"
    timing: "after doc written, before index update"
```

## Commands
| Command | Description |
|---------|-------------|
| `/AURUM:tasks:write-doc` | Generate documentation from blueprint |
| `/AURUM:tasks:revise-doc` | Update existing doc based on feedback |
| `/AURUM:tasks:test-examples` | Validate all code examples in doc |

## Gates Enforced
| Gate | Phase | Criteria |
|------|-------|----------|
| GD1 | Pre-write | blueprint complete, examples testable |
| GD1-POST | Post-write | all_examples_tested = true, all_links_valid = true |
