# A Curve Can Fit While Its Finite-Difference Risk Remains Noisy

## Abstract

Passing calibration fit checks does not guarantee a stable DV01 estimate. Finite differences subtract nearby valuations and divide by a small displacement, potentially amplifying differential endpoint errors. This article uses a synthetic linear example to show why a smaller bump can worsen numerical risk. It then develops a controlled precision rerun that freezes financial inputs while changing a numerical profile. The result is diagnostic evidence, not a certified error bound.

## Desk context: a few euros become a risk problem

A trader asks why DV01 remains under review when both bumped curves pass fit validation. The developer reduces the bump from one basis point to a tenth, expecting a more accurate local estimate. Instead, the sensitivity moves further.

The problem may be numerical rather than financial. Two endpoint PVs can each look acceptable while their difference lacks enough precision for the requested sensitivity.

The primary concept is finite-difference noise amplification. The closely related engineering practice is a controlled precision rerun. We do not introduce a complete bump-selection algorithm or a universal solver tolerance.

All prior prerequisites still apply: compatible valuation state, matched quote directions, dependency-aware rebuilding, and scenario-target fit acceptance.

## The precision of the difference matters

For a signed quote sensitivity in EUR/bp, with h measured in basis points, the central estimate is:

$$
D_h=\frac{V(+h)-V(-h)}{2h}
$$

If numerical endpoint errors are e-plus and e-minus, their contribution to the estimated sensitivity is:

$$
\delta D_h=\frac{e_+-e_-}{2h}
$$

Equal common errors can cancel. Opposite errors can reinforce. The relevant quantity is not simply the size of base PV or the number of displayed decimals; it is the differential error between endpoints.

If an actual absolute error bound epsilon holds for each endpoint, the sensitivity-noise bound is epsilon divided by h. In practice, such a rigorous bound is often unavailable. Differences between two numerical settings are observations, not automatically bounds on the true error.

Smaller h can amplify noise, while larger h can increase finite-difference truncation effects. “Smaller is more accurate” is therefore not a reliable policy.

Calibration quote residuals and trade valuation errors are different quantities. A quote-fit tolerance of 0.05bp cannot be relabelled as a trade-PV error of 0.05 EUR. Curve conditioning and trade cashflow sensitivity intervene.

## Worked example: six euros become sixty EUR per basis point

Use a synthetic locally linear valuation with base PV 100,000 EUR and stipulated slope −1,000 EUR/bp.

At h = 1bp, ideal endpoint PVs are 99,000 and 101,000. Suppose numerical errors are +6 and −6 EUR. Computed endpoints become 99,006 and 100,994.

Their difference is −1,988. Dividing by two gives −994 EUR/bp, a +6 discrepancy from the stipulated slope.

Now set h = 0.1bp. Ideal endpoints are 99,900 and 100,100. With the same illustrative errors, outputs are 99,906 and 100,094. The difference of −188 divided by 0.2 gives −940 EUR/bp: a +60 error.

This deliberately fixed error pattern is a teaching construction, not a claim about every calibrator. It isolates the arithmetic: the twelve-euro differential error is divided by a denominator ten times smaller.

Freeze h at 0.1bp and rerun using a tighter numerical profile. Suppose endpoint errors reduce to +0.1 and −0.1 EUR. Outputs are 99,900.1 and 100,099.9, producing −999 EUR/bp.

The sensitivity changes by −59 EUR/bp between profiles, although each endpoint moves only 5.9 EUR. Assume both profiles satisfy their calibration quote-fit checks. Fit acceptance alone still does not settle risk precision.

As a counterexample, adding +6 EUR to both endpoints leaves the central slope unchanged. That cancellation does not prove either valuation correct.

## Change numerical precision, not the market

A precision rerun freezes trade state, market inputs, methodology, scenario direction, and h. It changes one controlled numerical setting, such as a stricter calibration termination requirement.

Do not fetch a newer market snapshot during the rerun. That would mix numerical effects with genuine input changes.

Record the numerical profile and endpoint references. The compact Python-style snippet below compares two already validated endpoint pairs:

```python
def compare_precision(coarse, tight, h_bp, tolerance):
    # Each pair is (PV_up, PV_down); lineage and fit already checked.
    if h_bp <= 0:
        raise ValueError("Positive bump required")
    d_coarse = (coarse[0] - coarse[1]) / (2 * h_bp)
    d_tight = (tight[0] - tight[1]) / (2 * h_bp)
    endpoint_shift = max(abs(a-b) for a, b in zip(coarse, tight))
    return {
        "risk_shift_eur_per_bp": d_tight - d_coarse,
        "endpoint_shift_eur": endpoint_shift,
        "status": "REVIEW" if abs(d_tight-d_coarse) > tolerance
                  else "CONSISTENT_WITH_TEST",
    }
```

Before calling it, validate pair lengths, finite values, units, and tolerance parameters. The snippet focuses only on the difference relationship.

The observed endpoint shift is intentionally not called an error bound. Likewise, CONSISTENT_WITH_TEST means agreement under this experiment, not proof of accurate risk.

Shared bias can survive both numerical profiles. A reproducible result is not necessarily a correct one.

## Four selective production controls

1. **One-variable experiment.** Freeze financial state and h while changing an approved numerical profile. Do not mix methodology replacement with precision tightening.
2. **Both endpoint records.** Retain positive and negative PVs, fit status, and profiles rather than only final DV01.
3. **No premature rounding.** Calculate risk from raw valuations, not display-rounded amounts.
4. **Qualified outcomes.** Investigate material profile dependence. Missing or failed endpoints are unavailable evidence, not permission to combine one new endpoint with one old endpoint.

Regression tests should reproduce the 59 EUR/bp profile difference. Add a common-offset property: adding the same constant to both endpoints leaves the central slope unchanged.

A stricter profile can cost more time or fail to converge. It does not automatically remove model defects. Assess accuracy evidence, stability, and performance for the intended product and use case rather than tightening every task indefinitely.

Monitor endpoint changes and risk changes alongside fit status. That gives a concrete explanation for a green fit check and an amber numerical-risk check.

Cache identity must include numerical settings that affect results. Otherwise two “precision” runs can silently retrieve the same artifact, creating false stability.

## Translating “accurate to one EUR per basis point”

Ask whether the trader means display precision, repeatability, or agreement with an independent reference. Those are distinct commitments.

At h = 0.1bp, a change of one EUR/bp in the central estimate corresponds to a 0.2 EUR change in the endpoint difference. This does not independently prescribe or certify each endpoint's absolute accuracy.

Clarify acceptable latency, allowed numerical changes, failure handling, and validation scope. One stable swap at one displacement does not certify every maturity or product.

A useful desk response is: “Both curves fit their targets, but the 0.1bp difference amplifies small endpoint changes. A tighter numerical rerun changes the estimate by 59 EUR/bp. Inputs were frozen, so this is numerical sensitivity, not a market move.”

Do not promise that tightening a solver tolerance one hundredfold makes risk one hundredfold more accurate. The propagation needs evidence.

## Key takeaways

Fit acceptance and derivative precision answer different questions. Smaller bumps can amplify differential endpoint noise. Freeze the experiment, retain both PVs, and treat profile agreement as limited evidence rather than certification.

All figures and designs are synthetic and generic. This educational engineering article contains no employer or client information and is not investment advice.
