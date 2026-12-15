# 7. Real-World Applicability

This document explains how the prototype maps to production reality for a managed care plan processing state Medicaid enrollment feeds (modeled on Medi-Cal 834 files from DHCS). It is design guidance, not a statement about any specific organization's systems.

## 1. The real data it operates on

| Prototype concept | Real-world equivalent |
|-------------------|-----------------------|
| 834 record | HIPAA X12 5010 834 (Benefit Enrollment and Maintenance), implementation guide 005010X220A1 |
| Member ID (CIN) | State-issued client identifier carried in the member loop; the primary matching key |
| Prior ID (Tier 1b) | `REF*Q4` prior/linked member ID, used when the state reissues or consolidates identifiers |
| Name / DOB / Gender | `NM1*IL`, `DMG` segments |
| Address and county | `N3` / `N4` segments plus county codes |
| Aid code | Medi-Cal aid code identifying the eligibility category; invalid codes are a data-quality failure |
| Eligibility status and spans | `INS` maintenance type and `DTP` coverage dates, building enrollment, termination and reinstatement history |
| Staging record | Staging table populated by the extract step, one row per member transaction |

## 2. Operating model

- **Cadence.** Plans typically receive frequent incremental files (daily, with intraday updates) plus periodic full-file reconciliation. The prototype simulates the intraday feed with new records every 30 seconds.
- **Volume.** Real files range from hundreds to many thousands of transactions per day for a mid-sized plan. The prototype's 475 records illustrate category mix, not scale. Production needs batch processing, indexing on CIN and DOB, and blocking strategies for fuzzy matching so the Tier 2 comparison does not scan the whole member population.
- **Ownership.** Enrollment operations works the queues; a member data integrity team owns duplicates and merges; finance and claims consume downstream alerts; compliance reviews AI governance.

## 3. Real failure modes the design targets

| Failure mode | How the design handles it |
|--------------|---------------------------|
| CIN transposition or typo | CIN difference analysis; routed to Manual Review or Possible Duplicate, never auto-merged |
| ID reissued by the state | Tier 1b via `REF*Q4` and the Master Member Index crosswalk |
| Stale value resent after a correction | Protected Field category holds the correction |
| Contradictory transactions in one period | Conflict category, reviewer picks the source |
| Newborn enrolled before own ID or under mother's details | Tier 3 household and newborn pattern, linked rather than duplicated |
| Twins | Explicit twin explanation; never merged |
| Legal name change | Name-change explanation; same person, field update |
| Merge creates overlapping coverage | Overlap flagged, span reconciliation by analyst, Finance and Claims alert |
| Wrong merge discovered later | Undo merge restores the record and removes only what the merge added |

## 4. What production would require

1. **Persistence and scale:** staging and member tables in a relational database, an audit store, and a job scheduler.
2. **Calibration:** tune weights and thresholds on historical, de-identified outcomes; measure per-category precision and recall before enabling any automation.
3. **Integration:** a governed, single write path to the member master and a feed to finance for capitation reconciliation.
4. **AI controls:** evaluation set, prompt and model versioning, a second verification agent, confidence gating, and a human override path.
5. **Security and compliance:** HIPAA safeguards, role-based access, encryption in transit and at rest, minimum-necessary PHI exposure, immutable audit logs, retention policy, and security review of the AI data path.
6. **Resilience:** idempotent file processing (duplicate transmissions are already a DQ rule), replay of failed files, alerting on late or missing feeds.

## 5. How success would be measured

| KPI | Why it matters |
|-----|----------------|
| Auto-resolution rate by category | Effort saved |
| False-merge rate (target: zero silent merges) | Data safety |
| Override rate of system decisions | Trust in matching |
| Time to resolve exceptions | Analyst productivity |
| Duplicate-member rate in the master | Long-term data quality |
| Records rejected by the DQ gate, by reason | Upstream feed quality |
| Downstream corrections (claims, capitation) attributed to enrollment errors | Business impact |

## 6. Rollout approach

1. **Shadow mode:** run alongside the current process and compare outcomes without applying changes.
2. **Guided Review:** analysts approve every change; capture overrides to improve rules.
3. **Selective automation:** enable Full Automation only for low-risk categories (for example Auto Ignore) once metrics justify it.
4. **Expand:** widen scope as confidence grows; keep duplicates, conflicts and data-quality errors human-reviewed.

## 7. Limits of the prototype

Synthetic data, browser-only state, simulated AI tier, and illustrative thresholds. It demonstrates the decision logic and review experience, not production throughput or accuracy.
