---
type: evolution-proposal
id: "EVO-{{date}}-{{seq}}"
title: "{{Title}}"
status: "{{draft|proposed|approved|implementing|completed|rejected}}"
priority: "{{critical|high|medium|low}}"
impact_area: "{{agent|workflow|knowledge|template|taxonomy|pipeline|vault-structure}}"
source_learnings:
  - "[[LRN-{{date}}-{{seq}}]]"
source_notes:
  - "[[{{note}}]]"
affects_agents:
  - "{{agent-id}}"
affects_files:
  - "{{path}}"
breaking_change: false
rollback_plan: "{{how to revert}}"
tags:
  - "#type/evolution-proposal"
  - "#module/evolution"
  - "#priority/{{level}}"
  - "#status/{{status}}"
created_date: "{{YYYY-MM-DD}}"
approved_date: null
completed_date: null
---

# EVO-{{date}}-{{seq}}: {{Title}}

## Context
{{Why is this evolution necessary? What learnings led to this?}}

## Problem
{{What doesn't work well today?}}

## Proposal
{{What to change, specifically?}}

## Impact Analysis

### Agents Affected
| Agent | What Changes | Risk |
|-------|-------------|------|
| {{agent}} | {{change}} | {{low/medium/high}} |

### Files Affected
| File | Modification | Type |
|------|-------------|------|
| {{path}} | {{what changes}} | {{create/modify/delete}} |

### Principles Preserved
- [ ] H1: Perception Before Judgment
- [ ] H2: Parallelism-First
- [ ] H3: Quality Gates Inviolable
- [ ] H4: Total Traceability
- [ ] H5: Atomic Modularity
- [ ] H6: Mandatory Connection
- [ ] H7: Honest Confidence
- [ ] H8: Graceful Degradation
- [ ] H9: Continuous Reflection
- [ ] H10: Traceable Evolution

## Implementation Steps
1. {{step}}
2. {{step}}
3. {{step}}

## Success Criteria
{{How to know it worked?}}

## Rollback Plan
{{How to revert if it fails?}}

## Traceability
- Learnings: [[LRN-...]]
- Source notes: [[note-...]]
- Extractions: [[EXT-...]]
- Operation logs: [[OP-...]]

## Approval Checklist
- [ ] PRD complete and clear
- [ ] Traceable to learnings
- [ ] Impact estimated
- [ ] Rollback plan defined
- [ ] Does NOT break principles
- [ ] User approved

---
*Proposed by Evolution Architect | {{date}}*
