# A Green Risk Check May Mean the Rule Changed, Not the Calculation

## Abstract

A release can improve a risk check's pass rate without changing its numerical output. It can also improve numerical agreement while still failing the previous acceptance rule. This article uses policy replay on a frozen sample to separate calculation changes from acceptance-policy changes. A four-cell comparison makes the distinction visible and supports honest release communication, versioned decisions, and preservation of historical evidence.

## Desk context: did the engine improve?

A trader sees yesterday's REVIEW become today's PASS and asks whether the engine was repaired.

The underlying DV01 may be unchanged. A widened reference-agreement tolerance alone can change the classification. That may follow an approved policy, but it does not establish better pricing or risk accuracy.

The primary concept is policy replay. The closely related design principle is calculation–policy separation. We do not decide whether a particular real-world tolerance should be widened or introduce a complete release-governance framework.

The goal is to describe what changed without confusing numerical evidence with the decision applied to it.

## A decision depends on evidence and a rule

A risk result is a calculation artifact. An acceptance decision evaluates that artifact against a specified reference, policy, and scope.

Changing the policy need not change the result. Changing the result need not change the status.

For this lesson, freeze market inputs, trades, risk definition, reference version, and sample population. Compare old and new calculations under both old and new policies. Looking only at old calculation plus old policy versus new calculation plus new policy confounds two changes.

If only the policy changes, replay it against the same immutable result. There is no need to regenerate an identical risk number. If calculation code changes, produce a new result from the same frozen inputs and preserve its relationship to the original.

Use a deliberately simple reference-agreement gate:

$$
g=|D-D_{\mathrm{ref}}|,\qquad
\mathrm{PASS}\ \Longleftrightarrow\ g\leq T
$$

The threshold T is in EUR/bp, and equality passes. The simplicity keeps attention on which object changed.

If the reference also changes, that introduces a third factor. Do not fit that release into a two-factor table and claim the causes have been isolated.

A policy version must determine more than a threshold. Units, boundary convention, statistic, and applicability matter. Switching from maximum gap to mean gap changes the contract even if the displayed threshold remains one.

## Worked example: improvement and reclassification coexist

All figures and thresholds are synthetic. The fixed reference is −1,000 EUR/bp.

The old calculation is −994, with an absolute reference gap of six. The new calculation is −998, with a gap of two. The old threshold is one EUR/bp and the new threshold is six.

| Frozen sample | Old policy: T = 1 | New policy: T = 6 |
| --- | --- | --- |
| Old calculation: −994, gap 6 | REVIEW | PASS |
| New calculation: −998, gap 2 | REVIEW | PASS |

The diagonal comparison changes from REVIEW to PASS. Calling that an engine fix would overstate the evidence.

The cross-comparison shows that the old calculation already passes the new rule, while the new calculation still fails the old rule. For this sample, the classification change can be produced by the policy change alone.

There is also a real numerical difference: new minus old is −4 EUR/bp. Relative to the fixed reference, the gap shrinks by four. The precise statement is: “Reference agreement improved for this sample, but not enough to satisfy the old threshold; both calculations pass the new policy.”

That is not a universal correctness claim across products or directions.

If the calculation remained −994, replaying the new policy would still turn the status green. This is reclassification, not improved risk precision.

Conversely, if the old threshold remained one and a new calculation reached −1,000.5, the calculation change could independently produce a pass.

A signed value change and a reference-gap improvement are different quantities. A negative value change is not inherently deterioration; in this example it moves closer to the reference.

## Keep immutable results and versioned evaluations

Store calculation artifacts separately from evaluations. One result identifier can have several decisions under different policy identifiers, each referencing the same fixed benchmark and scope.

Do not overwrite an unexplained passed boolean on the risk row.

The Python-style example below produces the four-cell replay. Upstream checks establish finite values, compatible units and definitions, a qualified fixed reference, and nonnegative tolerances.

```python
def replay_gate(value, reference, tolerance):
    return "PASS" if abs(value - reference) <= tolerance else "REVIEW"

def release_matrix(old_value, new_value, reference, old_tol, new_tol):
    # Frozen economic inputs, reference version and risk definition.
    return {
        "old_calc_old_policy": replay_gate(old_value, reference, old_tol),
        "old_calc_new_policy": replay_gate(old_value, reference, new_tol),
        "new_calc_old_policy": replay_gate(new_value, reference, old_tol),
        "new_calc_new_policy": replay_gate(new_value, reference, new_tol),
        "value_change": new_value - old_value,
    }
```

This is not a tool for approving thresholds. The developer should not select T after inspecting the current failure merely to obtain a green release.

Historical decisions retain their original meaning. A new policy replay answers what another rule would decide about the same evidence. It does not rewrite what was accepted at the time.

## Four selective production controls

1. **Frozen comparison.** Keep sample, market, trades, reference, and risk definition fixed rather than mixing daily market changes into a version regression.
2. **Cross-evaluation evidence.** When calculation and policy both change, retain the full matrix. Final pass-rate movement is insufficient explanation.
3. **Historical preservation.** Add evaluations with explicit policy versions instead of replacing previous decisions.
4. **Separate invalid evidence.** Missing references, failed calculations, and incompatible results remain unassessed or invalid, not ordinary pass/review observations.

If the new calculation fails on a difficult sample, do not remove that sample to improve the pass rate. Retain the expected population, identify failures, and separately describe the comparable subset.

Unit tests should reproduce the worked matrix and the equality boundary at six. Include unchanged values with changed policy and verify that the system creates a new evaluation, not a new risk amount or PnL contribution.

A dashboard can display numerical change, reference-gap change, and classification transitions separately. Exports should carry calculation, reference, and policy versions so a screenshot cannot imply unconditional quality improvement.

Do not force every transition into a unique causal category. Some cases may pass only when both calculation and policy change. The matrix reveals that interaction; it is not a universal causal attribution algorithm for aggregate metrics.

## Requirements behind “reduce the risk alerts”

Ask whether the objective is fewer false alarms or smaller numerical reference discrepancies. Will thresholds, references, or sample membership change? Which consumers may use the new policy, and which retain the previous contract?

Fewer alerts is an operational outcome. It is not automatically better numerical risk.

A concise desk response is: “The gap fell from six to two, and the tolerance widened from one to six. Both calculations pass the new rule, and neither passes the old one. We should report numerical improvement separately from reclassification.”

If someone requests historical checks to become green, clarify that the deliverable is a labelled retrospective policy assessment, not erasure of the original acceptance record.

Reviewing cases where the old calculation passes the new rule makes the policy's expanded acceptance scope visible. That does not prove the policy is wrong; it prevents assigning every new pass to an engineering repair.

## Key takeaways

A value change and a green status are different claims. Freeze the comparison, evaluate calculation and policy changes separately, and preserve the rule behind every decision. Reclassification is not historical repair.

All figures and thresholds are synthetic and illustrative. This educational engineering article contains no employer or client information and is not investment advice.
