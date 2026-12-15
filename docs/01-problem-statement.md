# 1. Problem Statement

## Context

Health plans receive HIPAA X12 834 benefit enrollment and maintenance files from the state Medicaid agency (for example DHCS for Medi-Cal) on a daily and intraday cadence. Each record must be applied to the plan's member master system: new enrollments created, demographic and coverage changes applied, terminations and reinstatements recorded, and repeat confirmations ignored.

## Pain points

| # | Problem | Impact |
|---|---------|--------|
| 1 | **Identifier drift.** The member ID (CIN) can be mistyped, replaced, or sent blank. The file may carry the old ID only in a `REF*Q4` segment. | Duplicate members, or updates applied to the wrong person. |
| 2 | **Binary matching.** An identifier match, then a loose Name+DOB fallback. No explicit confidence and no handling of near-ties. | Uncertain cases are either auto-applied (risk) or dumped on analysts (cost). |
| 3 | **Stale values overwrite corrections.** The state may keep resending a value a call-center agent already corrected. | Corrected data regresses; the same fix is made repeatedly. |
| 4 | **Conflicting transactions.** Two transactions in one period can disagree (for example Terminated vs. Active). | Wrong eligibility status. |
| 5 | **Unusable records enter processing.** Invalid dates, unknown aid codes, blank identifiers, repeated transmissions. | Bad data reaches the member population. |
| 6 | **Low explainability.** Reviewers see raw rows with no reasoning. | Slow reviews, inconsistent decisions, weak audit trail. |
| 7 | **Merge side effects are invisible.** Merging duplicates can create overlapping coverage spans. | Capitation and claims impact discovered late. |
| 8 | **Twins, newborns and name changes** look like duplicates or mismatches. | False merges (twins) or missed links (newborn to mother, legal name change). |

## Goals

- Resolve the large majority of records without human effort, **safely**.
- Route uncertain records to the right queue with evidence and a recommended action.
- Guarantee that **no member-to-member merge ever happens silently** and every merge is reversible.
- Provide a complete, reviewable audit trail and governance view of system versus human decisions.

## Non-goals (prototype scope)

- Production integration with a member master or claims system.
- Real PHI or production business rules.
- Medicare, D-SNP/C-SNP or dual-eligible enrollment flows (named as future extensions only).
