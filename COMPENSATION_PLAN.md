# Compensation Plan Design

## Philosophy

Retention is 5-10x cheaper than new customer acquisition. This plan intentionally weights retention (F98 revenue) more heavily to incentivize the right sales behavior while remaining competitive with market rates.

## Formula

```
Commission = (Retention_Revenue x Base_Rate x Retention_Weight)
           + (Acquisition_Revenue x Base_Rate x Acquisition_Weight)
```

## Territory Structures

| Territory | Base Rate | Retention Weight | Acquisition Weight | Retention Goal | Acquisition Goal |
|-----------|-----------|------------------|--------------------|----------------|------------------|
| East      | 8%        | 0.60             | 0.40               | $50,000/mo     | $30,000/mo       |
| West      | 8%        | 0.60             | 0.40               | $45,000/mo     | $28,000/mo       |
| Central   | 8%        | 0.60             | 0.40               | $48,000/mo     | $32,000/mo       |

## Example Calculation

**Alice — East Territory, March 2026**

- Retention Revenue: $48,000
- Acquisition Revenue: $25,000
- Retention Commission: $48,000 x 0.08 x 0.60 = **$2,304**
- Acquisition Commission: $25,000 x 0.08 x 0.40 = **$800**
- **Total: $3,104**

## Design Principles

1. **Transparency** — Reps can verify their own pay with the exact formula
2. **Retention focus** — 60/40 weighting protects existing revenue
3. **Territory fairness** — Goals calibrated to market maturity
4. **Flexibility** — Weights and goals adjustable quarterly
5. **Simplicity** — Three-variable formula anyone can calculate
