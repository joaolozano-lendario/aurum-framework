---
type: operation-log
id: "OP-{{date}}-{{seq}}"
operation: "{{refine|extract|synthesize|normalize|reflect}}"
extraction_id: "{{EXT-date-seq}}"
start_time: "{{HH:MM}}"
status: "{{success|partial|failed}}"
input_source: "{{source name}}"
input_type: "{{transcript|article|video|social|book|podcast|conversation|academic}}"
density_score: "{{0-10}}"
lenses_activated:
  - "{{lens}}"
artifacts_created: "{{N}}"
artifacts_by_type:
  methodologies: "{{N}}"
  frameworks: "{{N}}"
  insights: "{{N}}"
  content_ideas: "{{N}}"
  connections: "{{N}}"
connections_created: "{{N}}"
gates_passed: []
gates_failed: []
errors: []
warnings: []
learnings_captured: "{{N}}"
duration_estimate: "{{short|medium|long}}"
tags:
  - "#type/operation-log"
  - "#module/logging"
  - "#status/{{status}}"
---

# OP-{{date}}-{{seq}}: {{Operation}} - {{Source}}

## Summary
{{Brief description of what was processed and outcome}}

## Input
- **Source:** {{source}}
- **Type:** {{type}}
- **Density:** {{score}}/10
- **Word Count:** {{count}}

## Pipeline Execution
| Phase | Status | Agent | Output |
|-------|--------|-------|--------|
| P0 INTAKE | {{status}} | source-decoder | {{output}} |
| P1 DECODE | {{status}} | refinery-maestro | {{output}} |
| P2 EXTRACT | {{status}} | 4 lenses | {{output}} |
| P3 SYNTHESIZE | {{status}} | knowledge-weaver | {{output}} |
| P4 CRYSTALLIZE | {{status}} | vault-engineer | {{output}} |
| P5 DELIVER | {{status}} | refinery-maestro | {{output}} |

## Artifacts Created
{{List of artifacts with links}}

## Quality Metrics
- Gates passed: {{list}}
- Confidence distribution: High={{N}} Medium={{N}} Low={{N}}
- Connections created: {{N}}
- Emergence detected: {{yes/no}}

## Issues & Warnings
{{Any problems encountered}}

## Observations
{{Notable observations about this extraction}}

---
*Logged by Log Chronicler | {{date}}*
