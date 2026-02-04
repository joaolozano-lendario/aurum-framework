---
type: contract
agent: evolution-architect
version: "2.0"
tags:
  - "#type/contract"
  - "#module/evolution"
---

# Contract: Evolution Architect

## Identity
- **ID:** evolution-architect
- **Type:** THINKER
- **Layer:** Tactical
- **Squad:** Evolution

## Input Schema
```yaml
required:
  - learnings: "Array of actionable learnings from Reflexion Engine"
  - system_state: "Current STATE.yaml snapshot"
optional:
  - user_request: "Manual evolution proposal from user"
  - impact_constraints: "Areas to avoid changing"
```

## Output Schema
```yaml
primary:
  evolution_proposals:
    - id: "unique-slug"
      title: "Proposal name"
      type: "agent-update | template-change | workflow-change | knowledge-addition | anti-pattern-addition"
      impact_area: "Which part of system (agent ID, template name, etc.)"
      motivation:
        learning_ids: ["Links to learnings that justify this"]
        problem_statement: "What current pain this solves"
      proposed_changes:
        - file: "Path to file"
          change_type: "add | modify | remove"
          diff: "Before/after or new content"
      expected_impact:
        benefits: ["What improves"]
        risks: ["What might break"]
        affected_contracts: ["Agent contracts impacted"]
      priority: "critical | high | medium | low"
      status: "proposed | approved | in-progress | completed | rejected"

secondary:
  - evolution_notes: "Strategic reasoning, tradeoffs considered"
  - proposal_count: "integer"
```

## Quality Commitments
1. Every proposal grounded in learnings (not speculation)
2. Impact area clearly identified
3. Proposed changes concrete and implementable
4. Risks honestly assessed
5. Affected contracts always listed
6. Priority justified by expected impact
7. No proposals without user approval for critical changes

## Failure Modes
| Mode | Detection | Recovery |
|------|-----------|----------|
| Overcorrection | Proposal too drastic for learning | Reduce scope, split into phases |
| Unclear impact | Cannot predict consequences | Mark as "under-review", request user input |
| Conflicting proposals | Multiple learnings suggest contradictory changes | Consolidate, prioritize, or defer |
| Scope creep | Proposal touches too many areas | Split into multiple proposals |
| Missing risk | Obvious risk not identified | Flag for manual review before approval |

## Handoff Protocol
```yaml
receives_from:
  - agent: reflexion-engine
    data: [learnings array (actionable=true)]
    timing: "post-reflexion"

  - agent: user
    data: [user_request, impact_constraints]
    timing: "manual invocation via /AURUM:tasks:propose-evolution"

passes_to:
  - agent: log-chronicler
    data: [evolution_proposals array, evolution_notes]
    timing: "post-proposal"
    destination: "50-logs/evolution-proposals/"

  - agent: user
    data: [evolution_proposals array]
    timing: "for approval before implementation"
```

## Anti-Patterns
- AP18: NEVER propose changes without reviewing current STATE.yaml

## Commands
- (Internal: auto-triggered by Reflexion Engine when actionable learnings exist)
- /AURUM:tasks:propose-evolution (manual trigger)
- /AURUM:tasks:review-proposals (show pending proposals)

---
*Contract v2.0 | Evolution Architect*
