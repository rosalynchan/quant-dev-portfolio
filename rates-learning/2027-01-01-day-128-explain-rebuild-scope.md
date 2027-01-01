# Rebuild the Explain Dependencies, Not Another PnL

## Abstract

Correcting a Rates explain input requires more than changing one displayed number. Every dependent output must be reconsidered, while independently validated upstream artifacts may remain reusable. This article develops a dependency-scoped rebuild for an explain-only shock-selection error. A two-observation example shows unchanged net PnL and net residual alongside materially changed row residuals and scores. It also separates producing a consistent correction candidate from authorizing its release. All figures are synthetic and educational, not investment advice.

## The desk question

“We confirmed the wrong shock in two explanations. Do we need to reprice everything, and will the rerun add another PnL?”

Neither answer follows from the word rerun. The correct scope depends on which input was wrong and which outputs depend on it.

The example is a frozen-time, market-only EUR swap explain. Trade economics, valuation targets, saved opening sensitivities, and manifest-correct market moves have been verified. The error is confined to the shock consumed by explain assembly.

If those premises fail, the minimal plan below is no longer sufficient.

## Follow the changed dependency

The target revaluation comes from endpoint PVs. First-order explanation comes from opening DV01 and the explain-period quote move. Residual depends on target and explanation. Checks, scores, aggregates, reports, and exports may depend on those derived values.

Replacing the consumed explain shock therefore requires rebuilding explanation and all affected descendants. Updating explanation while retaining the previous residual creates a mixed result. Skipping row-based scores because the portfolio net change is zero is equally unsafe.

For a fixed target:

$$
E^{new}=D\Delta q^{correct},\qquad
R^{new}=P-E^{new},\qquad
\Delta R=-\Delta E.
$$

PV and DV01 are reusable only because their verified input identities and definitions are unchanged and they do not depend on the faulty assembly selection.

“Shock” needs precise language. The market move used to explain a period is not the finite-difference bump used to calculate DV01. If the latter or a calibration input is defective, risk artifacts may also require rebuilding.

## Worked example: net values conceal changed descendants

Two observations should use a 2 bp explain move.

A has DV01 of -1,000 EUR/bp and fixed target -2,050 EUR. Its old assembly consumed 1.9 bp. B has DV01 +500 and target +1,030 EUR; its old assembly consumed 1.8 bp.

Only the explain move is replaced.

| Observation | Old explain | New explain | Explain change | Old residual | New residual | Residual change |
|---|---:|---:|---:|---:|---:|---:|
| A | -1,900 | -2,000 | -100 | -150 | -50 | +100 |
| B | +900 | +1,000 | +100 | +130 | +30 | -100 |
| Total | -1,000 | -1,000 | 0 | -20 | -20 | 0 |

All amounts are EUR. The target total remains -1,020, and each row still reconciles explanation plus residual to its target.

No new economic earnings appear. Old and new versions are alternative decompositions, not additive PnL entries.

Yet absolute residual sum falls from 280 to 80 EUR. Equal-row MAE falls from 140 to 40. Scores consuming row residuals must be rebuilt even though net residual remains -20.

Under an illustrative row check allowing absolute residual no greater than 100 EUR, both old rows fail and both new rows pass. That describes a specific check outcome, not universal model correctness or release authorization.

If A's explanation is updated to -2,000 while its residual stays -150, their sum becomes -2,150 rather than -2,050. A reconciliation test catches that mixed version, although it cannot certify inputs that both fields use incorrectly.

## Scope planning is not execution

A rebuild plan identifies descendants of the corrected input. An executor then processes parents before children. The following Python-style example illustrates scope closure, not pricing or publication.


```python
def rebuild_closure(changed_ids, children):
    pending = list(changed_ids)
    seen = set(changed_ids)
    while pending:
        parent = pending.pop()
        for child in children.get(parent, ()):
            if child not in seen:
                seen.add(child)
                pending.append(child)
    return seen

# Example dependency edges for a verified explain-only correction
children = {
    "explain_shock": ["explain"],
    "explain": ["residual", "report"],
    "residual": ["checks", "scorecard", "report"],
    "scorecard": ["dashboard_export"],
}
```

The returned set is not an execution order. Production orchestration needs topological scheduling and checks for invalid cycles. Joint curve-calibration dependencies require their own calculation unit; this traversal is not a calibration algorithm.

Bind graph nodes to concrete observation and artifact identities. A global node called explain can accidentally broaden the plan far beyond the intended records.

The teaching graph is deliberately small. Real lineage may include curvature explanations or additional derived fields. “Minimal” means minimal over the complete actual dependency graph, not a conveniently incomplete picture.

## Preserve reuse and regeneration in one manifest

A new report manifest should identify reused target and risk artifacts as well as newly generated shock, explanation, residual, and check artifacts.

Reuse does not mean dropping lineage. Consumers need a coherent snapshot, not independently fetched latest fields. The old report remains identifiable, and the correction candidate links back to it with a reason.

Rebuild aggregates from corrected row results. Sending a zero net delta to every consumer is insufficient when absolute values or check states changed. Even a net-only consumer may need updated source identity or correction status under its contract.

Whether an unchanged numerical summary receives a new wrapper version depends on the established publication design. Do not infer that policy from numerical equality.

## Four focused controls

1. Identify the exact corrected input and preserve verified identities for reused artifacts.
2. Include the complete affected descendant closure.
3. Reconcile every row and verify opposite explanation and residual changes under fixed targets.
4. Keep the new candidate separate from official replacement authorization.

Tests should reproduce both rows and the MAE change. Scope tests should include residuals and scores but exclude the independent PV and DV01 nodes in this specific example.

Retain unresolved observations in the scope assessment. Success on these two records does not close unknowns elsewhere. If a rebuild batch fails, retain diagnostic candidate outputs without presenting a half-updated report as complete.

Useful operational checks compare planned versus completed artifacts and validate manifest-reference consistency.

## Requirement discovery and desk communication

Ask which artifacts rerun means, whether the faulty shock belongs to explain or risk calculation, which upstream identities are verified reusable, and which consumers read row values, absolute values, or check states.

A trader may ask why scores change when net residual does not. Point to the row residuals and their absolute values rather than another general architecture explanation.

If a quant suggests adding latest curves, clarify that the correction is intended to isolate assembly repair using frozen evidence. A fresh-market calculation is a separate experiment.

## Key takeaways

Correct the identified dependency and rebuild its affected descendants. Reuse upstream evidence only when identity and independence are verified. Zero net change does not imply unchanged row-based outputs. A consistent rebuild candidate is not another PnL and is not, by itself, permission to replace an official report.
