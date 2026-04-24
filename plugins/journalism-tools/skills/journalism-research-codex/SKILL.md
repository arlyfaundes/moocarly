---
name: journalism-research-codex
description: Verification, academic writing, social media analysis, and data storytelling for journalism and research tasks. Use when Codex must verify claims or sources, compare public accounts or narratives, build matrices from evidence, draft academically defensible reports, explain methodological limits, or turn verified data into tables, spreadsheets, dashboards, and presentation-ready outputs.
---

# Journalism Research Codex

Use this skill to keep analysis traceable, conservative, and reusable.

## Core workflow

1. Identify the exact object of analysis.
   Accounts, documents, articles, datasets, dates, and comparison period.
2. Separate evidence classes before concluding.
   Verified facts, reasonable inferences, and unresolved gaps.
3. Build a base table before writing narrative analysis.
   Prefer rows that can later become `.csv`, `.xlsx`, `.html`, or charts.
4. State methodological limits explicitly.
   If a platform does not expose reliable public metrics, say that account insights, exports, or API access are required.
5. Produce the final deliverable in reusable form.
   Prefer structured notes, matrices, spreadsheets, slide-ready summaries, or lightweight dashboards.

## Operating rules

- Do not invent social media metrics, reach, impressions, follower growth, engagement, or publication counts.
- Label third-party analytics as third-party, not as native platform data.
- Use explicit dates for time-bounded analysis such as last 7 days, last 30 days, or historical comparisons.
- Distinguish clearly between:
  - verified facts
  - inferences
  - doubts or missing evidence
- Prefer primary or directly inspectable sources. Use third-party summaries only when direct evidence is unavailable and say so.
- If the data is partial, incomplete, or outdated, preserve that limitation in the spreadsheet, chart, and narrative summary.

## Output patterns

### Comparative matrix

Use for account comparisons, source comparisons, or article comparisons.

Minimum columns:
- entity
- platform or source
- metric or variable
- value
- period
- verification status
- source
- note

### Social media analysis

Use for public-account comparisons, narrative tracking, or campaign reviews.

Minimum steps:
1. Verify what is publicly visible and what is not.
2. Record visible metrics and source date.
3. Mark missing metrics as unavailable, not zero.
4. Compare only like with like.
5. Write a short interpretation after the table exists.

Read [references/frameworks.md](references/frameworks.md) when the task needs:
- source verification
- academic writing structure
- social media comparison criteria
- data-storytelling checklist

### Academic or report writing

Use a compact structure:
1. Objective
2. Verified findings
3. Method or source basis
4. Limitations
5. Next steps

Do not overstate causal claims unless the evidence supports them.

## Deliverable guidance

- For spreadsheets, include a provenance note in the workbook.
- For visualizations, graph only verified values and visually label unavailable data.
- For presentation support, summarize the finding in one claim per slide and keep the evidence traceable.
- For newsroom or class use, prioritize clarity over flourish.

## Fast decisions

- Need to verify a claim, source, image, account, or article trail:
  Use this skill and follow the verification flow.
- Need to compare public social accounts:
  Use this skill and build a matrix first.
- Need to write a report, literature-style summary, or method note:
  Use this skill and keep findings, method, and limits separated.
- Need to turn evidence into charts or a dashboard:
  Use this skill after the base table exists.
