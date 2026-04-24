---
name: data-visualization-codex
description: Data visualization for verified tables, spreadsheets, comparative matrices, and presentation-ready reporting. Use when Codex must transform structured data into charts, dashboards, HTML visualizations, Excel-ready layouts, or concise visual summaries while preserving data provenance, labeling missing values correctly, and avoiding misleading comparisons.
---

# Data Visualization Codex

Use this skill after the base table already exists.

## Core rule

Do not visualize first and ask questions later. Confirm the structure and meaning of the data before choosing a chart.

## Workflow

1. Inspect the table.
   Identify columns, metric definitions, date range, units, and missing values.
2. Check comparability.
   Same period, same unit, same platform, same metric definition.
3. Classify data quality.
   Verified, estimated, partial, outdated, or unavailable.
4. Choose the simplest chart that matches the question.
5. Label provenance and caveats directly in the output.

## Chart selection

### Use bars

When comparing a few verified values across accounts, categories, or periods.

### Use lines

When showing a true time series with repeated measurements over time.

### Use tables

When the data is sparse, asymmetric, or too incomplete for a chart.

### Use dot plots

When comparing a small number of values and emphasizing scale without heavy decoration.

### Avoid pies

Unless the categories form a clear whole and the proportions are few and stable.

## Non-negotiable rules

- Missing data is not zero.
- Estimated data must be labeled as estimated.
- Public data and private native insights should not be blended without warning.
- If a chart could imply certainty beyond the evidence, prefer a table.
- Every visual output should include:
  - source
  - date or period
  - caveat if data is partial

## Output types

### HTML dashboard

Use when the user wants a lightweight, shareable visual output with cards, charts, and notes.

### Spreadsheet support

Use when the user wants chart-ready sheets, summary tabs, or visual structures in Excel-compatible format.

### Presentation summary

Use when the user needs one clear finding per slide with supporting numbers and a short methods note.

## Fast decision guide

- Need to compare accounts:
  use bars or a comparison table.
- Need to show a 30-day trend:
  use lines if the time series is complete.
- Need to show incomplete evidence:
  use a table plus a short written note.
- Need a visual report from an `.xlsx` or `.csv`:
  build an HTML dashboard or chart sheet after checking the columns.

Read [references/visual-frameworks.md](references/visual-frameworks.md) for chart choices, warning labels, and narrative templates.
