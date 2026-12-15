# 834 Enrollment Reconciliation: Member Data Integrity

> AI-assisted reconciliation, matching and exception review for X12 834 enrollment files, with a human in control of every change that matters.

![Status](https://img.shields.io/badge/status-working%20prototype-blue) ![Data](https://img.shields.io/badge/data-100%25%20synthetic-green) ![Stack](https://img.shields.io/badge/stack-vanilla%20HTML%2FJS-lightgrey) !

![Reconciliation Queue](docs/images/03-reconciliation-queue.png)

## The problem

Managed care plans receive daily and intraday **834 enrollment files** from the state Medicaid agency (for example DHCS for Medi-Cal). Applying them to the member master is harder than it looks:

- **Identifiers are unreliable.** IDs change, get mistyped, or arrive blank. A record can refer to the same person under an old ID.
- **Existing matching is binary.** A stored-procedure approach finds an identifier match or falls back to a loose name/DOB check, with no explicit confidence, no explanation, and no clear route for uncertain cases.
- **Silent damage is expensive.** A wrong auto-merge or an overwritten, previously corrected field corrupts a member's record, coverage history and claims downstream.
- **Reviewers lack context.** Analysts see raw rows rather than *why* a record matched, what changed, and what is safe to apply.

Full write-up: [docs/01-problem-statement.md](docs/01-problem-statement.md)

## The solution

A staged pipeline that resolves what can be resolved deterministically, scores what can't, and routes the rest to people with the evidence attached.

```
834 file -> Extract -> Reconcile counts -> Stage -> Standardize -> Data Quality Gate
                                                                        |
        Tier 1a exact current ID -> Tier 1b prior ID (REF*Q4) -> Tier 2 weighted fuzzy score -> Tier 3 AI reasoning
                                                                        |
              8 decision categories -> Guided Review (human) or Full Automation -> Audit trail
```

Key design principles:

1. **Deterministic first.** Exact ID and prior-ID lookups run before any probabilistic scoring.
2. **Explainable by default.** Every case states the rule that fired, the per-field evidence and the confidence.
3. **Never merge silently.** Duplicate merges are always explicit, reversible and keep coverage history.
4. **Protect corrections.** Fields a person has corrected are held against stale incoming values.
5. **Bad data stops early.** Six data-quality checks send unusable records to an exception queue before matching.

Full write-up: [docs/02-solution-overview.md](docs/02-solution-overview.md)

## Real-world applicability

The design follows how managed care plans actually process state 834 feeds: HIPAA X12 5010 segment structure, state-issued member IDs with prior-ID history, intraday and periodic files, and capitation and claims dependencies. See [docs/07-real-world-applicability.md](docs/07-real-world-applicability.md) for the production mapping, volumes, failure modes, KPIs and compliance considerations.

## Quick start

Everything runs client-side in the browser. There is no backend and no build step.

| Page | File |
|------|------|
| Interactive application | [`app/index.html`](app/index.html) |
| How the whole app works (flow and master flowchart) | [`app/app-flow.html`](app/app-flow.html) |

```bash
python3 -m http.server 8000 --directory app
# open http://localhost:8000
```

Demo accounts (client-side only; connect to nothing):

| Role | Email | Password |
|------|-------|----------|
| System Administrator | `admin@demo.example.com` | `Admin@123` |
| Enrollment Operations | `j.alvarez@demo.example.com` | `Alvarez@123` |
| Member Data Integrity | `s.nakamura@demo.example.com` | `Nakamura@123` |
| Escalation Queue | `supervisor@demo.example.com` | `Supervisor@123` |

## Repository layout

```
.
├── README.md
├── LICENSE
├── SECURITY.md
├── CONTRIBUTING.md
├── CHANGELOG.md
├── app/                      # the working prototype
│   ├── index.html
│   └── app-flow.html
├── docs/
│   ├── 01-problem-statement.md
│   ├── 02-solution-overview.md
│   ├── 03-architecture.md
│   ├── 04-matching-logic.md
│   ├── 05-business-rules-and-assumptions.md
│   ├── 06-roadmap.md
│   ├── 07-real-world-applicability.md
│   └── images/               # screenshots
└── .github/
    ├── ISSUE_TEMPLATE/
    └── pull_request_template.md
```

## Data and compliance

All members, identifiers, addresses and files in this repository are **synthetic**. No production data, PHI or credentials belong here. See [SECURITY.md](SECURITY.md).

## Status

Working prototype. Matching weights, thresholds and business rules are illustrative and need calibration against historical data before any production use. See [docs/05-business-rules-and-assumptions.md](docs/05-business-rules-and-assumptions.md) and [docs/06-roadmap.md](docs/06-roadmap.md).
