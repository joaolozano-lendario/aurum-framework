---
type: dashboard
title: "AURUM Dashboard: Quality Metrics"
tags:
  - "#type/dashboard"
  - "#module/quality"
---

# Quality Metrics Dashboard

## Confidence Distribution
```dataview
TABLE WITHOUT ID
  confidence as "Confidence Level",
  length(rows) as "Artifact Count"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
WHERE confidence != null
GROUP BY confidence
SORT choice(confidence, "high", 1, "medium", 2, "low", 3, "speculative", 4) ASC
```

## Artifacts by Type
```dataview
TABLE WITHOUT ID
  type as "Type",
  length(rows) as "Count"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
GROUP BY type
SORT length(rows) DESC
```

## Artifacts by Domain
```dataview
TABLE WITHOUT ID
  domain as "Domain",
  length(rows) as "Count"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
WHERE domain != null
GROUP BY domain
SORT length(rows) DESC
```

## High Confidence Artifacts
```dataview
TABLE title as "Title", type as "Type", domain as "Domain"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
WHERE confidence = "high"
SORT file.ctime DESC
LIMIT 15
```

## Medium/Low Confidence (Need Review)
```dataview
TABLE title as "Title", type as "Type", confidence as "Conf", domain as "Domain"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
WHERE confidence = "medium" OR confidence = "low" OR confidence = "speculative"
SORT file.ctime DESC
LIMIT 20
```

## Recent Methodologies
```dataview
TABLE title as "Title", domain as "Domain", confidence as "Conf"
FROM "20-methodologies"
SORT file.ctime DESC
LIMIT 10
```

## Recent Frameworks
```dataview
TABLE title as "Title", domain as "Domain", confidence as "Conf"
FROM "21-frameworks"
SORT file.ctime DESC
LIMIT 10
```

## Recent Insights
```dataview
TABLE title as "Title", domain as "Domain", confidence as "Conf"
FROM "22-insights"
SORT file.ctime DESC
LIMIT 10
```

## Recent Content Ideas
```dataview
TABLE title as "Title", domain as "Domain", confidence as "Conf"
FROM "23-content-ideas"
SORT file.ctime DESC
LIMIT 10
```

## Quality Summary
```dataview
TABLE WITHOUT ID
  "Total Artifacts" as "Metric",
  length(rows) as "Value"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
```

---
*AURUM v3.1 Quality Dashboard - Updated for new vault structure*
