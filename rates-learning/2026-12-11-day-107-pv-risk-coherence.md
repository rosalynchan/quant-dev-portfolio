# A Corrected PV Needs Compatible Risk Before It Can Explain PnL

## Abstract

A valuation can be valid while its accompanying risk is unsuitable for explanation. This happens when corrected PV results are combined with sensitivities from an older pricing build, market snapshot, or configuration. The numbers may look plausible and every service may report success, yet the relationship between them is broken. This article develops valuation–risk coherence through a synthetic Rates example and turns it into a small compatibility contract. The aim is to identify invalid pairings before interpreting their residuals.

## The desk problem: both services are green

A trader receives a corrected valuation and asks for the PnL explain to refresh. The PV service returns the new result. The risk service returns a cached DV01. Coverage is complete, response times are acceptable, and the dashboard shows no missing trades.

Nevertheless, the explain develops an unexpected residual. Someone asks whether gamma has become more important. The first investigation should be simpler: does this sensitivity belong to the valuation function and starting state being explained?

Controlled result replacement solves which revision is selected. It does not automatically establish that separately produced PV and risk results are compatible. Today's primary concept is valuation–risk coherence; the closely related engineering concept is a compatibility gate before explanation.

## Risk is a property of a valuation state

PV describes value at a particular state. A sensitivity describes how that valuation changes locally under a specified perturbation. It is not a portable label that can be attached to any later PV.

Trade economics, valuation time, market snapshot, pricing build, and configuration define important parts of that state. Changing a pricing implementation can alter both the level of PV and its slope with respect to market inputs. A corrected level with an obsolete slope is not a coherent starting point for prediction.

The example uses a signed parallel market-quote sensitivity in EUR per basis point. It measures the first-order PV response to an upward one-basis-point shift in the agreed quote set, with curves rebuilt under the specified procedure. A negative number means that this upward move reduces value.

This is an explicit convention, not a claim that every desk labels DV01 identically. Some systems report a positive loss measure. Risk definitions also include the bump size, direction, curve construction treatment, and numerical method. Matching base-state metadata does not settle those definitions.

PV and risk can have different result identifiers. They are different calculation products. What matters is compatible economic and computational lineage, plus an appropriate risk definition—not equality of unrelated identifier strings.

A compatibility check is necessary, not sufficient. Matching labels cannot prove that an implementation is correct, and copied metadata is not evidence that a sensitivity was actually calculated from the declared base state.

## Worked example: manufacturing a residual with an old slope

All figures are synthetic. Hold the trade, valuation time, and cashflows fixed. There are no new trades or time effects. The market change is exactly a two-basis-point upward shift in the agreed parallel quote direction.

At the starting snapshot M0:

- The old pricing build gives PV of 1,000,000 EUR and sensitivity of −4,000 EUR/bp.
- The corrected build gives PV of 1,000,500 EUR and sensitivity of −4,500 EUR/bp.
- Repricing the corrected build at the shifted snapshot M1 gives PV of 991,500 EUR.

Using the corrected build at both endpoints, the controlled market revaluation is:

$$
\Delta PV_{\mathrm{new}}=991{,}500-1{,}000{,}500=-9{,}000\ \mathrm{EUR}
$$

The matched first-order prediction is:

$$
\widehat{\Delta PV}=(-4{,}500)\times 2=-9{,}000\ \mathrm{EUR}
$$

The linear prediction happens to match exactly in this constructed example. Using old risk instead predicts −8,000 EUR and leaves a residual of −1,000 EUR. Here that residual is deliberately caused by an incompatible slope, not gamma. In real data, several effects can coexist, so the size of a discrepancy alone cannot establish causation.

There is a second boundary worth preserving. Comparing the old-build starting PV directly with the corrected-build ending PV gives −8,500 EUR. That combines the +500 EUR starting-state method correction with the −9,000 EUR controlled market revaluation. It is not the same comparison.

This is why an explain needs a defined baseline as well as compatible risk. Result replacement must not quietly change the meaning of the endpoints.

## A compact compatibility contract

Risk caches keyed only by trade and market date are insufficient. One date can contain several market snapshots, and one snapshot can be used by several pricing builds.

The following Python-style pseudocode illustrates a narrow pairing gate:

```python
def matched_pair(pv, risk):
    fields = ("trade_version", "valuation_time", "market_id",
              "pricing_build", "config_id", "currency", "scope_id")
    mismatch = [f for f in fields if pv[f] != risk[f]]
    if mismatch:
        raise ValueError({"status": "INCOMPATIBLE", "fields": mismatch})
    if risk["measure"] != "SIGNED_PARALLEL_QUOTE_1BP":
        raise ValueError("Unsupported risk definition")
    return {"pv": pv["value"], "risk_1bp": risk["value"],
            "status": "MATCHED"}
```

The referenced metadata must be immutable and resolvable. A configuration identifier cannot mean “whatever configuration is current.” The risk record should also retain evidence of the base valuation from which its perturbations were produced.

A controlled risk-definition identifier is preferable to guessing meaning from free text. The caller must still ensure that the observed market move corresponds to the quoted parallel direction. Total DV01 does not explain an arbitrary curve twist.

If pairing fails, the application should not substitute zero risk. It may display corrected PV and historical risk separately, with clear status, while blocking the automatic explain that depends on their compatibility.

## Four selective production checks

1. **Cache separation.** A pricing-build or risk-definition change must not silently reuse an incompatible entry.
2. **Pairwise acceptance.** Test that new PV with old risk is rejected, not merely that both endpoints return numbers.
3. **Units and direction.** Verify EUR/bp, the sign convention, and the unit of the observed move. Multiplying a per-basis-point sensitivity by 0.0002 instead of two is a separate dimensional error.
4. **Visible readiness.** Distinguish missing risk from present-but-incompatible risk, and distinguish PV-only readiness from explain readiness.

Useful regression cases include identical dates with different snapshots and identical snapshots with different pricing builds. After deliberately rejecting the old sensitivity, introduce matched risk and recover the −9,000 EUR prediction.

Investigate selected result references and lineage before relying on numerical closeness. An obsolete sensitivity can coincidentally match a new one for some trades. Such coincidence is not a general reuse policy. A documented equivalence assessment can justify specific compatibility rules; an ad hoc decision should not.

## Turning “refresh the risk” into requirements

Ask what the trader intends to do with the number. Historical risk may be useful for reference, but that does not authorize presenting it as matched input to a current explain, limit decision, or hedge calculation.

Clarify the quote set, sign convention, effect of the PV correction on risk, and the desired behavior while compatible risk is unavailable. Should the dashboard retain an older complete report or show corrected PV with a blocked explain?

A concise desk response is: “The corrected PV is available, but the cached sensitivity belongs to the previous pricing build. I can show PV-only now. I will mark the explain ready only when matched risk and its definition pass validation.”

## Key takeaways

A valid PV does not automatically make an explain valid. Pair value and sensitivity through their underlying state, verify the risk convention, and preserve consistent comparison endpoints. Only then investigate what the residual means.

All examples are generic and synthetic. They disclose no employer or client information and are educational engineering material, not investment advice.
