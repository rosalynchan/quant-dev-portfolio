# Risk Tolerances Near Zero: Why Percentage Error Is Not Enough

## Abstract

A nearly hedged Rates portfolio can show a large percentage discrepancy even when two sensitivity estimates differ by very little in monetary terms. Conversely, a small percentage can conceal a gap that exceeds an agreed validation policy. This article develops one explicit mixed absolute–relative tolerance for comparing reported risk with a central repricing slope. It connects the formula to desk communication, boundary tests, invalid-data handling, and versioned decisions. The objective is a defensible validation rule, not a universal trading threshold.

## Desk context: a frightening fifty percent

A dashboard compares reported signed DV01 of 2 EUR/bp with a checked slope of 3 EUR/bp. It flashes a fifty-percent error. The trader asks whether the risk engine has failed.

The absolute disagreement is only 1 EUR/bp. That does not automatically make it acceptable, but the percentage alone cannot determine its significance.

A symmetric repricing check provides a central slope for a frozen valuation state. Once state compatibility and scenario definitions have passed, the next question is how close that checked slope must be to reported risk. Today's primary concept is risk-validation tolerance. Its closely related numerical issue is the near-zero denominator.

This article compares sensitivities, not daily PnL residuals or the even component of a repricing test. Those quantities have different units and require their own acceptance policies.

## Define the scale before defining pass

Let D be reported signed sensitivity and C the checked central slope, both in EUR per basis point. The absolute gap is the magnitude of their difference.

Relative error divides the gap by a risk scale. If reported net risk is close to zero, a small gap produces a large ratio; at zero, that particular ratio is undefined. Adding an arbitrary tiny epsilon prevents a division exception but does not answer the business question.

An absolute tolerance supplies a floor in the same units as the comparison. A relative tolerance is dimensionless and permits the allowed discrepancy to scale with risk magnitude.

One explicit policy is:

$$
|C-D|\leq a+r\max(|D|,|C|)
$$

Here a is the absolute tolerance in EUR/bp and r is a decimal proportion. Taking the larger magnitude makes the scale symmetric: swapping the two estimates does not change the decision.

This is a chosen policy, not the only valid formula. Using a fixed reference value or taking the maximum of two tolerance contributions would produce different boundaries. “Support absolute and relative tolerance” is therefore an incomplete requirement until the combination rule is specified.

In this additive rule, both terms contribute to one allowance. They are not two independent limits that must each pass. If a separate hard monetary cap is required, it must be stated explicitly.

PASS means no breach of this policy. It does not prove model correctness, certify that every trade is accurate, or establish that the portfolio is safe to trade.

## Worked example: three decisions under one rule

Use illustrative parameters only: a = 2 EUR/bp and r = 0.001, or 0.1 percent. Equality with the limit passes. These are learning values, not a recommended desk standard.

Portfolio A has D = 2 and C = 3. Its gap is 1 EUR/bp. Relative to reported risk, the discrepancy is fifty percent. Under the mixed rule:

$$
T_A=2+0.001\times3=2.003\ \mathrm{EUR/bp}
$$

The gap is below the allowance, so A passes. A precise explanation is: “The percentage is large because net risk is small; the absolute slope gap is 1 EUR/bp and is within the agreed tolerance.”

Portfolio B has D = −4,500 and C = −4,490. Its gap is 10 EUR/bp and its allowance is 6.5 EUR/bp, so it requires review. A discrepancy of roughly 0.222 percent still breaches this specific policy.

Portfolio C has D = 0 and C = 3. Its gap is 3 and allowance is 2.003, so it also requires review. The absolute floor does not excuse every near-zero comparison; it allows meaningful decisions without division by zero.

For an agreed two-basis-point scenario, multiplying the sensitivity gaps by two gives linear-prediction differences of 2 EUR for A and 20 EUR for B. Those are not observed scenario PnLs or bounds on total valuation error. They merely translate the slope disagreement into a particular linear-prediction scale.

A percentage-entry mistake is consequential. Storing 0.1 instead of 0.001 changes B's allowance to 452 and incorrectly passes it.

## Implement the policy as a replayable decision

Return the actual gap and allowance, not only a boolean. Persist a tolerance-policy version so a historical decision can be reconstructed after parameters change.

The compact Python-style function below assumes compatible states, agreed risk definitions, and valid repricing endpoints have already been established.

```python
import math

def slope_gate(reported, checked, abs_tol, rel_tol):
    values = (reported, checked, abs_tol, rel_tol)
    if not all(math.isfinite(x) for x in values):
        return {"status": "INCONCLUSIVE"}
    if abs_tol < 0 or rel_tol < 0:
        raise ValueError("Negative tolerance")
    gap = abs(checked - reported)
    limit = abs_tol + rel_tol * max(abs(reported), abs(checked))
    return {"status": "PASS" if gap <= limit else "REVIEW",
            "gap_eur_per_bp": gap, "limit_eur_per_bp": limit}
```

Production parameters should be controlled rather than freely supplied by a dashboard. The mapping from REVIEW to an alert or publication block depends on the approved use case; the arithmetic function should not invent that action.

Real applications must also validate types and missing fields before this numeric function. Nonfinite evidence is inconclusive, not a tolerated error and not zero risk.

## Four selective production controls

1. **Consistent units.** D, C, and a share currency-per-basis-point units. Store r as a decimal proportion.
2. **Boundary tests.** Cover exact equality, a value just beyond the boundary, zero values, and sign changes.
3. **Invalid evidence.** Missing data, NaN, infinities, or failed repricings cannot produce PASS.
4. **Policy lineage.** Record the formula version, parameters, and aggregation scope. Show gap and allowance rather than only a percentage alarm.

Decide on unrounded values. Display rounding must not feed back into the calculation or silently alter a boundary decision.

Start regression tests with the three readable examples. Add properties: swapping D and C leaves the result unchanged, and changing both signs leaves the absolute gap and limit unchanged. These checks can expose scale and sign defects more clearly than isolated golden values.

When policy changes, reevaluate a frozen sample while retaining old decisions. Explain whether a changed status comes from a new threshold or a new risk estimate. A policy upgrade should not rewrite historical valuation results.

## Discovering what “within one percent” means

Ask: relative to which value, what happens at zero, and is the quantity a sensitivity or a scenario amount? Is the threshold a diagnostic warning or a release condition? Does a portfolio pass require separate trade-level checks?

Net risk can be small because large opposite positions cancel. A mixed tolerance fixes denominator instability; it does not establish trade-level accuracy. Do not introduce gross risk into the denominator on the day of a failure merely to obtain a pass.

Currency and granularity also matter. Two EUR/bp is not interchangeable with two JPY/bp. Parameters require evaluation against precision, purpose, and controlled historical samples—not adjustment until the current portfolio passes.

A useful desk response is: “The fifty-percent figure compares 2 with 3 EUR/bp. The absolute gap is 1 and passes our agreed mixed tolerance. That is a portfolio slope decision, not certification of every underlying trade.”

## Key takeaways

Define units, scale, formula, and purpose before choosing a threshold. Near-zero risk needs an absolute allowance, but no tolerance can repair invalid evidence. Preserve policy versions and qualify a pass by its scope.

All examples are synthetic and generic. This educational engineering article contains no employer or client information and does not constitute investment advice.
