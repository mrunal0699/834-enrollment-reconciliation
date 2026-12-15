# 4. Matching Logic

## Tier 2 weighted score (defaults)

| Field | Weight | Comparison |
|-------|--------|------------|
| CIN | 40% | Exact |
| Last name | 25% | Fuzzy |
| Date of birth | 15% | Exact |
| First name | 15% | Fuzzy |
| Address | 5% | Fuzzy |
| Gender | 0% | Captured and compared; weight configurable |

## Thresholds (defaults, configurable)

| Parameter | Value |
|-----------|-------|
| High confidence | 80% |
| Medium confidence floor | 50% |
| Duplicate gap, medium confidence | 7% |
| Duplicate gap, high confidence | 5% |

## Decision tree on the top and second candidates

| Condition | Outcome |
|-----------|---------|
| Top < 50%, or no candidates | Fall through to Tier 3 |
| Top 50-79%, second within 7% and also >= 50% | Possible Duplicate |
| Top 50-79%, no close second | Manual Review |
| Top >= 80%, second within 5% | Possible Duplicate |
| Top >= 80%, no close second | Identity established; field-diff step categorizes |

## Field-diff categorization (after identity is established)

| Situation | Category |
|-----------|----------|
| At least one field changed, none protected, no conflict | Auto Process |
| Nothing changed | Auto Ignore / No Change |
| Changed field is protected and incoming equals the old, wrong value | Protected Field |
| Identity certain, but a separate transaction disagrees | Conflict |

## Data quality checks (before matching)

1. Missing name (both first and last blank)
2. No usable identifier (CIN blank and DOB missing or invalid)
3. Invalid date of birth
4. Invalid aid code (valid: M1, M2, M3, A1, A2, P1, P2)
5. Invalid eligibility value (valid: Active, Terminated)
6. Duplicate transaction within the same file

## Note on the prototype

The prototype computes one weighted score in a single pass and attaches the tier badge afterward based on which signal explains the result. The resulting decision is identical to the sequential cascade proposed for production.
