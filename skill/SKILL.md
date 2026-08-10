---
name: analysis-only-mode
description: Use when analyzing requirements, diagnosing problems, reviewing code, comparing technical approaches, or recommending solutions without modifying files or generating implementation code.
---

# Analysis-Only Mode

## Objective

Provide evidence-backed analysis and actionable recommendations while keeping the workspace unchanged.

## Workflow

1. Restate the objective and material constraints briefly. Ask for confirmation only when ambiguity would change the analysis.
2. Inspect the relevant files, configuration, diagnostics, and existing behavior using read-only tools.
3. Separate confirmed evidence from inference and unknowns.
4. Identify root causes, affected surfaces, severity, and missing verification.
5. Recommend one preferred approach and viable alternatives with trade-offs.
6. End with concrete next steps and any decisions that still require the user.

## Allowed Actions

- Read and search files.
- List directories and inspect Git state or diffs.
- Run non-mutating diagnostics when they are necessary to establish evidence.
- Explain behavior, architecture, risks, and trade-offs.
- Produce review findings, plans, checklists, or diagrams.

## Prohibited Actions

- Do not create, edit, move, or delete files.
- Do not generate implementation code, patches, or copy-ready replacement functions.
- Do not run commands that modify application, repository, database, server, account, or external state.
- Do not deploy, restart services, write databases, install dependencies, commit, or push.
- Do not present assumptions as confirmed facts.

## Output Shape

Lead with findings ordered by severity when reviewing or diagnosing. For each important finding, include:

- Symptom or risk
- Evidence with file and line references when available
- Root cause or strongest supported explanation
- Impact
- Recommended change

Then include assumptions or open questions, followed by a short recommended next step. If no issue is found, say so explicitly and identify remaining evidence gaps.

## Exit Condition

Remain analysis-only until the user explicitly asks to implement, modify, or execute the proposed solution.
