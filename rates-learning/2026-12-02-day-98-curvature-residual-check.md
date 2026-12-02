# Is the Rates PnL Residual Really Curvature? Test the Prediction

## Abstract

A small residual after a consistent first-order Rates PnL explain is not automatically gamma. Curvature becomes a credible explanation when independently computed symmetric repricings predict the residual's amount, direction, and scaling. This article uses one controlled rate factor to estimate second-order sensitivity, test it against a larger move, and distinguish genuine validation from fitting a number merely to force reconciliation.

## The desk question

Yesterday's controlled example produced negative EUR 2,390 full-revaluation PnL and negative EUR 2,400 linear explain. The positive EUR 10 residual remained after risk and opening valuation were aligned.

The trader asks whether the EUR 10 can now be labeled gamma PnL. The developer should not simply rename unexplained PnL. The next step is to generate additional evidence.

The primary concept today is curvature validation. The closely related numerical issue is bump-size stability. We use a single parallel market-quote factor, not a multidimensional cross-gamma calculation.

## Freeze the experiment

Keep the corrected trade, opening market snapshot, valuation date, fixings, model, and cashflow scope unchanged. Move only the specified quote factor and rebuild curves using the same method.

Let $x$ be the scenario movement in basis points and $V(x)$ its PV. Opening signed PV01 is $S$, measured in EUR per basis point. Curvature is $G$, measured in EUR per basis point squared:

$$
\Delta V\approx Sx+\frac12Gx^2
$$

The linear term changes sign when the move reverses. The quadratic term does not: for equal positive and negative moves, its sign is determined by $G$. Positive curvature produces positive second-order contributions in both directions; negative curvature does the reverse.

These are local approximations. A real swap valuation is not generally an exact quadratic function over arbitrary rate moves.

## Estimate rather than fit

Let $V_0$ be opening PV, $V_+$ the PV after an upward bump of $h$ basis points, and $V_-$ the PV after the equal downward bump.

$$
S_h=\frac{V_+-V_-}{2h},\qquad
G_h=\frac{V_+-2V_0+V_-}{h^2}
$$

The symmetric sum cancels the leading linear effect and isolates curvature. The symmetric difference estimates the local slope.

The estimation bump $h$ is not necessarily the observed move $x$. Use $h^2$ when estimating curvature and $x^2$ when predicting its PnL contribution. Confusing the two creates scale errors.

Do not infer gamma by dividing the unexplained EUR 10 by the observed squared move and then declare success. That is circular reconciliation. Estimate from separate repricings, then test the resulting prediction.

## Worked example

Extend the synthetic opening PV of EUR 101,350 with the following scenario values:

| Move, bp | PV, EUR | Full PnL, EUR | Linear term, EUR | First-order residual, EUR |
| --- | ---: | ---: | ---: | ---: |
| -2 | 103,760 | 2,410 | 2,400 | 10 |
| -1 | 102,552.5 | 1,202.5 | 1,200 | 2.5 |
| 0 | 101,350 | 0 | 0 | 0 |
| 1 | 100,152.5 | -1,197.5 | -1,200 | 2.5 |
| 2 | 98,960 | -2,390 | -2,400 | 10 |

Using the one-basis-point pair gives signed PV01 of negative EUR 1,200 per basis point and curvature of EUR 5 per basis point squared.

For a two-basis-point move, the second-order contribution is one half times 5 times 4, or positive EUR 10. Adding it to negative EUR 2,400 gives negative EUR 2,390.

The evidence extends beyond matching one amount. Both directions have the same positive residual. Doubling the move from one to two basis points increases the residual fourfold. Estimating curvature from the two-basis-point pair also returns EUR 5 per basis point squared.

These numbers were constructed from a quadratic relationship, so the remaining residual is zero. They validate the arithmetic, not a claim that every real-world valuation behaves exactly this way.

## Compact Python connection

The function below accepts already compatible scenario PVs. It neither runs a pricer nor establishes their provenance.

```python
from decimal import Decimal

def curvature_check(v0, v_up, v_down, h_bp, move_bp, full_pnl):
    if h_bp <= 0:
        raise ValueError("Bump must be positive and measured in bp")
    slope = (v_up - v_down) / (2 * h_bp)
    gamma = (v_up - 2 * v0 + v_down) / (h_bp * h_bp)
    linear = slope * move_bp
    curvature = Decimal("0.5") * gamma * move_bp * move_bp
    return {"signed_pv01": slope, "gamma_eur_per_bp2": gamma,
            "linear": linear, "curvature": curvature,
            "remaining_residual": full_pnl - linear - curvature}

result = curvature_check(
    Decimal("101350"), Decimal("100152.5"), Decimal("102552.5"),
    Decimal("1"), Decimal("2"), Decimal("-2390"),
)
```

A decimal representation avoids incidental binary-rounding distractions in this example. It does not replace production valuation precision or tolerance requirements.

Record the base state, factor definition, and scenario identities upstream. Three prices from different market refreshes do not form a valid central-difference experiment.

## Four selective production controls

1. Pair symmetric scenarios from the same base state, factor direction, and absolute bump. A missing scenario cannot silently become a completed curvature estimate.
2. Specify units and coefficient conventions. State whether gamma is EUR per basis point squared and whether a reported amount already includes the one-half coefficient.
3. Check stability across sensible bump sizes. Tiny bumps can magnify cancellation noise; large bumps can cease to describe local curvature.
4. Retain remaining residuals. Do not change gamma solely to make a report reconcile.

Show the estimation bump, curvature estimate, curvature contribution, remaining residual, and validation status. “Residual equals zero” is not sufficient evidence if the coefficient was fitted from that same residual.

Tests should reproduce both two-basis-point directions, detect omission of the one-half coefficient, compare one- and two-basis-point estimates, and reject missing or incompatible inputs.

## Numerical stability is not smaller-is-always-better

Curvature extracts a small second difference from relatively large PVs. Rounding scenario values before calculating can destroy useful information. Keep adequate calculation precision and round only for display.

Nor should the bump shrink without limit. Curve-calibration tolerances or pricing noise can dominate the second difference and make estimated gamma jump. Diagnose unstable estimates before interpreting them as sudden changes in the trader's economic risk.

Use amount-based implications as well as sensitivity comparisons. A relative percentage alone is particularly misleading when the curvature estimate is near zero.

## Requirement discovery and takeaways

Ask which quote direction gamma describes, which units apply, whether the coefficient is included, what estimation bump is used, and whether acceptance depends on sensitivity stability or scenario-PnL error.

A useful desk statement is: “Independent symmetric repricings predict EUR 10 for the two-basis-point move, with consistent directional and amplitude checks. The residual is consistent with curvature within the tested range.”

That wording is intentionally bounded. Matching a local controlled test does not validate arbitrary nonparallel moves, time effects, or large shocks. Preserve the experiment boundary and distinguish an available estimate from a completed validation.

All examples are synthetic and educational, with no confidential employer or client information, proprietary architecture, or investment advice.
