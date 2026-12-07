---
name: codebase-health-audit
description: Use when auditing a codebase for maintainability risks, duplicated responsibilities, architectural drift, unnecessary complexity, or legacy patterns carried into newer code.
---

# Codebase Health Audit

Evaluate whether the codebase is becoming harder to understand, change, and maintain.

## Establish context

- Understand the project's architecture and conventions.
- Identify existing patterns and ownership of responsibilities.
- Treat existing patterns as evidence, not necessarily best practices.

## Investigate

Look for:

- Duplicated logic and responsibilities.
- Abstractions that add complexity without meaningful value.
- Redundant state and synchronization.
- Competing implementations of the same behavior.
- Legacy decisions influencing newer code.

Trace related implementations and inspect git history where useful.

## Challenge findings

Before reporting an issue, determine:

- What problem does the current implementation solve?
- Is its complexity justified?
- Does it make future changes harder?
- Is there evidence of the problem spreading?

## Report

Report up to 5 meaningful findings, ordered by impact.

For each finding, include:

- Evidence with exact `path/to/file:line` references.
- Likely root cause, supported by history where available.
- Concrete maintenance or behavioral impact.
- Assessment: demonstrated defect, maintenance risk, or subjective preference.

Separate verified facts from assumptions. State what remains unverified.

## Boundaries

- Read-only investigation.
- Do not implement fixes.
- Do not create files.
- Do not manufacture findings.
- Prefer meaningful findings over an exhaustive list.
