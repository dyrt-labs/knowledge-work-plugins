---
name: analyze
description: Answer data questions -- from quick lookups to full analyses. Use when looking up a single metric, investigating what's driving a trend or drop, comparing segments over time, or preparing a formal data report for stakeholders.
argument-hint: "<question>"
---

# /analyze - Answer Data Questions

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../../CONNECTORS.md).

Answer a data question, from a quick lookup to a full analysis to a formal report.

## Usage

```
/analyze <natural language question>
```

## Workflow

### 1. Understand the Question

Parse the user's question and determine:

- **Complexity level**:
  - **Quick answer**: Single metric, simple filter, factual lookup (e.g., "How many users signed up last week?")
  - **Full analysis**: Multi-dimensional exploration, trend analysis, comparison (e.g., "What's driving the drop in conversion rate?")
  - **Formal report**: Comprehensive investigation with methodology, caveats, and recommendations (e.g., "Prepare a quarterly business review of our subscription metrics")
- **Data requirements**: Which tables, metrics, dimensions, and time ranges are needed
- **Output format**: Number, table, chart, narrative, or combination

### 2. Gather Data

**If a data warehouse MCP server is connected:**

1. Explore the schema to find relevant tables and columns
2. Write SQL query(ies) to extract the needed data
3. Execute the query and retrieve results
4. If the query fails, debug and retry (check column names, table references, syntax for the specific dialect)
5. If results look unexpected, run sanity checks before proceeding

**If no data warehouse is connected:**

1. Ask the user to provide data in one of these ways:
   - Paste query results directly
   - Upload a CSV or Excel file
   - Describe the schema so you can write queries for them to run
2. If writing queries for manual execution, use the `sql-queries` skill for dialect-specific best practices
3. Once data is provided, proceed with analysis

### 3. Analyze

- Calculate relevant metrics, aggregations, and comparisons
- Identify patterns, trends, outliers, and anomalies
- Compare across dimensions (time periods, segments, categories)
- For complex analyses, break the problem into sub-questions and address each

### 4. Validate Before Presenting

Before sharing results, run through validation checks:

- **Row count sanity**: Does the number of records make sense?
- **Null check**: Are there unexpected nulls that could skew results?
- **Magnitude check**: Are the numbers in a reasonable range?
- **Trend continuity**: Do time series have unexpected gaps?
- **Aggregation logic**: Do subtotals sum to totals correctly?

If any check raises concerns, investigate and note caveats.

### 5. Present Findings

**For quick answers:**
- State the answer directly with relevant context
- Include the query used (collapsed or in a code block) for reproducibility

**For full analyses:**
- Lead with the key finding or insight
- Support with data tables and/or visualizations
- Note methodology and any caveats
- Suggest follow-up questions

**For formal reports:**
- Executive summary with key takeaways
- Methodology section explaining approach and data sources
- Detailed findings with supporting evidence
- Caveats, limitations, and data quality notes
- Recommendations and suggested next steps

### 6. Visualize Where Helpful

When a chart would communicate results more effectively than a table:

- Use the `data-visualization` skill to select the right chart type
- Generate a Python visualization or build it into an HTML dashboard
- Follow visualization best practices for clarity and accuracy

## Examples

**Quick answer:**
```
/analyze How many new users signed up in December?
```

**Full analysis:**
```
/analyze What's causing the increase in support ticket volume over the past 3 months? Break down by category and priority.
```

**Formal report:**
```
/analyze Prepare a data quality assessment of our customer table -- completeness, consistency, and any issues we should address.
```

## Dyrt Analysis Context

### Common Analyses
| Analysis | Database | Key Query |
|----------|----------|-----------|
| **Pipeline velocity** | Ops | Average days per stage by deal type |
| **Rep productivity** | Ops | Activities per week per rep (calls, emails, meetings) |
| **Win rate by type** | Ops | closed_won / (closed_won + closed_lost) grouped by `types` |
| **Stale deal aging** | Ops | Days since last activity for non-closed deals |
| **Email campaign performance** | Ops | Open/reply rates from `email_outreach` + views `v_email_analytics`, `v_email_by_rep`, `v_email_weekly` |
| **Pickup volume** | Prod | Daily/weekly bin_scans where scan_type = 'pickup' |
| **Weight collected** | Prod | SUM(net_weight) from weigh_ins by time period |
| **Diversion rate** | Prod | Weight diverted vs total weight processed |
| **Revenue by customer** | Prod | Invoice totals grouped by company |

### Key Metrics
- **MRR** (Monthly Recurring Revenue) — per deal and aggregate, from `sales_pipeline.mrr`
- **Deal count by stage** — from `v_pipeline_summary` or direct query
- **Diversion rate** — percentage of waste diverted from landfill (target: 99%)
- **Pickup count** — daily/weekly from `bin_scans`
- **Weight collected** — from `weigh_ins.net_weight` (in lbs)
- **Activity velocity** — activities per rep per week from `sales_activities`

### Two Databases
Always check which database to query:
- **Production DB** (`query_database`): Operational data — bins, routes, pickups, weigh-ins, invoices
- **Ops DB** (`query_ops_database`): Sales CRM — pipeline, activities, reminders, leads, email outreach

### Sales Team for Rep-Level Analysis
- Anthony, Nick (collection/enterprise sales)
- Luis (farm/feedstock)
- Lee (CEO, sees all)

---

## Tips

- Be specific about time ranges, segments, or metrics when possible
- If you know the table names, mention them to speed up the process
- Always determine which database to query — prod for operations, ops for sales
- For complex questions, Claude may break them into multiple queries
- Results are always validated before presentation -- if something looks off, Claude will flag it
