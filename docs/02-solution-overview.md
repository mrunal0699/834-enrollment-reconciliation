# 2. Solution Overview

## Approach

A staged pipeline in which each layer does only what it can do reliably, and anything uncertain is escalated to a person with evidence attached.

## Pipeline

| Step | Name | What it does |
|------|------|--------------|
| 1.0 | Extract | Reads the raw DHCS-style 834 file and parses segments, including `REF*Q4` and `DMG`. |
| 2.0 | Reconcile | Confirms record counts match the source file. |
| 2.5 | Stage | Writes each record to its own staged record before any matching. |
| 3.0 | Standardize | Normalizes name and address formatting; flags newborn-to-mother and linked-ID candidates. |
| Gate | Data Quality | Six deterministic checks; failures go to Data Quality Exceptions and skip matching. |
| 1a | Current ID | Exact match on current CIN. |
| 1b | Prior ID | Exact match on the `REF*Q4` prior identifier via ID history. |
| 2 | Probabilistic | Weighted fuzzy score across name, DOB, CIN and address. |
| 3 | AI reasoning | Handles leftovers: newborn patterns, name variants, household context. Never auto-creates a member. |

## Eight decision categories

Every record lands in exactly one category: **Auto Process**, **Auto Ignore / No Change**, **Potential New Member**, **Possible Duplicate**, **Conflict**, **Protected Field**, **Manual Review**, **Data Quality Error**. A ninth state, **Resolved**, records completion.

## Two resolution modes

- **Guided Review (default):** a person clicks to apply anything that changes data.
- **Full Automation:** the system applies default rules instantly, tags results as auto-resolved, and flags risky ones for optional verification. Data-quality failures and duplicates are never silently resolved.

## Safety features

- Six-rule data quality gate before matching.
- Protected fields: stale incoming values never overwrite a person's correction.
- Blank incoming fields are treated as "not sent" and never erase stored values.
- Reversible merges ("Undo merge") that carry over coverage history.
- Eligibility span reconciliation with an analyst-chosen rule (continuous or split), also reversible.
- Downstream impact alerts for Finance and Claims, expressed in member-months.
- Master Member Index: every ID a person has legitimately held stays linked to one record.
- CIN difference analysis, name-change and twin explanations on each case.

## Governance

AI Governance pages provide a scorecard (system vs. human decisions, override rate, verification, guardrails, model and rules registry, PHI controls), agent activity and MCP source visibility.

## Outcome in the prototype

480 synthetic members and 475 incoming records are processed end to end, with live intraday refresh adding new records every 30 seconds. See the screenshots in [`docs/images`](images/).
