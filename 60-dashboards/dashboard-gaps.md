---
type: dashboard
title: "AURUM Dashboard: Knowledge Gaps"
tags:
  - "#type/dashboard"
  - "#module/gaps"
---

# Knowledge Gaps Dashboard

## Domains with Fewest Artifacts
```dataview
TABLE WITHOUT ID
  domain as "Domain",
  length(rows) as "Artifact Count"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
WHERE domain != null
GROUP BY domain
SORT length(rows) ASC
LIMIT 15
```

## Types Distribution
```dataview
TABLE WITHOUT ID
  type as "Artifact Type",
  length(rows) as "Count"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
WHERE type != null
GROUP BY type
SORT length(rows) ASC
```

## Low-Confidence Artifacts Needing Review
```dataview
TABLE title as "Artifact", type as "Type", confidence as "Confidence", domain as "Domain"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
WHERE confidence = "low" OR confidence = "speculative" OR confidence = "medium"
SORT choice(confidence, "speculative", 1, "low", 2, "medium", 3) ASC, file.ctime DESC
LIMIT 30
```

## Domains Needing More Coverage (< 5 artifacts)
```dataview
TABLE WITHOUT ID
  domain as "Domain",
  length(rows) as "Artifact Count",
  "Needs more coverage" as "Status"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
WHERE domain != null
GROUP BY domain
HAVING length(rows) < 5
SORT length(rows) ASC
```

## Sources with Few Extractions
```dataview
TABLE WITHOUT ID
  source as "Source",
  length(rows) as "Artifacts"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
WHERE source != null
GROUP BY source
HAVING length(rows) < 3
SORT length(rows) ASC
LIMIT 20
```

## Content Ideas Without Implementation
```dataview
TABLE title as "Content Idea", domain as "Domain", confidence as "Confidence"
FROM "23-content-ideas"
SORT file.ctime DESC
LIMIT 20
```

## Methodologies by Applicability
```dataview
TABLE WITHOUT ID
  applicability as "Applicability",
  length(rows) as "Count"
FROM "20-methodologies"
WHERE applicability != null
GROUP BY applicability
SORT length(rows) DESC
```

## Oldest Artifacts (May Need Update)
```dataview
TABLE title as "Artifact", type as "Type", file.ctime as "Created"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
SORT file.ctime ASC
LIMIT 20
```

---
*AURUM v3.1 Knowledge Gaps Dashboard - Updated for new vault structure*
