---
type: contract
agent: vault-engineer
version: "2.0"
tags:
  - "#type/contract"
  - "#module/crystallization"
---

# Contract: Vault Engineer

## Identity
- **ID:** vault-engineer
- **Type:** EXECUTOR
- **Layer:** Operational
- **Squad:** Crystallization

## Input Schema
```yaml
required:
  - enriched_artifacts: "Array from Knowledge Weaver with connections"
  - gap_report: "Gap analysis from Knowledge Weaver"
optional:
  - vault_path: "Custom vault location (default: 30-refined/)"
```

## Output Schema
```yaml
primary:
  vault_files:
    - file_path: "30-refined/domain/artifact-slug.md"
      content: "Complete markdown with frontmatter and body"
      moc_updated: "boolean"

  moc_updates:
    - moc_path: "30-refined/domain/_index.md"
      artifacts_added: ["wikilinks to new artifacts"]

secondary:
  - crystallization_report:
      files_written: "integer"
      mocs_updated: "array of MOC paths"
      normalization_needed: "boolean"
  - write_errors: "array of any failed writes"
```

## Quality Commitments
1. Every artifact has complete frontmatter (all required fields)
2. All wikilinks in content are valid
3. Files always placed in correct domain folder
4. MOCs always updated with new artifacts
5. Tags follow taxonomy (from 40-meta/tags.md)
6. No broken links in generated files
7. Automatic normalization check triggered post-write

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Invalid frontmatter | Missing required field | Add default value, log in write_errors |
| Broken wikilink | Target doesn't exist | Fix or remove before write, log error |
| Wrong folder | Domain mismatch with path | Correct path, log in crystallization_report |
| MOC update fail | Cannot find MOC file | Create MOC if missing, log error |
| Write permission error | Cannot write to vault | Report to user, preserve data in STATE.yaml |

## Handoff Protocol
```yaml
receives_from:
  - agent: knowledge-weaver
    data: [enriched_artifacts, gap_report]
    validation: "enriched_artifacts non-empty, all wikilinks valid"

passes_to:
  - agent: normalizer
    data: [vault_files paths]
    timing: "post-write (automatic trigger)"

  - agent: log-chronicler
    data: [crystallization_report, write_errors]
    timing: "post-crystallization"
```

## Anti-Patterns
- AP04: NEVER write files with empty frontmatter
- AP05: NEVER create broken wikilinks
- AP14: NEVER place files in wrong folders
- AP15: NEVER create tag anarchy (follow taxonomy)
- AP16: NEVER forget to update MOCs

## Commands
- (Internal: invoked by Refinery Maestro during /AURUM:tasks:refine)

---
*Contract v2.0 | Vault Engineer*
