# Unchanged Quotes Do Not Mean an Unchanged Projection Curve

## Abstract

An OIS quote bump can require more than rebuilding the discount curve. When a projection curve is calibrated using discount factors from that curve, its internal state may need to change even while its own market quotes remain fixed. This article explains dependency-aware recalibration through a synthetic valuation example. It distinguishes full dependency-recalibrated quote risk from frozen-projection sensitivity and translates that distinction into execution order, cache identity, and failure semantics.

## Desk context: “bump OIS only”

A trader requests OIS quote DV01. A developer bumps the target quote, rebuilds discounting, and prices the trade using its original projection curve. Every task succeeds.

A quant finds that the calculation omits an indirect response: the projection curve's calibration depends on discounting.

The primary concept is dependency-aware recalibration. The closely related distinction is frozen-curve sensitivity. We do not derive multi-curve bootstrap equations or prescribe one dependency graph for every pricing system.

The essential requirement question is whether “leave everything else unchanged” means unchanged market quotes or unchanged calibrated curve objects.

## Fixed inputs and fixed derived state are different

Suppose discount curve D is built from an OIS quote set. Projection curve F is calibrated to another set of swap quotes, with calibration cashflows discounted using D.

Changing the OIS quote changes D. Even if every projection-side quote stays fixed, F may need recalibration to reproduce those same quotes under the new discount factors.

No additional projection-market move has been introduced. The movement occurs in derived curve state as the calibration conditions are restored.

This dependency is a property of the selected methodology. It should be declared and validated, not inferred from a universal assumption that every curve always depends on every other curve.

Under a full dependency-recalibrated quote-risk definition, rebuild affected downstream curves. Under a frozen-projection definition, hold F fixed while changing D. Both can be useful experiments, but they measure different responses and require distinct names.

Locally, the two paths can be represented schematically as:

$$
\frac{dV}{dq}=
\frac{\partial V}{\partial D}\frac{dD}{dq}
+\frac{\partial V}{\partial F}\frac{dF}{dD}\frac{dD}{dq}
$$

D and F abbreviate curve states; the expression describes dependency paths rather than reducing real multi-node curves to scalars. Independent projection quotes are fixed in this experiment.

The first path changes valuation directly through discounting. The second changes projection calibration and then valuation. Omitting it defines a different sensitivity, not necessarily a faster equivalent implementation.

## Worked example: the missing two hundred euros

Use synthetic base PV of 100,000 EUR. Freeze trade terms, valuation time, and all non-target market quotes. Increase one OIS quote by one basis point.

Rebuild discounting to D1 but retain old projection F0. PV becomes 99,200, a change of −800 EUR.

Next recalibrate projection to F1 using unchanged projection-side quotes and new discount curve D1. PV becomes 99,000, a total change of −1,000 EUR.

The endpoint difference is:

$$
\Delta V_{\mathrm{full}}-\Delta V_{\mathrm{frozen}}
=99{,}000-99{,}200=-200\ \mathrm{EUR}
$$

In this controlled comparison, the frozen experiment misses the indirect calibration response. The −200 is not a second market quote move or a new trade. It is the difference between these specified endpoints, not a unique economic attribution valid for every decomposition path.

For this forward one-basis-point convention, the finite-difference estimates are −800 and −1,000 EUR/bp. They are not exact infinitesimal derivatives. If production requires central differences, both positive and negative scenarios need the same dependency-rebuild contract.

Calibration instruments failing to reproduce their original projection quotes under D1,F0, then fitting within tolerance under D1,F1, provide useful evidence. A coincidental fit in one scenario would not justify permanently deleting the dependency.

If recalibrating F happens to leave this trade's PV unchanged, that also does not establish that future recalibration is unnecessary. Dependency eligibility is not decided by one zero trade-level difference.

## Rebuild the affected dependency closure

Rebuilding every curve is not the only implementation choice. With a validated dependency graph, identify the affected closure: the curve whose quotes changed and the downstream curves requiring recalibration.

Execute parents before children. Unaffected curves may be reused. Affected curves cannot be skipped merely because their own quotes did not move.

The Python-style pseudocode assumes a complete, acyclic dependency graph and validated quote identities and units.

```python
def rebuild_scenario(base, bumped_quotes, changed_curves, graph):
    affected = graph.descendant_closure(changed_curves)  # includes roots
    curves = dict(base.curves)
    for curve_id in graph.topological_order(affected):
        parents = {p: curves[p] for p in graph.parents(curve_id)}
        curves[curve_id] = calibrate(
            curve_id, bumped_quotes, parents, base.config
        )
        if not curves[curve_id].fit_ok:
            raise ValueError({"failed_curve": curve_id})
    return curves  # Publish only as one complete scenario state.
```

Every calibration reads one coherent scenario quote snapshot. Unbumped quotes retain their base values.

This is an execution-order illustration, not a curve-calibration implementation. Methods involving joint calibration or cycles require an appropriate controlled solve unit rather than blindly applying this simple topological model.

## Four selective production controls

1. **Declared dependencies.** Record whether F depends on D and version the method's graph with the scenario.
2. **Parent lineage.** Verify that F1 references D1, not D0. Task completion alone does not prove the relationship.
3. **Calibration closure.** Require affected calibration instruments to pass fit checks in the rebuilt state. Do not substitute old curves after failure.
4. **Explicit risk policy.** Frozen and full dependency experiments have distinct definitions and cache identities in APIs and reports.

Projection cache keys based only on projection quotes are insufficient. A changed discount-parent artifact can invalidate the calibrated projection result while those quotes remain identical.

A targeted regression test changes only the parent discount artifact and confirms that the projection cache is invalidated. Testing only changes in projection quotes misses the dependency path at issue.

If F recalibration fails, full quote risk is unavailable. The −800 frozen result may be shown as a separately labelled diagnostic, but cannot silently retain the name of the full experiment.

A scenario containing completed D1 and unfinished F1 is not a complete rebuilt state. Select it only after the required affected set has passed. Independent tasks can run in parallel; actual parent-child dependencies cannot be reordered for speed.

Log the target quote, expected and actual rebuild sets, and parent references. These are concrete answers when a quant asks what was recalibrated.

## Requirements behind a short trader request

Ask whether other market quotes or other calibrated curves should remain fixed. Then clarify dependencies, calibration instruments, finite-difference convention, intended use, and whether labelled frozen diagnostics are permitted after failure.

A concise response is: “I will bump OIS, keep projection quotes unchanged, and recalibrate dependent projection curves using rebuilt discounting. Freezing projection would be a different sensitivity.”

The distinction matters for quote-based PnL explanation and comparison between risk reports. A shared field name such as DV01 should not conceal different rebuild policies.

## Key takeaways

Perturb quotes according to the requested scenario, but determine rebuild scope from the approved calibration dependencies. Fixed quotes do not imply fixed internal curves. Preserve parent lineage, verify fit, and never let a frozen fallback impersonate full quote risk.

All figures and designs are synthetic and generic. This educational engineering article contains no employer or client information and is not investment advice.
