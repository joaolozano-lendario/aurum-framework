---
type: dashboard
title: "AURUM Dashboard: Vault Health"
tags:
  - "#type/dashboard"
  - "#module/health"
---

# Vault Health Dashboard

## Total Artifacts
```dataview
TABLE WITHOUT ID
  "Total Artifacts in Vault" as "Metric",
  length(rows) as "Count"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
```

## Artifacts by Folder
```dataview
TABLE WITHOUT ID
  "Methodologies" as "Category",
  length(rows) as "Count"
FROM "20-methodologies"
```

```dataview
TABLE WITHOUT ID
  "Frameworks" as "Category",
  length(rows) as "Count"
FROM "21-frameworks"
```

```dataview
TABLE WITHOUT ID
  "Insights" as "Category",
  length(rows) as "Count"
FROM "22-insights"
```

```dataview
TABLE WITHOUT ID
  "Content Ideas" as "Category",
  length(rows) as "Count"
FROM "23-content-ideas"
```

## Confidence Distribution
```dataview
TABLE WITHOUT ID
  confidence as "Confidence",
  length(rows) as "Count"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
WHERE confidence != null
GROUP BY confidence
```

## Artifacts Missing Confidence
```dataview
TABLE id as "ID", title as "Title", type as "Type"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
WHERE confidence = null
LIMIT 20
```

## Artifacts Missing Domain
```dataview
TABLE id as "ID", title as "Title", type as "Type"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
WHERE domain = null
LIMIT 20
```

## Artifacts Missing Source
```dataview
TABLE id as "ID", title as "Title", type as "Type"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
WHERE source = null
LIMIT 20
```

## Recent Activity (Last 7 days)
```dataview
TABLE WITHOUT ID
  dateformat(file.ctime, "yyyy-MM-dd") as "Date",
  length(rows) as "Created"
FROM "20-methodologies" OR "21-frameworks" OR "22-insights" OR "23-content-ideas"
WHERE file.ctime >= date(today) - dur(7 days)
GROUP BY dateformat(file.ctime, "yyyy-MM-dd")
SORT dateformat(file.ctime, "yyyy-MM-dd") DESC
```

## {{ORGANIZATION}} Content
```dataview
TABLE WITHOUT ID
  "AL Artifacts" as "Category",
  length(rows) as "Count"
FROM "AL"
```

## Learning Logs
```dataview
TABLE WITHOUT ID
  "Meta-Learning Logs" as "Category",
  length(rows) as "Count"
FROM "60-meta-learning/logs"
```

---
*AURUM v3.1 Vault Health Dashboard - Updated for new vault structure*
