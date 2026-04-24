---
name: social-media-analysis-codex
description: Social media analysis for public accounts, platform comparisons, campaign reviews, and metric-based reporting. Use when Codex must compare accounts, evaluate recent posting periods, build 30-day matrices, document what is publicly verifiable, separate visible metrics from unavailable ones, and turn verified social data into spreadsheets, summaries, or charts.
---

# Social Media Analysis Codex

Use this skill for account comparisons, post-level reviews, and platform reporting with strict data provenance.

## Workflow

1. Define the scope.
   Platform, accounts, date window, and comparison goal.
2. Classify metrics before collecting data.
   Publicly visible, third-party estimated, private/native-only, or unavailable.
3. Build the base table first.
   Do not start with narrative conclusions.
4. Compare only equivalent data.
   Same platform, similar dates, same metric definition.
5. Preserve limitations in every output.
   Missing data stays missing, not zero.

## Core rules

- Do not invent reach, impressions, saves, shares, follower growth, or engagement if the platform does not expose them reliably.
- Label third-party estimates as third-party.
- Use explicit dates and windows such as `2026-03-26 to 2026-04-24`, not vague relative phrasing.
- Distinguish:
  - verified public data
  - third-party estimates
  - non-verifiable metrics
  - data requiring account insights or exports
- If one account has richer data than another, state that the comparison is asymmetric.

## Recommended table structures

### Account summary

Minimum columns:
- account
- platform
- metric
- value
- date or period
- verification class
- source
- note

### Post-level review

Minimum columns:
- date
- account
- post URL or identifier
- format
- likes
- comments
- views or plays
- reach
- source
- verification class

### Thirty-day comparison

Use when the user requests a rolling comparison.

Minimum columns:
- date
- account
- followers
- likes
- comments
- views
- reach
- interactions
- source type
- caveat

## Interpretation rules

- Write the interpretation only after the matrix exists.
- Prefer phrases like:
  - "publicly verifiable data suggests"
  - "the comparison is limited because"
  - "no equivalent current source was found for"
- Avoid phrases that imply certainty when the source basis is partial.

## Deliverables

- Spreadsheet when the user needs reusable analysis.
- HTML or lightweight dashboard when the user needs visualization.
- Short report when the user needs findings plus methodology.

Read [references/social-frameworks.md](references/social-frameworks.md) for metric classes, comparison warnings, and visualization guidance.
