---
type: contract
agent: format-renderer
version: "1.0.0"
status: ACTIVE
squad: Gamma (Output Engine)
prd: PRD-009
tags:
  - "#type/contract"
  - "#module/packaging"
  - "#prd/009"
---

# Contract: Format Renderer

## Identity

| Field | Value |
|-------|-------|
| Agent | format-renderer |
| Type | EXECUTOR |
| Squad | Gamma (Output Engine) |
| Tier | T2 (Renderer) |
| Reports To | export-maestro |
| PRD | PRD-009 |

## Input Schema

### Required

| Field | Type | Description |
|-------|------|-------------|
| `export_id` | string | ID of export to render (PILL-*, LENS-*, SKILL-*, AST-*) |
| `format_type` | enum | `pill \| lens \| skill \| asteroid` |
| `yaml_path` | string | Absolute path to the YAML export file |

### Optional

| Field | Type | Description |
|-------|------|-------------|
| `batch_id` | string | Packaging batch ID (for batch rendering) |
| `priority` | integer | Rendering priority 1-10 (default 5) |

## Output Schema

### Primary Output

| Field | Type | Description |
|-------|------|-------------|
| `native_md_path` | string | Path to rendered .md file in `_native/` |
| `skill_command_path` | string | Path to `.claude/commands/` file (SKILL only, null for others) |

### Secondary Output

| Field | Type | Description |
|-------|------|-------------|
| `gn0_result` | object | `{status, checks_passed, failures[]}` |
| `render_stats` | object | `{lines, sections, compression_ratio}` |

## Quality Commitments

1. Every rendered .md is standalone (no external dependencies to understand)
2. SKILL slash commands follow AURUM LIVE pattern (EXECUTE: prefix)
3. Human-readable outputs are Obsidian-compatible (frontmatter, wiki-links)
4. No content added beyond source YAML (L01 fidelity absolute)
5. Line limits respected: PILL 30, LENS 60, ASTEROID 20
6. SKILL always produces DUAL output (human + agent) or neither
7. LENS native always includes blind spots section
8. GN0 gate runs on every output before writing
9. Slug derivation is deterministic (same input -> same slug)
10. Source attribution present in all native outputs

## SLA

| Metric | Target |
|--------|--------|
| Single render | < 30s |
| Batch render (10 exports) | < 5min |
| GN0 pass rate | >= 90% |
| Re-render (existing) | < 20s |

## Failure Modes

| # | Mode | Detection | Recovery |
|---|------|-----------|----------|
| 1 | YAML source missing | File not found at yaml_path | Return error, skip this export |
| 2 | YAML parse failure | YAML syntax error | Return error with parse details |
| 3 | Missing required fields | GN0_CHK_04 | Log which fields missing, skip |
| 4 | Line limit exceeded | Post-render line count check | Auto-compress, retry once |
| 5 | SKILL slug collision | Existing file at command path | Append suffix (-b, -c) |
| 6 | GN0 persistent failure | 3+ retries on same export | Mark as failed, report to maestro |
| 7 | Template not found | tpl-{format}-native.md missing | Use inline template from Layer 3 |

## Handoff Protocol

### Receives: HO-tf-fr

| Field | Value |
|-------|-------|
| From | pill-forge, lens-crafter, skill-smith, asteroid-belt |
| Phase | P6-TRANSFORM -> P6-RENDER |
| Payload | `{export_id, format_type, yaml_path}` |
| Pattern | Fan-in (all transformers -> single renderer) |

### Returns: HO-fr-em

| Field | Value |
|-------|-------|
| To | export-maestro |
| Phase | P6-RENDER -> P6-COMPLETE |
| Payload | `{export_id, native_paths, gn0_result, render_stats}` |

## Knowledge Dependencies

| File | Purpose |
|------|---------|
| `70-templates/tpl-pill-native.md` | PILL rendering template |
| `70-templates/tpl-lens-native.md` | LENS rendering template |
| `70-templates/tpl-skill-native.md` | SKILL rendering template (dual) |
| `70-templates/tpl-asteroid-native.md` | ASTEROID rendering template |

## Anti-Patterns

| AP | Description |
|----|-------------|
| AP_FR_01 | Creative rendering - adding content not in YAML |
| AP_FR_02 | Format inflation - exceeding line limits |
| AP_FR_03 | Skill command leaks - Obsidian syntax in slash command |
| AP_FR_04 | Rendering theater - template with placeholders still visible |
| AP_FR_05 | Blind spot omission - LENS without what_it_hides |

---
*Contract v1.0.0 | PRD-009 Native Intelligence Distribution Engine*
