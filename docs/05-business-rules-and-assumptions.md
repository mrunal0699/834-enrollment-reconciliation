# 5. Business Rules and Assumptions

## Status labels

Each rule in the app's Business Rules page is labeled **Confirmed**, **Proposed**, or **Protected**.

## Assumptions

- All data is synthetic; names, IDs and addresses are fictional.
- Matching weights and thresholds are placeholders. They need calibration using historical data and approval before production.
- Dollar impact is deliberately **not** estimated. Downstream alerts are expressed in member-months.
- Which overlap-reconciliation rule is correct (continuous vs. split) is a policy decision still to be made.
- Gender is captured but weighted 0% by default so existing scores are unchanged.
- A field received blank is treated as "not sent".

## Open questions

- Final approved weights and thresholds.
- Which categories, if any, are eligible for Full Automation in production.
- Retention and audit requirements for decisions and reversals.
- Handling of Medicare, D-SNP/C-SNP and dual enrollment (out of scope for now).
