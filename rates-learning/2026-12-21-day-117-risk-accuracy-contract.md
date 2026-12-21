# “Accurate to One Euro per Basis Point” Is Not a Complete Requirement

## Abstract

A request for DV01 “accurate to one” can mean display rounding, stable reruns, or agreement with a reference calculation. These are different commitments and require different evidence. This article develops a risk-accuracy contract through two synthetic examples: one stable but biased, and another close to a reference but insufficiently repeatable. It connects precise desk language to separate API outcomes, qualified references, and reproducible acceptance tests.

## Desk context: three people hear three requirements

A trader asks for risk accurate to one EUR per basis point. A developer changes the dashboard to integer display. A quant expects an absolute difference of at most one from an approved reference.

Meanwhile, another user simply wants the value to stop changing on refresh.

All three expectations can sound like precision, but a formatting change cannot satisfy a computational guarantee. The primary concept is an explicit risk-accuracy contract. The closely related concept is repeatability.

This follows a numerical-risk investigation: endpoint noise can be amplified by finite differences, and agreement between numerical profiles remains limited evidence. We now clarify what the desk can actually accept.

## Separate presentation, stability, and reference agreement

Display resolution determines how many digits appear. Showing integer EUR/bp does not establish an underlying error below one, nor guarantee that independent recalculations agree.

Repeatability concerns repeated calculations under specified frozen inputs, risk definitions, and execution conditions. The calculations must actually execute; repeatedly reading the same cache entry is not a repeatability experiment.

Good repeatability shows stable output in that experiment. A systematic implementation error can be perfectly repeatable.

Reference agreement compares production results with an identified benchmark. The benchmark might be an analytic result for a synthetic instrument or a validated independent implementation. It needs compatible trade state, market inputs, signs, coordinates, and numerical meaning.

Accuracy generally means closeness to a correct value. For complex production sensitivities, a directly observable exact value may not exist. “Within tolerance of reference version R” is often a more defensible acceptance statement than an unqualified accuracy claim.

Reference calculations have limitations too. A second implementation can share assumptions or defects with the first.

## Use explicit statistics

For today's repeatability rule, use the range of independent reruns. For reference agreement, use the worst absolute difference among those runs:

$$
S=\max_i D_i-\min_i D_i,\qquad
A=\max_i|D_i-D_{\mathrm{ref}}|
$$

Both quantities are EUR/bp. Small S does not imply small A. Three observations are not a confidence interval or a bound on all future executions.

These statistics are chosen policy definitions, not universal standards. Another approved policy may use different statistics, but the implementation must not silently substitute an average for a worst-case comparison.

State compatibility, valid curve fits, and consistent risk coordinates remain prerequisites. They do not replace the new evidence.

## Worked example: consistently wrong

Use synthetic production reruns of −994.2, −994.0, and −994.1 EUR/bp. Integer display shows −994 each time.

Assume an illustrative repeatability limit of 0.5 EUR/bp and reference-agreement limit of one. These are teaching parameters, not recommended desk thresholds.

The range is 0.2, so repeatability passes.

Suppose this synthetic case has a known analytic reference of −1,000 EUR/bp. Absolute gaps are 5.8, 6.0, and 5.9. The worst gap is six, so reference agreement requires review.

Stable output has not removed bias. Identical displayed integers make neither conclusion stronger.

If −1,000 came instead from another implementation rather than a known analytic result, the precise conclusion would be a breach relative to that reference. Investigation must still establish which implementation or assumption explains the disagreement.

Now consider reruns of −1,000.4, −999.6, and −1,000.0. The largest reference difference is 0.4, within one. Their range is 0.8, exceeding 0.5. Reference agreement passes while repeatability fails.

For the first group, a six-EUR/bp slope gap produces a twelve-euro difference between linear predictions for a two-basis-point scenario. That is not a bound on actual PnL error and excludes nonlinear effects. It is only a communication aid for a specified prediction comparison.

With no qualified reference, the first group supports a repeatability pass and reference status NOT_ASSESSED. Missing evidence is not permission to relabel stability as accuracy.

## Keep the API outcomes separate

Return repeatability status, observed range, reference gap, and reference identity separately. Formatting belongs in the presentation layer.

The Python-style snippet illustrates outcome organization. Inputs are nonempty, finite, and already matched in state and definition.

```python
def assess_risk(runs, reference, repeat_tol, reference_tol):
    # Inputs are finite, non-empty and already matched in state and definition.
    spread = max(runs) - min(runs)
    if reference is None:
        ref_status, gap = "NOT_ASSESSED", None
    else:
        gap = max(abs(x - reference) for x in runs)
        ref_status = "PASS" if gap <= reference_tol else "REVIEW"
    return {"repeatability": "PASS" if spread <= repeat_tol else "REVIEW",
            "spread_eur_per_bp": spread,
            "reference_agreement": ref_status,
            "worst_reference_gap_eur_per_bp": gap}
```

Production should also validate nonnegative tolerances, minimum sample count, and policy scope.

The reference test examines each result, not only the mean. An average can conceal an outlying run that violates the intended contract.

Whether the outcomes permit display, formal explanation, or hedge use is a separate approved decision. Neither green field should implicitly authorize every downstream use.

## Four selective production checks

1. **Real recalculation.** Retain execution and numerical-profile evidence so cache reads cannot impersonate independent reruns.
2. **Qualified reference.** Match its version, definition, and frozen inputs. Missing references are not assessed; incompatible ones are not compared.
3. **Unrounded decisions.** Evaluate raw values. Integer display provides no computational assurance.
4. **Separate statuses.** Preserve repeatability and reference agreement, then apply a declared use-specific publication policy.

Unit tests should include both worked examples and reference removal. Removing the reference must produce NOT_ASSESSED, not a zero gap.

A file called benchmark is not necessarily independent. Record how it was generated and which products and directions it supports. A copied production output offers no new correctness evidence.

Version reference upgrades. Retain old evidence and reevaluate frozen samples against the new version instead of silently changing the object underlying historical acceptance.

Fix sample scope and run count before inspection. Do not execute ten runs and retain only the three closest to the benchmark. Failed runs need explicit policy treatment rather than disappearing from the experiment.

## Translating the desk request

Ask whether “one” refers to rounding, rerun range, or a reference difference. Confirm units, trade or portfolio scope, sample conditions, reference ownership, and failure action.

A concise exchange is:

“The request means reference agreement within one EUR/bp and rerun spread no greater than half a euro. We will check those separately on unrounded results and record the reference version and frozen state.”

The same discipline improves engineering communication. A frontend change may improve readability without improving numerical accuracy. Describe the contribution accurately instead of presenting a formatting release as better risk precision.

A useful dashboard can say “repeatable, reference review outstanding.” That is more informative than one green accuracy badge.

## Key takeaways

Detailed display, stable computation, and reference agreement are distinct promises. Define the statistic, comparison object, scope, and action before implementation. Qualify accuracy claims by the evidence actually available.

All figures and thresholds are synthetic and illustrative. This educational engineering article contains no employer or client information and is not investment advice.
