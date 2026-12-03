# When Delta-Gamma Stops Being Enough: Define an Approximation Envelope

## Abstract

A successful local curvature test does not authorize the same approximation at every shock size. Rates tools need an explicit approximation envelope: a controlled set of inputs, directions, and movements for which error has been assessed against full revaluation. This article uses synthetic scenario results to turn a small-move validation into a practical routing policy, while separating an observed error from a prospective guarantee.

## The desk request

A trader has seen a delta-gamma approximation match a two-basis-point scenario. Now the trader wants a twenty-basis-point scenario immediately, without waiting for the pricer.

The tempting response is to reuse the same coefficients because gamma was validated yesterday. The more useful response is to identify the tested range and the acceptable amount error.

Yesterday's lesson estimated curvature from independent symmetric repricings. Today the primary concept is an approximation envelope. The related engineering decision is routing out-of-envelope requests to full revaluation rather than presenting an unvalidated estimate as confirmed.

## Keep the experiment comparable

Use one corrected trade and one defined parallel market-quote shock. Freeze valuation date, fixings, model configuration, and cashflow scope, rebuilding curves consistently. This is a controlled scenario calculation, not an entire day's PnL.

Let the opening signed PV01 be negative EUR 1,200 per basis point and local curvature be EUR 5 per basis point squared. For movement $x$ in basis points, the approximation is:

$$
P_{DG}(x)=-1200x+\frac12(5)x^2
$$

The quadratic term improves a local expansion. It does not make the expression a global pricing function. Higher-order behavior, changing sensitivities, numerical effects, or nonsmooth features can become important as a scenario moves away from the opening state.

A stable estimate across small calculation bumps answers a different question from accuracy over a large scenario range. The estimation bump and the requested shock must remain distinct.

## Worked scenario comparison

The following full-revaluation PnLs are supplied synthetic test results. They extend the previous local example but deliberately depart from its quadratic behavior at larger moves.

| Upward shock, bp | Delta-gamma PnL, EUR | Full PnL, EUR | Absolute error, EUR |
| --- | ---: | ---: | ---: |
| 2 | -2,390 | -2,390 | 0 |
| 5 | -5,937.5 | -5,935 | 2.5 |
| 10 | -11,750 | -11,720 | 30 |
| 20 | -23,000 | -22,700 | 300 |

At twenty basis points, the linear term is negative EUR 24,000 and the quadratic term is positive EUR 1,000. The approximation is therefore negative EUR 23,000, while full revaluation gives negative EUR 22,700.

The EUR 300 discrepancy is approximation error relative to the chosen pricer, not another economic loss to deduct. Replacing the estimate changes the reported scenario result; adding the error as an independent charge would misstate the calculation.

Suppose an illustrative policy allows at most EUR 25 absolute error per test scenario. The five-basis-point result passes, ten fails, and twenty fails. Zero error at two basis points does not rescue the larger scenarios.

EUR 25 is an educational policy choice, not an industry standard. A real threshold must be approved for the product, size, use case, and operational consequences.

## What the test does and does not establish

These rows establish observed error at four positive shocks for one frozen state. They do not prove that every intermediate point is within tolerance, that negative shocks behave similarly, or that tomorrow's portfolio is covered.

A prospective fast-path envelope needs an appropriate validation grid, both directions where relevant, and a controlled applicability definition. It should specify the opening-state family, factor direction, model version, supported range, test evidence, and policy identity.

For illustration, assume a separate approved validation process has authorized a five-basis-point radius for a compatible scope. The table alone is not that approval. The routing example below consumes the approval; it does not infer one from a single passing row.

## A compact routing contract

Do not run full revaluation merely to decide whether every fast-path request can avoid full revaluation. Instead, use previously approved applicability evidence for routing, then run periodic or selected shadow comparisons to challenge that evidence.

```python
from decimal import Decimal

def route_scenario(move_bp, *, compatible, approved_radius_bp):
    if (not compatible or approved_radius_bp is None
            or abs(move_bp) > approved_radius_bp):
        return {"method": "FULL_REVALUATION", "status": "PENDING"}
    return {"method": "DELTA_GAMMA", "status": "APPROXIMATE"}

route = route_scenario(
    Decimal("20"), compatible=True,
    approved_radius_bp=Decimal("5"),
)
```

Compatibility is an upstream determination, not a caller-controlled shortcut. The radius must be nonnegative and come from an approved versioned policy. Real implementations also validate finite moves, units, and factor identity.

If full revaluation is unavailable, pending does not become confirmed approximation. A clearly labeled indicative estimate may be displayed only under an explicit desk policy.

## Four production considerations

1. Bind the envelope to its applicability scope. A changed trade, state, factor direction, or model may invalidate previous approval.
2. Preserve method and status. Distinguish approximate, pending full revaluation, and completed full results; do not silently substitute one for another.
3. Monitor amount error through controlled shadow tests. A breach should trigger review or suspension of the affected envelope, not automatic widening.
4. Retain failed or unavailable full-revaluation states. A timeout is not evidence that delta-gamma was accurate.

Near-flat portfolios make percentage-only tolerances unreliable because net PnL may be close to zero. Amount error is an important reference, though a real policy can combine absolute and other criteria.

Tests should cover the boundary, a move just beyond it, incompatible state, missing approval, and pricer failure. Verify that a completed full result replaces the provisional estimate rather than being added to it.

## Requirement discovery and takeaways

Ask what decision the scenario supports, what amount error is acceptable, which shocks were tested, and whether a provisional number may be shown while full revaluation runs. Clarify the response-time target separately from the accuracy contract.

A useful desk response is: “The two-basis-point test passed, but the twenty-basis-point scenario is outside the approved envelope. I can queue full revaluation and show an explicitly indicative estimate only if policy allows it.”

The lesson is not that large shocks always fail or that more Greeks are always necessary. It is that every approximation needs a stated domain and evidence. Route on approved applicability, validate against a consistent pricer, and never confuse a fast answer with a confirmed one.

All examples are synthetic and educational, with no confidential employer or client information, proprietary architecture, or investment advice.
