# Two Residual Ratios Can Rank the Same Rates Engine Differently

## Abstract

An average normalized residual and a ratio of aggregate amounts are not interchangeable. They apply different weights to the same observations and can rank official and candidate Rates explanations in opposite orders. This article derives the distinction, demonstrates a two-window reversal, and shows how to preserve the intended metric across distributed batches. The examples are synthetic. Neither statistic measures investment returns, proves general model accuracy, nor authorizes production use.

## The desk question

A trader asks for one weekly “average residual percentage.” A dashboard developer chooses a mean, while a batch service divides total absolute residual by total normalization scale. Their numbers disagree.

Before diagnosing a bug, establish whether the two systems answer the same question. A residual is observed revaluation minus the chosen explanation. Normalization adds a denominator contract; aggregation then adds a weighting contract.

We consider paired shadow comparisons of frozen-time market-only EUR swap revaluations. Official and candidate outputs share each observation's target, shock, and normalization denominator. Market states can differ across observations. No actual holiday market data is implied.

## Equal observations versus equal units of scale

Write absolute residual as $a_i=|R_i|$, positive normalization denominator as $B_i$, and row ratio as $z_i=a_i/B_i$. Two natural summaries are:

$$
M=\frac1n\sum_i\frac{a_i}{B_i},\qquad
Q=\frac{\sum_i a_i}{\sum_i B_i}
=\sum_iw_iz_i,\quad w_i=\frac{B_i}{\sum_jB_j}.
$$

The mean of ratios, $M$, gives each pre-defined observation one vote. It describes the average normalized residual of an equally weighted observation.

The ratio of sums, $Q$, implicitly weights row ratios by their denominators. It describes absolute residual per unit of aggregate contracted scale. Larger-scale observations receive more influence.

Neither definition is inherently dishonest. Calling both average_error is the problem. Their names and descriptions should expose the weighting choice.

Here, denominators follow a previously agreed reference-contribution scale with a currency floor. Such weights are not automatically notional weights or measures of true economic risk. A binding floor also affects the weights. Changing that contract can change the aggregate score without changing any residual.

## Worked example: a ranking reversal

Consider two pre-specified observation windows. Amounts are EUR, and residuals are shown as absolute values.

| Observation | Shared denominator | Official absolute residual | Candidate absolute residual | Official ratio | Candidate ratio |
|---|---:|---:|---:|---:|---:|
| A | 100 | 1 | 5 | 1% | 5% |
| B | 900 | 27 | 9 | 3% | 1% |

The official mean of ratios is 2%; the candidate mean is 3%. The candidate deteriorates by one percentage point under equal observation weighting.

The official ratio of sums is 28/1,000, or 2.8%. The candidate ratio is 14/1,000, or 1.4%. The candidate improves by 1.4 percentage points under denominator weighting.

Observation A receives 10% of the weight in $Q$, and B receives 90%. Candidate deterioration of four euros in A is outweighed by improvement of eighteen euros in B. Its total absolute residual falls from 28 to 14 EUR.

Both calculations are correct. They express different priorities. If the concern is typical observation-level behavior, the deterioration in A matters strongly. If the concern is residual relative to the aggregate fixed scale, B dominates.

Do not summarize this as unconditional improvement. A precise conclusion is: “The candidate improves the scale-weighted ratio but worsens the equal-observation mean on this fixed paired sample.”

## Keep the numerator honest

The numerator of $Q$ is the sum of row-level absolute residuals. It is not the absolute value of the signed residual sum. Summing signed residuals first reintroduces cancellation and defines another statistic.

The two versions must also share the same population and denominator vector. Letting each version select its own scale or drop its failed observations confounds the comparison.

Observation granularity matters. Equal trade-row weighting is not equal day weighting. Splitting a position into several observations can change $M$; with denominator floors, it can also change $Q$. Neither summary is automatically invariant to a change in the underlying observation definition.

If all denominators are identical, $Q$ reduces to $M$. With unequal denominators they may still coincide accidentally, but implementations should not depend on that coincidence.

## Engineering mergeable summaries

Distributed regression runs often process observations in batches. Returning only a batch percentage loses the information needed for reliable recombination.

Retain the observation count, sum of row ratios, sum of absolute residuals, and sum of denominators. These totals can be added before final division.


```python
def summarize(rows):
    return {
        "n": len(rows),
        "sum_ratio": sum(r.abs_residual_eur / r.denominator_eur for r in rows),
        "sum_abs_eur": sum(r.abs_residual_eur for r in rows),
        "sum_denominator_eur": sum(r.denominator_eur for r in rows),
    }

def finalize(parts):
    total = {k: sum(p[k] for p in parts) for k in
             ("n", "sum_ratio", "sum_abs_eur", "sum_denominator_eur")}
    assert total["n"] > 0 and total["sum_denominator_eur"] > 0
    return {
        "equal_observation_mean_ratio": total["sum_ratio"] / total["n"],
        "scale_weighted_ratio": total["sum_abs_eur"] / total["sum_denominator_eur"],
    }
```

This Python-style core operates on already validated observations for one version. Run it separately for official and candidate residuals using the same denominator manifest. Upstream checks handle finite values, positive denominators, unique identities, and complete pairing.

To reconstruct $M$ from batch means, weight by batch observation counts. To reconstruct $Q$ from batch ratios, weight by batch denominator sums. A simple mean of worker percentages is not generally either intended aggregate.

Empty batches may contribute zero totals, but an empty final population cannot produce a meaningful score.

## Four focused production controls

1. Preserve a shared paired population and scale definition across versions.
2. Name output fields so that observation weighting and scale weighting are explicit.
3. Test partition invariance: one batch, two batches, and reordered batches must produce identical final metrics.
4. Retain raw mergeable totals and definition versions in exports for reconstruction.

Partition invariance assumes each observation is merged once. A retried batch must be deduplicated using the existing batch identity mechanism. Percentages do not make duplicate ingestion harmless.

Do not combine currency amounts across currencies without a defined conversion contract. A dashboard filter also changes the reported population and must change its scope label.

## Requirement discovery and communication

Ask whether the business wants typical-window behavior or aggregate scale-relative magnitude. Confirm the observation unit, frozen denominators, floor policy, and batch-merging rule before implementing a weekly headline.

If the business switches its headline from $M$ to $Q$, report a metric-definition change. Do not present that switch as a calculation improvement. Historical trends require consistent definitions or an explicit version break.

A useful dashboard shows both named summaries, coverage, and the deteriorating observation A. Conflicting rankings justify explanation and investigation, not automatically a calculation incident.

## Key takeaways

Aggregation encodes business weights. A mean of ratios gives observations equal votes; a ratio of sums gives denominator units equal votes. Preserve absolute-value order, shared populations, and mergeable totals. A ranking reversal can be mathematically correct and operationally important without changing a single underlying PnL result.
