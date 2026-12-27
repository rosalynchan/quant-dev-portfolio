# Normalizing Rates PnL Residuals Requires a Scale Contract

## Abstract

A residual percentage is incomplete without a denominator definition. Net PnL near zero can produce extreme or undefined ratios even when the unexplained amount is small. This article develops one explicit alternative for paired Rates explain comparisons: a frozen reference-contribution scale with a positive currency floor. The method preserves raw amounts and exposes when the floor is active. It is an illustrative scoring contract, not an industry standard, a loss bound, or investment advice. All examples are synthetic.

## The desk request

“Can we compare residuals across different-sized books and show a percentage?”

Changing a display format does not answer the question. A developer must establish what economic scale the percentage represents and whether both calculation versions use the same scale.

A currency residual measures the amount left unexplained. A normalized residual measures that amount relative to a chosen denominator. Neither view replaces the other. A two-euro residual can be operationally small while looking large relative to an eight-euro net revaluation.

We consider frozen-time market-only swap revaluations. Within each observation, official and candidate explanations share the same target, shock, trade economics, fixings, and cash-flow state.

## Why net PnL can be a fragile denominator

Let residual $R$ equal observed revaluation $P$ minus explanation $E$. The ratio $|R|/|P|$ is undefined at zero and unstable near zero. A small net target may reflect quiet markets or cancellation between large opposing factor contributions.

This does not make the ratio universally useless. It means that the ratio answers a specific question about the net target, and should not silently become a universal measure of explain quality.

For this comparison, define a different scale using pre-selected reference quote sensitivities and the observation's quote moves:

$$
S=\sum_k|D_{\mathrm{ref},k}\Delta q_k|,\qquad
B=\max(S,F),\qquad z=\frac{|R|}{B}.
$$

Reference DV01 is in EUR/bp, moves are in bp, and the positive floor $F$ is in EUR. Both $S$ and $B$ are currency amounts; $z$ is dimensionless.

The absolute value is applied to each factor contribution before summation. This avoids cancellation within the chosen decomposition. It does not produce gross notional, VaR, realized gross earnings, or a future loss bound.

## Freeze the ruler

Official and candidate residuals should share the same denominator for a paired comparison. If each version uses its own sensitivities to create its denominator, a larger candidate sensitivity can reduce its displayed ratio without reducing its residual.

Freeze the reference version and document the factor coordinates, opening state, and bucket granularity. The sum of absolute contributions need not remain unchanged under a different coordinate system or factor decomposition. Scores based on different scale definitions are not automatically comparable.

The floor is a material part of the contract, not a tiny epsilon added to suppress a software exception. When it binds, the ratio is relative to an agreed currency amount, not a percentage of actual PnL. Changing the floor changes the score definition; it does not improve the calculation.

A frozen reference can still be flawed. Freezing provides a common ruler, not a certificate that the ruler is economically perfect.

## Worked example

Observation A has reference quote DV01 values of -1,000 and +990 EUR/bp, with +1 bp moves in both factors. Reference contributions are -1,000 and +990 EUR. Their net is -10 EUR, while their absolute sum is 1,990 EUR.

Observed market revaluation is -8 EUR. Official explanation is -10, leaving residual +2. Candidate explanation is -9, leaving residual +1.

Dividing by absolute net revaluation produces 25% and 12.5%. Under a demonstration floor of 100 EUR, the shared reference denominator is 1,990 EUR. The normalized readings are approximately 0.1005% and 0.0503%.

Observation B has reference contributions of +5 and -3 EUR, so its scale is 8 EUR. Observed revaluation is zero. Official and candidate explanations are -2 and -1, leaving residuals +2 and +1. Net-target ratios are undefined. The contracted denominator is 100 EUR, producing 2% and 1%, with the floor active.

| Observation | Official / candidate residual, EUR | Shared denominator, EUR | Official / candidate ratio | Floor active |
|---|---:|---:|---:|---|
| A | 2 / 1 | 1,990 | 0.1005% / 0.0503% | No |
| B | 2 / 1 | 100 | 2% / 1% | Yes |

The currency residuals match across observations, but the normalized readings differ because the scales differ. That is not a contradiction. The amount view and scale-relative view serve different questions.

Doubling B's floor to 200 EUR reduces the candidate reading to 0.5%. Its residual remains one euro. Report that as a scale-contract change, not a model improvement.

## Engineering the shared scale

The comparison record extends existing paired residual evidence with a reference-run identity, coordinate definition, floor, and scale-contract version. Validate factor identities and units before calling this Python-style core.


```python
def scaled_pair(residual_official, residual_shadow, ref_dv01, move_bp, floor_eur):
    assert floor_eur > 0
    assert set(ref_dv01) == set(move_bp)
    scale = sum(abs(ref_dv01[k] * move_bp[k]) for k in ref_dv01)
    denominator = max(scale, floor_eur)
    return {
        "scale_eur": scale,
        "denominator_eur": denominator,
        "floor_active": scale < floor_eur,
        "official_abs_residual_eur": abs(residual_official),
        "shadow_abs_residual_eur": abs(residual_shadow),
        "official_ratio": abs(residual_official) / denominator,
        "shadow_ratio": abs(residual_shadow) / denominator,
    }
```

Return ratios as fractions: 0.02 is formatted as 2% by the interface. Retain amounts and denominators rather than storing only formatted strings.

## Four focused controls

1. Bind both versions to the same frozen reference-scale identity.
2. Match factor keys, coordinates, and units; missing reference data or shocks are not zeros.
3. Require a finite positive floor and finite inputs. Define empty-factor behavior explicitly rather than interpreting it as a quiet market.
4. Preserve floor activation and contract version through dashboards and exports.

Test both worked observations, zero residual, and the exact boundary where scale equals floor. Under the stated strict comparison, equality means the floor is not active. Changing candidate sensitivities must not change an already frozen denominator.

Monitor the number of floor-active observations. A sudden increase may reflect quiet conditions, missing contributions, or unit errors; it is an investigation signal, not an automatic diagnosis.

## Requirement discovery

Ask who selects the reference, which state it represents, what coordinates and granularity apply, how the floor is chosen, and whether the metric supports diagnosis, ranking, or a separate acceptance policy.

Also clarify aggregation before implementation. An equal-weight average of row ratios and total absolute residual divided by total denominators imply different weighting. They should not share an ambiguous metric name.

A useful desk response is: “The residual is two euros. Its net-target ratio is large because the target is small; the reference-scale ratio answers a different question, and we show both the amount and floor status.”

## Key takeaways

Explain the denominator before explaining the percentage. Use a common frozen scale for paired comparisons. Treat the currency floor as a versioned definition, not a numerical trick. Retain raw residuals and floor status, and never describe a lower ratio caused only by a larger denominator as improved accuracy.
