---
type: dashboard
title: "AURUM Dashboard: Knowledge Graph"
tags:
  - "#type/dashboard"
  - "#module/connections"
---

# Knowledge Graph Dashboard

## All Artifacts with Outgoing Links
```dataview
TABLE title as "Artifact", type as "Type", length(file.outlinks) as "Outlinks"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
SORT length(file.outlinks) DESC
LIMIT 30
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

## Cross-Reference: Methodologies
```dataview
TABLE title as "Methodology", domain as "Domain", source as "Source"
FROM "20-methodologies"
SORT file.ctime DESC
LIMIT 15
```

## Cross-Reference: Frameworks
```dataview
TABLE title as "Framework", domain as "Domain", source as "Source"
FROM "21-frameworks"
SORT file.ctime DESC
LIMIT 15
```

## Cross-Reference: Insights
```dataview
TABLE title as "Insight", domain as "Domain", source as "Source"
FROM "22-insights"
SORT file.ctime DESC
LIMIT 15
```

## Cross-Reference: Content Ideas
```dataview
TABLE title as "Content Idea", domain as "Domain", source as "Source"
FROM "23-content-ideas"
SORT file.ctime DESC
LIMIT 15
```

## Artifacts by Source
```dataview
TABLE WITHOUT ID
  source as "Source",
  length(rows) as "Artifacts"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
WHERE source != null
GROUP BY source
SORT length(rows) DESC
LIMIT 20
```

## Recent Artifacts (Last 7 days)
```dataview
TABLE id as "ID", title as "Title", type as "Type"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
WHERE file.ctime >= date(today) - dur(7 days)
SORT file.ctime DESC
```

## Growth Over Time
```dataview
TABLE WITHOUT ID
  dateformat(file.ctime, "yyyy-MM-dd") as "Date",
  length(rows) as "Artifacts Created"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
GROUP BY dateformat(file.ctime, "yyyy-MM-dd")
SORT dateformat(file.ctime, "yyyy-MM-dd") DESC
LIMIT 14
```

---
*AURUM v3.1 Knowledge Graph Dashboard - Updated for new vault structure*
