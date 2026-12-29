# Building a Contribution Bridge for Rates Residual Improvements

## Abstract

A headline residual score can improve while individual observations deteriorate. A contribution bridge makes that trade-off visible by decomposing the score change into additive, signed row contributions. This article develops bridges for an equal-observation mean ratio and a scale-weighted residual ratio, using the same frozen paired population. It also separates contribution ranking from root-cause diagnosis and shows how Top-K dashboards can preserve the complete total. All figures are synthetic; the discussion is educational, not investment advice.

## From a score to an investigation queue

A trader asks: “Which observations explain the candidate's improvement, and where should we investigate first?”

An aggregate percentage is insufficient. The answer needs a bridge from the official score to the candidate score, with positive and negative contributions attached to identifiable evidence.

The comparison concerns market-only swap revaluations. Within every observation, official and shadow explanations share the target, shock, and normalization denominator. The population and scale definition are fixed. Contributions describe a change in scoring, not trading earnings or market-risk exposure.

The bridge is useful precisely because different aggregation rules can rank the same engine differently. It explains that disagreement without introducing another composite score.

## Define the direction once

Let $a_{o,i}$ and $a_{s,i}$ be official and shadow absolute residuals. Let $B_i$ be the shared positive denominator, and $n$ the observation count. Define improvement as official minus candidate, so positive is favorable.

For the equal-observation mean ratio $M$ and ratio of sums $Q$, row contributions are:

$$
c_i^M=\frac{a_{o,i}/B_i-a_{s,i}/B_i}{n},\qquad
c_i^Q=\frac{a_{o,i}-a_{s,i}}{\sum_jB_j}.
$$

Summing the first column recovers official $M$ minus candidate $M$. Summing the second recovers official $Q$ minus candidate $Q$.

These are dimensionless ratio changes. Multiply by one hundred to display percentage points. They are not currency PnL, and percentage-point change is not relative percentage growth.

The identities require the same population and denominator vector across versions. If a version drops observations or changes the scale, stop treating this as a pure residual-change bridge. Population and scale changes require separate analysis.

## Worked example

Consider two synthetic EUR observations. Residual amounts below are absolute values.

| Observation | Shared denominator | Official residual | Candidate residual | Amount improvement |
|---|---:|---:|---:|---:|
| A | 100 | 1 | 5 | -4 |
| B | 900 | 27 | 9 | +18 |

Official equal-observation mean ratio is 2%; candidate is 3%. Its improvement is therefore -1 percentage point.

Official ratio of sums is 2.8%; candidate is 1.4%. Its improvement is +1.4 percentage points.

For A, the mean-ratio contribution is (1% minus 5%)/2, or -2 percentage points. For B it is (3% minus 1%)/2, or +1 percentage point.

For the scale-weighted ratio, total denominator is 1,000 EUR. A contributes -4/1,000, or -0.4 percentage points; B contributes 18/1,000, or +1.8 percentage points.

| Observation | Mean-ratio improvement contribution, pp | Scale-ratio improvement contribution, pp |
|---|---:|---:|
| A | -2.0 | -0.4 |
| B | +1.0 | +1.8 |
| Total | -1.0 | +1.4 |

The bridge explains the ranking reversal. A's small denominator makes its deterioration prominent in the equal-observation score. B's larger amount improvement dominates the scale-weighted score.

It does not establish why A deteriorated or why B improved. Those questions require underlying valuation, risk, and market evidence.

## Contribution is not cause

A contribution identifies how much a row moves a specified score. It does not prove that the curve is wrong, a mapping is broken, or an algorithm is defective.

Also distinguish largest remaining residual from largest deterioration contribution. A row can retain a large residual while improving substantially. Another can have a small amount residual but dominate deterioration in an equally weighted normalized metric.

The investigation queue should identify which question it prioritizes. “Worst” without a named measure is an ambiguous requirement.

A suitable desk statement is: “B contributes positive 1.8 percentage points and A offsets 0.4, leaving net improvement of 1.4. A is an investigation candidate, not a diagnosed curve defect.”

## Engineering the bridge

Compute full-population counts and scale totals before sorting, pagination, or Top-K selection. The following Python-style core assumes complete, unique, finite paired evidence and positive denominators.


```python
def contribution_bridge(rows):
    n = len(rows)
    total_scale = sum(r.denominator_eur for r in rows)
    assert n > 0 and total_scale > 0
    out = []
    for r in rows:
        improvement = abs(r.official_residual_eur) - abs(r.shadow_residual_eur)
        out.append({
            "observation_id": r.id,
            "amount_improvement_eur": improvement,
            "mean_ratio_contribution": improvement / r.denominator_eur / n,
            "scale_ratio_contribution": improvement / total_scale,
        })
    return out
```

Attach population identity, metric-definition version, and official and candidate run references. A row should link to the exact historical target and shock, not whichever result currently exists for the same trade name.

For the example, raw mean-ratio contributions are -0.02 and +0.01; scale-ratio contributions are -0.004 and +0.018. The interface converts these to percentage points.

Sum unrounded values and format afterward. Many individually rounded zero contributions can accumulate into a visible total.

## Four focused controls

1. **Reconciliation:** contribution sums must match both headline improvements within an appropriate numerical tolerance.
2. **Scope:** sorting, pagination, and Top-K presentation must not alter full-population denominators.
3. **Complete presentation:** preserve positive and negative contributions; omitted rows form an explicit Others item included in the total.
4. **Evidence linkage:** retain the exact target, risk runs, and shock associated with every observation.

A Top-1 improvement display showing only B's +1.8 percentage points overstates the net +1.4 unless it includes Others of -0.4.

B's contribution divided by net improvement is about 128.6%. That is not automatically a bug: negative contributions offset part of B's gain. However, such shares become unstable or undefined near zero net change. Prefer signed percentage-point contributions as the primary display.

Existing desk groups can aggregate row contributions only when they form a non-overlapping, complete partition. Overlapping labels cannot simply be added to obtain the whole population.

## Requirement discovery

Ask which headline score the bridge explains, whether the priority is remaining magnitude or version deterioration, whether Top-K is a display limit or a new population, and which evidence a click should retrieve.

Clarify whether cause labels are confirmed findings, rule-based hypotheses, or manual annotations. A dashboard must not turn a suggested diagnosis into an established fact.

A useful acceptance requirement is: “Calculate signed contributions on the frozen paired population, reconcile totals, retain Others for truncated views, and link every row to its source evidence. Ranking supports investigation but does not generate root-cause or approval conclusions.”

## Key takeaways

A contribution bridge explains how a metric changes, not why a system fails. Keep direction, units, population, and denominators explicit. Preserve deteriorations and omitted-row totals. Use the bridge to choose evidence to inspect, then verify causes separately.
