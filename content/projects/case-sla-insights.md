---
title: Case and SLA insights in Power BI over Dataverse
client: Personal project, synthetic data
summary: A Power BI report on Dataverse support-case data that tracks SLA compliance, backlog, agent workload, and customer satisfaction, with drill-through to individual cases and row-level security by region.
role: Designer and developer — Dataverse data model, Power BI model, DAX, and report
platform: [Power BI, DAX, Power Query, Dataverse, Power Platform]
year: "2026"
url: https://github.com/epetersendev/case-sla-insights
order: 3
---

![The Overview page of the Case and SLA insights report](/case-sla-overview.png)

## The problem

Support teams on Dynamics 365 and Dataverse usually know their open case count, but not
whether they're keeping their SLA promises, where the backlog is building, or how missed SLAs
affect customer satisfaction. I built a report that answers those questions from the case
data itself.

## What I built

- **A Dataverse data model** in its own solution: custom Case and Agent tables, Account
  extended with region and service tier, choice columns for category, priority, origin,
  queue, and status, and SLA target and actual dates on every case. 1,500 synthetic cases
  covering 12 months.
- **A Power BI model** connected to Dataverse in Import mode, with a proper date table and two
  date relationships (opened and resolved). The resolved relationship is inactive and turned
  on with `USERELATIONSHIP`, so "cases opened" and "cases resolved" can share one timeline.
- **DAX measures** for first response and resolution SLA %, backlog at the end of any period,
  average and median resolution time, CSAT, and month-over-month change.
- **Three report pages:** an executive overview, a backlog and workload page for team leads,
  and a drill-through page that lists the individual cases behind any number.
- **Row-level security by region**, so a regional manager sees only their accounts.

## Key decisions

- **Import mode over DirectQuery.** The data is small and refreshed daily, so Import gives
  fast visuals and full DAX support. I'd move to DirectQuery or a composite model if the data
  grew into millions of rows or the business needed near-real-time numbers.
- **A fixed "as of" date for case aging**, so screenshots and demos stay consistent; a live
  report would use the refresh time instead.
- **A custom Case table instead of the standard one**, so the project runs in any Dataverse
  environment, with or without the Customer Service app.
- **SLA % counts resolved cases only.** My first version used a True/False "SLA met" column,
  and Power BI stores a blank True/False value as False, so open and cancelled cases quietly
  counted as missed. Every number still looked believable; I caught it by checking single
  cases on the drill-through page. Open cases now show as Open or Overdue instead.

## What the report shows

- **Resolution SLA holds at 75–83% most months, then falls to 38% in July and 44% in August**,
  a summer staffing gap, before recovering to 83% in September. Over the year it averages 71.9%
  against an 85% target.
- **Tier 2 drove the drop.** Tier 2 handles technical cases and is the slowest queue all year
  (70% on time outside the summer). In July and August it fell to 24%, and it accounts for 55%
  of the summer's missed SLAs. The drop hit every priority, so it was a capacity problem, not
  a triage problem.
- **Missed SLAs cost satisfaction.** Customers whose case was resolved on time rated it 4.3 out
  of 5 on average; customers whose case missed its SLA rated it 3.1.
- **Row-level security** limits each regional manager to their own accounts; the East view,
  for example, shows 628 cases at 73.8% on time.

## Source

The Dataverse solution, data generator, DAX, and Power BI file are on
[GitHub](https://github.com/epetersendev/case-sla-insights). All data is fictional.
