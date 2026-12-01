# Match the Risk to the Opening State Before Explaining Rates PnL

## Abstract

A revised opening valuation does not automatically make an old risk result suitable for PnL explain. Sensitivity belongs to a specific economic state and risk-factor definition. Mixing a corrected opening PV with stale DV01 can create an artificial residual that resembles missing curvature or a pricing defect. This article develops a small controlled example and a practical compatibility contract for front-office Python services.

## The desk question

The opening valuation has been corrected, but the risk calculation has not rerun. To finish the dashboard, someone reuses the old DV01. Rates move up two basis points, and unexplained PnL appears at negative EUR 390.

The trader asks whether the residual is gamma. Before adding a second-order model, the developer should ask a simpler question: does the sensitivity belong to the state being explained?

The previous lesson linked a restated close to the next opening baseline. Today we extend that dependency to risk. The primary concept is risk-baseline consistency; the related concept is diagnosing an explain residual without prematurely assigning a cause.

## Sensitivity is state-dependent

DV01 is not a permanent property attached to a trade identifier. It is evaluated for particular trade economics, market inputs, valuation time, fixings, and model conventions.

When an opening state is revised, risk must be recalculated or explicitly validated for reuse. A reporting-status-only revision may leave economic inputs unchanged. A revision to contractual economics, curves, fixings, or methodology may not.

A small change in PV does not establish a small change in sensitivity. Similar function values need not imply similar local slopes.

Here, signed PV01 means the first-order PV change for a one-basis-point upward movement in a specified rate factor, measured in EUR per basis point. This convention may differ from a desk display that reports a positive DV01 magnitude. Clarify the sign before multiplying.

## Define a controlled explain

Hold the actual corrected trade, valuation date, fixings, methodology, and cashflow scope fixed. Change only one specified parallel market-quote factor, rebuilding curves under the same construction method.

Let $S_0$ be opening signed PV01 and let the factor movement be expressed in basis points:

$$
P_{linear}\approx S_0\Delta q_{bp}
$$

The full-revaluation result is the closing PV minus opening PV under this controlled experiment. It is not the entire daily result including trading activity, cash, time passage, and unrelated drivers.

The residual is full revaluation minus the linear explain. Even with consistent inputs, it need not be zero. Curvature and numerical effects can remain. Compatibility checks must precede any causal diagnosis.

Do not silently replace opening risk with closing risk. That changes the approximation's expansion point. Average-risk attribution or another method may be valid under an explicit specification, but it is not a shortcut for repairing stale input lineage.

## Worked example

Use synthetic supplied valuations for the corrected trade. Opening PV is EUR 101,350. After a two-basis-point upward move in the defined factor, full-revaluation PV is EUR 98,960.

The full-revaluation PnL is negative EUR 2,390. Correct opening signed PV01 is negative EUR 1,200 per basis point; the superseded risk result is negative EUR 1,000.

| Risk used | Linear explain, EUR | Residual, EUR |
| --- | ---: | ---: |
| Stale opening risk | -2,000 | -390 |
| Correct opening risk | -2,400 | +10 |

The EUR 400 difference comes from the risk discrepancy multiplied by the two-basis-point movement. It is not another market loss or an execution charge.

Updating risk changes the explanation, not the full-revaluation endpoint result. Total PnL remains negative EUR 2,390.

The remaining positive EUR 10 has not been proved to be gamma. This example provides no second-order calculation or numerical-convergence evidence. It is simply the residual after a compatible first-order explain.

A downward move reverses the sign of the explain difference caused by the risk mismatch. Avoid diagnostic rules based only on whether unexplained PnL is positive or negative.

## A compact compatibility contract

Risk output should reference the same opening economic state as the valuation it explains, together with a matching factor specification and currency.

```python
from decimal import Decimal

def delta_explain(opening, risk, closing_pv, move_bp):
    for key in ("state_id", "factor_spec", "currency"):
        if opening[key] != risk[key]:
            raise ValueError(f"Incompatible risk baseline: {key}")
    linear = risk["signed_pv01"] * move_bp
    full = closing_pv - opening["pv"]
    return {"full_revaluation": full, "linear_explain": linear,
            "residual": full - linear}

opening = dict(state_id="open-r2", factor_spec="parallel-quote-v1",
               currency="EUR", pv=Decimal("101350"))
risk = dict(state_id="open-r2", factor_spec="parallel-quote-v1",
            currency="EUR", signed_pv01=Decimal("-1200"))
result = delta_explain(opening, risk, Decimal("98960"), Decimal("2"))
```

The state identity represents the full valuation state, not merely a business date. It covers trade version, market snapshot, valuation time, fixings, and model configuration. The factor specification defines the shock coordinate and curve-rebuilding convention.

This is illustrative pseudocode. Production validation also needs finite amounts, unit checks, and a complete risk-factor scope. It does not calculate DV01 or build curves.

## Four selective production controls

1. Reject incompatible baselines. Do not publish a confirmed explain using stale risk against a revised opening state.
2. Match factor coordinates and units. EUR-per-basis-point sensitivity multiplies a basis-point move. Quote risk cannot be paired with zero-rate-node changes, and a parallel sensitivity cannot explain an arbitrary nonparallel move.
3. Assess revision impact. Recalculate affected risk or retain explicit evidence supporting reuse; a small PV delta is insufficient.
4. Separate result status. Full-revaluation PnL can be available while the risk explain remains pending. Missing risk must not become invented loss or a zero-filled residual.

Expose opening-state identity, risk-state identity, and mismatch reason on the dashboard. Before escalating a large residual as a model issue, show whether compatibility checks passed.

Tests should reject an old state, reproduce negative EUR 2,400 explain and positive EUR 10 residual, return zero linear explain for a zero move, and reject incompatible factor definitions. Whether a zero-move residual is also zero depends on whether full revaluation truly held all other drivers fixed.

## Cache hits are not economic proof

A cache keyed only by trade ID and date can return stale sensitivity after an opening correction. Select risk through versioned economic inputs. If an old calculation is reused, validate equivalent inputs rather than relabeling its state identifier.

Likewise, rounded display values are not sufficient reuse evidence. Two displayed DV01 values may match while their underlying precision or bucket distribution differs.

If provisional stale information is allowed for operational reasons, label its origin and limitations clearly. A number on screen is not proof that a confirmed explain is ready.

## Requirement discovery and takeaways

Ask the trader what DV01 sign convention applies, whether risk is quote-based or node-based, whether the movement is parallel, and which inputs the opening revision changed. Clarify whether the requested explain excludes time and cash effects.

A useful response is: “The full-revaluation result is available, but the risk explain is pending a compatible opening sensitivity. Mixing old DV01 would create an artificial residual.”

The core lesson is to establish comparability before diagnosing unexplained PnL. Match the opening state, risk coordinate, units, and experiment boundary. Then investigate the remaining approximation error without forcing it into an unsupported gamma label.

All examples are synthetic and educational, with no confidential employer or client information, proprietary architecture, or investment advice.
