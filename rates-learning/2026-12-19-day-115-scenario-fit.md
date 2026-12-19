# A Bumped Curve Must Fit the Bumped Targets

## Abstract

A successful curve-building task does not establish that a risk scenario reproduced its intended market inputs. Acceptance must compare model-implied calibration quotes with that scenario's targets, not accidentally with the base market. This article develops scenario-consistent fit validation through a synthetic one-basis-point bump. It shows how the wrong target can reject a correct curve or accept an unbumped one, then translates the distinction into immutable target references, instrument-level residuals, and targeted regression tests.

## Desk context: the solver finished

A trader asks whether a completed OIS bump can be used for DV01. Discounting and dependent projection curves have been rebuilt, and the solver reports success.

The fit report looks reassuring. But which quotes did it compare against?

If the validator reads the morning market instead of the scenario target snapshot, its conclusion can be inverted. The correct bumped curve may fail, while an old unbumped curve reports zero residual.

The primary concept is scenario-consistent fit validation. The closely related issue is target provenance. This is not a new solver tutorial or a proposal for universal calibration tolerances.

## Three objects that must remain distinct

Base quotes define the frozen starting market. Scenario targets result from applying an explicit perturbation to that market. Model-implied quotes are recomputed from the completed scenario curves and calibration instruments.

Calibration chooses parameters to reproduce targets under a specified method. Fit acceptance checks the resulting state against those targets. A solver success code is process evidence, not a substitute for this comparison.

For rate quotes stored as decimals, define the signed residual as:

$$
r_i^{\mathrm{bp}}=10{,}000
\left(q_{i,\mathrm{model}}-q_{i,\mathrm{target}}\right)
$$

The convention matters: 0.04 means four percent. This formula is not directly applicable to futures prices, discount factors, or mixed quote formats. Such instruments require their own normalized representation and acceptance rules.

In a dependent multi-curve scenario, the bumped OIS instrument has a changed target. Projection-side targets may remain unchanged, but their model quotes must be recomputed using the completed new discount and projection curves.

Unchanged target values do not authorize reusing an old fit report.

## Worked example: acceptance can reverse

Use two synthetic rate-quoted instruments. Base targets are 4.0000 percent for OIS-A and 4.2000 percent for Proj-B.

The scenario increases only OIS-A by one basis point. Targets become 4.0100 and 4.2000 percent. One basis point is 0.01 percentage points, not one percent.

Completed scenario curves imply 4.0102 and 4.1999 percent. Model minus scenario target gives residuals of +0.02bp and −0.01bp.

With an illustrative instrument-level tolerance of 0.05bp, both pass and the maximum absolute residual is 0.02bp. This parameter is a learning assumption, not a desk standard.

If the validator compares OIS-A with its base target instead, it reports +1.02bp and rejects the correct scenario.

Now consider the more dangerous counterexample. An old curve still implies 4.0000 and 4.2000 percent. Compared with base targets, both residuals are zero. Compared with the actual scenario targets, OIS-A has a −1bp residual and should require review.

A clean zero proves agreement with the target actually supplied to the comparison. It does not prove that the correct target was supplied.

As a separate cancellation check, residuals of +0.06bp and −0.06bp average to zero but both fail a 0.05bp instrument-level rule. Signed average error must not replace individual acceptance.

If an old curve also leaves trade PV unchanged at a synthetic base value of 100,000 EUR, downstream code might report zero DV01. Scenario-target validation can intercept that failure before a trader diagnoses it through PnL.

## Pass targets by identity, not by guesswork

Create immutable scenario targets before calibration. Both calibration and acceptance resolve the intended target identity. The validator should not independently reconstruct targets from a mutable latest-market view.

The following Python-style function performs only numerical comparison. Upstream checks establish instrument identities, conventions, curve lineage, and duplicate-free inputs.

```python
import math

def scenario_fit(targets, model_quotes, tolerance_bp):
    if set(targets) != set(model_quotes) or not targets:
        return {"status": "INCONCLUSIVE"}
    if not math.isfinite(tolerance_bp) or tolerance_bp < 0:
        raise ValueError("Invalid tolerance")
    if not all(math.isfinite(x) for x in
               (*targets.values(), *model_quotes.values())):
        return {"status": "INCONCLUSIVE"}
    residuals = {k: (model_quotes[k] - targets[k]) * 10_000
                 for k in targets}  # Rate quotes stored as decimals.
    failed = [k for k, r in residuals.items() if abs(r) > tolerance_bp]
    return {"status": "REVIEW" if failed else "PASS",
            "residuals_bp": residuals, "failed_ids": failed}
```

This function is deliberately restricted to decimal rate quotes and one illustrative common tolerance. Production may use instrument-specific thresholds under an approved policy.

Compare unrounded values. Display formatting should not become an input to acceptance arithmetic.

A target snapshot can be revised, but revision should produce a new identifiable object. Mutating targets during validation risks comparing different instruments against different market versions within one report.

## Four selective production controls

1. **Scenario target identity.** Persist the applied bump and actual targets, and verify that non-target quotes were not unintentionally changed.
2. **Complete instrument population.** Expected identities match model-quote identities. Missing, duplicated, or invalid evidence is not zero residual.
3. **Recomputed model quotes.** Price calibration instruments from the completed scenario curve set, not an old report or cached solver-internal number.
4. **Non-cancelling acceptance.** Apply the stated tolerance instrument by instrument, retaining failures and maximum absolute residual rather than only signed averages.

The strongest first regression injects old curves with correct bumped targets and expects failure. The reverse pairing—correct scenario curves with base targets—should expose the approximately one-basis-point target discrepancy.

Testing only base curves against base quotes misses both paths.

Another useful test retains target numbers but changes the scenario curve reference, proving that acceptance actually reprices instead of wrapping a stored model quote in a new report.

A dashboard needs target quote, model quote, residual in basis points, and scenario identity. Those fields support an initial investigation more effectively than a generic green calibration badge.

## Keep the conclusion narrow

Fit acceptance does not establish correct trade pricing, bump size, risk sign, or finite-difference stability. It establishes that specified calibration instruments reproduce specified targets under a stated tolerance and curve state.

If acceptance fails, retain curves and residuals for diagnosis, but do not mark the scenario risk-ready. Research access to an approximate curve and approval for formal risk use are separate claims.

Likewise, conventions matter. Instruments sharing a name but using different calendars or accrual rules can produce meaningful discrepancies. Investigate definition alignment before widening tolerances.

## Requirements behind “the fit looks good”

Ask which target snapshot, instrument population, quote units, and tolerance policy the claim concerns. Is the rule instrument-level or statistical? Have all affected curves completed acceptance? Does failure alert or block publication?

A concise desk response is: “The solver succeeded, but the scenario still needs a fit check against its bumped targets using the completed dependent curves. Comparing with morning targets could accept an unbumped curve or reject a correct one.”

## Key takeaways

Fit validation needs the right comparison object. Freeze scenario targets, recompute implied quotes from the actual scenario curves, and prevent signed cancellation from hiding failures. A fit pass is valuable evidence, not complete certification of risk.

All figures and designs are synthetic and generic. This educational engineering article contains no employer or client information and is not investment advice.
