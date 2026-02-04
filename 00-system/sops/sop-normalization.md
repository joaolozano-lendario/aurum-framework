---
type: sop
title: "SOP: Vault Normalization & Audit"
version: "2.0"
tags:
  - "#type/sop"
  - "#module/normalization"
---

# SOP: Vault Normalization & Audit

## Purpose
Standard procedure for auditing and normalizing vault compliance with AURUM standards.

## Trigger
- User runs `/AURUM:tasks:normalize`
- Automatic post-crystallization check (P4.5)
- Manual audit request
- Pre-export validation

## Pre-Conditions
- [ ] STATE.yaml read
- [ ] Vault path defined
- [ ] Scope defined (full vault OR specific extraction)

## Procedure

### Step 1: Scope Selection
**Agent:** Normalizer
**Action:** Determine audit scope
**Options:**
- Full vault audit (all artifacts)
- Single extraction (all artifacts from one operation)
- Specific domain
- Date range
**Output:** Scope definition

### Step 2: Scan Phase
**Agent:** Normalizer (uses Glob + Grep)
**Action:** Scan all in-scope artifacts
**Checks:**
1. **Frontmatter compliance**
   - Required fields present
   - Valid YAML syntax
   - ID format correct
   - Tags follow taxonomy
2. **Connection requirements**
   - Minimum 2 connections per artifact
   - No broken wikilinks
   - Related notes exist
3. **File structure**
   - Correct folder placement
   - Filename matches ID
   - Extension correct
4. **Content quality**
   - Confidence level present
   - Domain tagged
   - Artifact type correct

**Output:** `50-logs/audits/audit-{date}-{seq}.md`

### Step 3: Report Generation
**Agent:** Normalizer
**Action:** Generate compliance report
**Sections:**
- Overall compliance score (%)
- Violations by type
- Orphan artifacts
- Broken links
- Missing frontmatter
- Folder misplacements
- Tag violations

### Step 4: Quality Gate N1
**Decision:** Is manual fix required?
- compliance >= 95% AND critical = 0 → AUTO PROCEED
- compliance 80-95% OR critical 1-3 → ASK USER (show top issues)
- compliance < 80% OR critical > 3 → FAIL (must fix)

### Step 5: Fix Phase (if approved)
**Agent:** Normalizer
**Action:** Auto-fix non-breaking issues
**Can auto-fix:**
- Add missing required frontmatter fields
- Correct folder placement
- Fix tag syntax
- Update MOC references
**CANNOT auto-fix (requires human):**
- Choose connections (knowledge decision)
- Set confidence levels
- Assign domains
- Resolve ambiguous references

**Output:** Fix report

### Step 6: Verification
**Agent:** Normalizer
**Action:** Re-scan fixed artifacts
**Output:** Post-fix compliance report

### Step 7: Log & Reflect
**Agent:** Log Chronicler
**Action:** Log normalization operation
**Output:** `50-logs/operations/OP-{date}-{seq}.md`

## Post-Conditions
- [ ] Compliance report generated
- [ ] Fixes applied (if approved)
- [ ] Re-scan completed
- [ ] Operation logged
- [ ] User notified of results

## Decision Matrix

| Compliance | Critical Issues | Action |
|------------|----------------|--------|
| >= 95% | 0 | AUTO PASS |
| 80-95% | 0 | ASK USER |
| >= 80% | 1-3 | ASK USER |
| < 80% | any | FAIL |
| any | > 3 | FAIL |

## Anti-Patterns to Watch
- AP04: Never auto-fix knowledge decisions
- AP05: Never modify original extraction IDs
- AP06: Never delete user content without confirmation
- AP19: Never run normalization during extraction

---
*AURUM v2.0 SOP*
