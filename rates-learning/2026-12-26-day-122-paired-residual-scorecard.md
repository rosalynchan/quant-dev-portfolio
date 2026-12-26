# A Zero Mean Residual Can Hide a Worse Rates PnL Explain

## Abstract

When evaluating a candidate Rates risk calculation, averaging signed unexplained PnL can reward cancellation rather than better attribution. This article develops a paired residual scorecard that separates directional balance from typical residual magnitude. A four-observation example shows a candidate with zero mean residual but substantially worse mean absolute residual. The engineering design preserves the intended population and identifies the worst observations without turning a sample comparison into a claim of general accuracy. All examples are synthetic and educational, not investment advice.

## The desk problem

A quant summarizes a shadow run: “Average residual is now zero. The candidate looks better.”

The statement contains an observation and an interpretation. The observation may be arithmetically correct while the interpretation is wrong. Large positive and negative residuals can offset. A developer building the comparison dashboard must therefore clarify which property “better” refers to before choosing an aggregation.

Each observation here is a frozen-time, market-only swap revaluation. Trade economics, fixings, cash-flow state, and valuation time are held fixed within that observation. Official and shadow opening-risk explanations use the same target and market shock. Different observations may have different market states, but the two versions within a row must be comparable.

These are generic observation windows, not a claim about actual holiday trading or four consecutive business days.

## Separate direction from magnitude

A residual is observed revaluation minus the selected explanation. It is not automatically a model error or gamma: curvature, omitted factors, numerical effects, and data problems may contribute.

The signed mean retains direction. It can reveal a tendency for residuals to point the same way within the sample. Being near zero, however, establishes only a small signed net amount.

Mean absolute error, or MAE, takes the absolute value before averaging:

$$
\bar R=\frac1n\sum_iR_i,\qquad
\mathrm{MAE}=\frac1n\sum_i|R_i|.
$$

Here “error” is scoring terminology, not a diagnosis of every residual's cause. MAE measures typical residual magnitude in currency units without allowing positive and negative values to cancel.

For a paired comparison, define improvement explicitly:

$$
I_i=|R_i^{official}|-|R_i^{shadow}|.
$$

Positive values mean the candidate is closer to that row's fixed target. With the same complete sample and equal weights, mean improvement equals official MAE minus shadow MAE. A field called delta is insufficient unless its subtraction order is documented.

Also retain maximum absolute residual and its observation identity. This exposes the worst observed magnitude, not a bound on future behavior. Direction, typical magnitude, and worst observation are complementary views, not interchangeable accuracy certificates.

## Worked example: cancellation wins the wrong contest

Consider four pre-specified, equally weighted observations. All amounts are EUR.

| Observation | Official residual | Shadow residual | Absolute improvement |
|---|---:|---:|---:|
| W1 | +20 | +80 | -60 |
| W2 | +20 | -80 | -60 |
| W3 | -10 | +5 | +5 |
| W4 | +10 | -5 | +5 |

Official signed mean is 10 EUR. Shadow signed mean is zero. On distance of the signed average from zero alone, the candidate appears preferable.

Official MAE is 15 EUR; shadow MAE is 42.5 EUR. Mean absolute improvement is -27.5 EUR, so the candidate is worse on this magnitude measure. Maximum absolute residual rises from 20 to 80 EUR, with both W1 and W2 requiring investigation.

The candidate improves on two of four observations. That 50% improvement rate does not capture severity: two gains of five euros are outweighed by two deteriorations of sixty euros. A frequency statistic cannot replace an amount statistic.

None of these changes creates PnL. Each official-shadow pair remains an alternative explanation of its common economic target. Nor does a zero sample mean establish that the candidate is generally unbiased.

## Preserve the denominator

Suppose the shadow calculation for W2 fails. An inner join may silently remove that observation.

On the remaining three paired rows, official MAE is approximately 13.33 EUR and shadow MAE is 30 EUR. That can be a clearly labelled partial diagnostic. It is not the planned four-observation result. Comparing official MAE of 15 across four rows with shadow MAE of 30 across three rows is not a same-sample comparison.

Expected observation identities should come from a pre-defined manifest, not from whichever candidate results arrived successfully. Otherwise, failures vanish from the denominator before the scorecard is calculated.

## A compact implementation

The following Python-style core assumes upstream checks have established unique keys, finite values, compatible definitions, and matching targets within each pair.


```python
def residual_scorecard(official, shadow, expected_ids):
    ids = set(expected_ids)
    assert ids and set(official) == set(shadow) == ids
    ro = [official[k] for k in sorted(ids)]
    rs = [shadow[k] for k in sorted(ids)]
    n = len(ids)
    def stats(values):
        return {
            "signed_mean_eur": sum(values) / n,
            "mae_eur": sum(abs(x) for x in values) / n,
            "max_abs_eur": max(abs(x) for x in values),
        }
    return {
        "n": n, "official": stats(ro), "shadow": stats(rs),
        "mean_abs_improvement_eur":
            sum(abs(a) - abs(b) for a, b in zip(ro, rs)) / n,
        "improved_count": sum(abs(b) < abs(a) for a, b in zip(ro, rs)),
    }
```

A mapping cannot reveal duplicates that were already overwritten while constructing it. Check uniqueness before building the dictionaries. Ties are not counted as improvements.

The example uses one currency, one scoring granularity, and equal weights. If every trade-day is a row, days with more trades receive more weight; that is not equal weighting by day. Currency MAE can also change with position size. Normalization and stratification require a separate contract rather than an undocumented dashboard adjustment.

## Four focused production controls

1. **Population:** report expected, paired, missing, and failed counts. Do not impute zero or silently discard failures.
2. **Pair semantics:** match target, shock, opening state, currency, and residual definition within each row. States may differ across rows.
3. **Statistical tests:** reproduce means of 10 and zero, MAEs of 15 and 42.5, and mean improvement of -27.5. Row reordering must not change the result.
4. **Traceability:** attach observation identities to the maximum absolute residual, retaining all ties.

An incomplete window should not produce a full-population success label. A separate partial diagnostic must carry its actual coverage through the API and exports, not merely a footnote on the webpage.

## Requirement discovery and desk communication

Ask what a row represents, how observations are weighted, whether both versions share each target, which measure defines improvement, and how missing windows are handled.

If a trader requests one headline number for typical currency residual, MAE may be the primary display. Keep signed mean, worst observation, and coverage nearby so the headline remains interpretable.

A concise conclusion is: “On these four paired observations, the candidate has zero mean residual, but higher MAE and a larger worst observed residual.”

Four observations do not establish future stability or explain deterioration. Investigate W1 and W2 using their underlying attribution evidence before diagnosing a curve-factor omission, state mismatch, or algorithmic defect.

## Key takeaways

Lock the paired denominator before scoring. Use signed mean for directional balance and MAE for magnitude. Improvement frequency does not capture severity. Preserve worst-observation identities and missing-data coverage. A zero average is not zero unexplained behavior, and a descriptive sample score is not production approval.
