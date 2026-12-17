# A Cached Jacobian Is Not Automatically Valid for Today's Risk

## Abstract

A quote-to-zero mapping is a local property of a curve-construction state, not necessarily a permanent conversion table. Identical axis labels and an unexpired cache entry do not establish that a Jacobian belongs to a requested risk calculation. This article uses a synthetic two-node example to isolate the effect of selecting an old mapping. It distinguishes current-risk conversion from opening-state PnL explanation and turns that distinction into an explicit cache-eligibility contract.

## Desk context: why refresh something with the same labels?

A trader asks to reuse a cached Jacobian because the quote and zero-node labels have not changed. The developer sees a successful cache hit and returns converted risk.

Meanwhile, the market state has changed and the curve has been recalibrated. The local response coefficients differ, even though the axes retain their names.

The primary concept is a state-bound mapping. The closely related engineering question is cache eligibility. The discussion does not introduce second-order coordinate transformations or prescribe a universal market-move threshold for reuse.

The central requirement is not “always use the newest matrix.” It is “use a mapping appropriate to the requested baseline.”

## Local response belongs to a baseline

Curve construction maps quotes into a representation such as zero rates. Its Jacobian describes local response around a particular base state. Nonlinear calibration, interpolation choices, configuration changes, or node selection can affect that response.

A mapping can be old in two different senses: generated earlier, or inconsistent with the state requested now. A matrix generated a minute ago with the wrong configuration is not compatible. A mapping generated earlier may remain appropriate for a request explicitly targeting its original frozen baseline.

Time-to-live governs cache lifecycle. It does not prove economic applicability.

This example adopts a conservative policy: conversion requires the same base-state identity and compatible axes, units, method, and configuration. Cross-state approximate reuse may be legitimate under a separately approved policy, but it requires evidence and explicit scope. It should not arise accidentally from a cache hit.

## Do not “refresh” away an opening explain

There is an important distinction between new risk at M1 and an opening-state explanation of the move from M0 to M1.

An opening first-order explain uses risk and mapping based at M0. Replacing only its mapping with J1 because it is newer changes the calculation's meaning and can create an inconsistent pair.

For a new risk calculation based at M1, use M1-compatible risk and mapping. Both J0 and J1 may therefore have valid concurrent uses.

An interface accepting only “latest” hides this distinction. A request should identify the intended baseline and purpose, while its response records the artifact actually used.

## Worked example: isolate the mapping replacement

Retain the synthetic two-quote, two-zero-node structure. The request now concerns risk conversion at M1. Its zero sensitivities are −1,000 and −2,000 EUR/bp.

To isolate mapping selection, use that same M1 risk in both calculations. This is a controlled comparison, not a claim that risk stays constant as real markets move.

| Zero response to a 1bp quote increase | J0: q1 | J0: q2 | J1: q1 | J1: q2 |
| --- | ---: | ---: | ---: | ---: |
| z1 | 1.0 | 0.0 | 1.0 | 0.0 |
| z2 | 0.2 | 0.8 | 0.3 | 0.7 |

Consider a small scenario from M1: q1 rises two basis points and q2 falls one.

J0 maps this to zero movements of +2 and −0.4bp, producing a linear prediction of −1,200 EUR. J1 maps it to +2 and −0.1bp, producing −1,800 EUR.

The mapping-only replacement difference is:

$$
\delta P=g_z^\mathsf{T}(J_1-J_0)\Delta q=-600\ \mathrm{EUR}
$$

This is a difference between linear predictions with risk and scenario frozen. It is not realized loss or a separately observed market PnL. If a complete refresh also changes zero risk, the total prediction change contains additional effects.

Converted quote risks are −1,400 and −1,600 under J0, versus −1,600 and −1,400 under J1. Both totals are −3,000 EUR/bp. A parallel-direction check can therefore miss the replacement effect.

If both quotes rise one basis point, both mappings predict −3,000. Agreement in that direction does not establish equivalence for the non-parallel scenario.

## Check eligibility after the cache hit

The cache identity or immutable artifact metadata must resolve the base state, axes, units, curve method, and configuration.

The Python-style snippet below illustrates the decision contract. Required fields and request purpose have already been validated.

```python
def mapping_status(mapping, request):
    hard = ("axis_signature", "units", "curve_method", "config_id")
    if any(mapping[k] != request[k] for k in hard):
        return "INCOMPATIBLE"
    if not mapping["calibration_ok"]:
        return "UNAVAILABLE"
    if mapping["base_state_id"] != request["base_state_id"]:
        return "REFRESH_REQUIRED"
    return "MATCHED"  # Eligibility only; not proof of numerical accuracy.
```

Classifying failures helps operations. Incompatible axes or method require investigation or a different request; a different base requires refresh under this policy; failed calibration means conversion is unavailable.

A MATCHED result establishes eligibility only. Independently perturbed quote rebuilds are still needed to validate the mapping's numerical meaning.

## Four selective production controls

1. **Explicit baseline.** Separate opening explains from current-risk requests. Never silently insert a newer mapping into a historical calculation.
2. **Eligibility before arithmetic.** A present cache entry with the wrong state must not return an unqualified conversion.
3. **Coherent selection after refresh.** Select the new mapping only after calibration and validation, without combining new axis metadata with an old matrix.
4. **No silent approximation.** Refresh failure remains unavailable unless an approved fallback explicitly permits labelled approximate reuse.

Regression cases should include an M0 request using J0, an M1 request incorrectly retrieving J0, and an M0 historical request that must not be automatically switched to J1. Add a same-state request with a different configuration and reject it.

A valuable cache test injects an existing but unsuitable artifact. Testing only cache misses overlooks the more dangerous path: a successful hit that supplies the wrong economic object.

Monitor state-mismatch refreshes separately from failed recalibrations. The former may be normal workflow; combining both into one cache-error alarm creates noise.

Avoid a mutable alias called current as the sole evidence of what was used. Preserve immutable mapping references so repeated calculations can be reconstructed.

## Requirements behind “do not recalculate every time”

Clarify whether the request repeats the same frozen state or asks for cross-state approximation. The former is ordinary caching; the latter changes the validation policy.

Ask whether the output serves current risk, an opening PnL explain, or historical replay. If fallback is required, specify approval, applicable directions and displacement ranges, visible status, and expiry conditions.

Do not invent a rule such as “reuse below five basis points” from this synthetic example. A performance goal does not calibrate a financial approximation.

A concise desk response is: “J0 can remain appropriate for an M0 opening explain. For new risk at M1, our policy requires an M1 mapping. If refresh fails, conversion is unavailable unless an explicit fallback policy permits labelled reuse.”

## Key takeaways

Cache age and economic eligibility are different. Match the requested baseline rather than selecting the newest artifact by default. Preserve immutable mapping evidence, distinguish refresh from incompatibility, and never disguise fallback as an exact conversion.

All figures and designs are synthetic and generic. This educational engineering article contains no employer or client information and is not investment advice.
