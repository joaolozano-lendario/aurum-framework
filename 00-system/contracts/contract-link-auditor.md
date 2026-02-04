---
type: contract
agent: link-auditor
version: "1.0"
tags:
  - "#type/contract"
  - "#module/normalizer"
  - "#squad/omega"
---

# Contract: Link Auditor

## Identity
- **ID:** link-auditor
- **Type:** EXECUTOR
- **Layer:** Network Integrity
- **Squad:** Omega (Normalizer)

## Input Schema
```yaml
required:
  - scope: "Vault path or specific files to audit"
optional:
  - check_type: "validate | orphans | topology | all (default: all)"
  - repair_mode: "report_only | interactive | batch_safe (default: report_only)"
  - include_external: "boolean - check external URLs (default: false, slow)"
```

## Output Schema
```yaml
primary:
  link_health_report:
    total_links: "Count of all links (wiki + markdown + embeds)"
    broken_links: "Array of {file, link, line, type, suggestions}"
    orphan_count: "Files with zero inbound links (excluding exceptions)"
    health_score: "0-100 based on broken_rate and orphan_rate"

secondary:
  - graph_metrics: "Nodes, edges, avg_degree, connected_components, diameter, clustering_coefficient"
  - hubs: "Top 10 nodes by degree centrality"
  - isolates: "Files with degree=0 or in disconnected components"
  - repair_suggestions: "High confidence fuzzy matches and create_placeholder options"
```

## Quality Commitments
1. Zero tolerance for broken links in MOCs (critical navigation infrastructure)
2. All link types validated: [[wiki]], [markdown](path), ![[embeds]], [[file#heading]], [[file#^block]]
3. Orphan detection excludes documented exceptions (MOCs, index files, templates, inbox)
4. Fuzzy match suggestions only when confidence >= 85% (Levenshtein distance <= 2)
5. Graph topology metrics computed for vaults with < 1000 files (performance)
6. Referential integrity checked bidirectionally when enabled
7. Repair suggestions include exact line numbers and old_string/new_string for Edit tool
8. False positive rate < 5% (validated against Obsidian graph view)

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Case-sensitivity mismatch | Link works on Windows, breaks on Unix | Flag with OS-specific warning |
| Circular dependency in derived_from | DFS cycle detection | Report cycle path, suggest break point |
| Performance degradation | Audit takes >10 min | Switch to incremental/sample mode |
| External URL timeout | HTTP request > 30s | Skip external checks, log warning |
| Ambiguous fuzzy match | Multiple candidates >80% confidence | Present all options, require user choice |

## Handoff Protocol
```yaml
receives_from:
  - agent: "normalizer"
    handoff: "HO-norm-la"
    data: "[vault_path, audit_trigger]"
    timing: "part of normalization pipeline (after schema-enforcer)"
  - agent: "knowledge-weaver"
    handoff: "HO-kw-la"
    data: "[newly_created_links, validate_targets]"
    timing: "after connection synthesis to verify link validity"

passes_to:
  - agent: "vault-engineer"
    handoff: "HO-la-ve"
    data: "[broken_links_in_wrong_folders, structural_issues]"
    timing: "when link issues indicate file organization problems"
  - agent: "normalizer"
    handoff: "HO-la-norm"
    data: "[link_health_report, gate_pass_status]"
    timing: "completion of link audit phase"
```

## Commands
| Command | Description |
|---------|-------------|
| `/AURUM:tasks:audit-vault` | Full vault link integrity audit (delegated from normalizer) |
| `/AURUM:tasks:check-links` | Quick link validation only |
| `/AURUM:tasks:fix-links` | Interactive or batch repair mode |

## Gates Enforced
| Gate | Phase | Criteria |
|------|-------|----------|
| GL0 | Link validation | broken_link_rate < 5% (warning), < 1% (pass) |
| GL1 | Orphan detection | orphan_rate < 10% (warning), < 5% (pass) |
| GL2 | Graph integrity | connected_components = 1, no critical bridges broken |
