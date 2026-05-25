# Engine Manufacturing BI Quality Scorecard

I built this because engine manufacturing BI, quality reporting, and plant operations analytics needs more than a dashboard: it needs a decision artifact that connects source data, analysis, and next actions.

![Engine Manufacturing BI Quality Scorecard](docs/images/dashboard.png)

## What this project is

This project is a scorecard for engine manufacturing BI, quality reporting, and plant operations analytics. It uses synthetic but workflow-shaped data to rank plant KPI-level risks and convert the output into stakeholder-ready recommendations.

## Data sources

- `entities.csv` - 36 plant KPI records
- `daily_metrics.csv` - 5,040 daily operating rows
- `source_events.csv` - 760 event, exception, QA, and stakeholder-request records
- `recommended_actions.csv` - 220 action candidates

## Analysis outputs

- `analysis/executive_findings.md`
- `analysis/analysis_plan.md`
- `analysis/sql_checks.sql`
- `analysis/outputs/priority_queue.csv`

## Recommendation

Use the priority queue to focus stakeholder attention on the plant KPI segments where performance upside, measurement risk, and operational readiness overlap.

## Run locally

```bash
python3 -m http.server 4173
```
