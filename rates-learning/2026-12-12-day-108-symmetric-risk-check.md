# Test Both Directions Before Calling a Rates Residual Gamma

## Abstract

A residual after an upward rate scenario does not identify its own cause. Even with compatible PV and risk inputs, an incorrect slope, nonlinear valuation effects, or numerical instability can all leave unexplained value. A symmetric repricing check adds a downward scenario from the same frozen base. This article uses a synthetic example to separate a central slope from an even component, then translates that distinction into a compact diagnostic contract. The objective is evidence for a desk conversation, not automatic certification of gamma.

## Desk context: one number is not a diagnosis

“The two-basis-point up scenario leaves 200 EUR. Is that gamma?”

The question is reasonable, but one endpoint offers too little evidence. Before naming the residual, a developer can ask what happens when the same quote set moves equally in the opposite direction.

The prerequisite is valuation–risk coherence: trade version, base market, valuation time, pricing build, and configuration are already compatible. Today's primary concept is symmetric repricing validation. The closely related idea is odd/even decomposition, used only to distinguish slope disagreement from symmetric nonlinear effects.

This is a controlled scenario test. It is not a daily realized PnL attribution and does not address arbitrary curve twists or cross-factor risk.

## What the two endpoints reveal

Let x denote a parallel displacement of an agreed market-quote set, measured in basis points. Rebuild curves consistently after each displacement. Hold all other inputs fixed.

A linear valuation response changes sign when the displacement changes sign. With signed sensitivity D, the predicted changes are D times h and minus D times h. Negative D means the upward scenario loses value and the downward scenario gains value.

The central finite-difference slope is:

$$
D_h=\frac{PV(+h)-PV(-h)}{2h}
$$

It is measured in currency per basis point. The average of the two valuation changes is:

$$
E_h=\frac{PV(+h)+PV(-h)-2PV(0)}{2}
$$

This even component is measured in currency. The linear contribution cancels in the average. When a local quadratic approximation is appropriate, the even component is approximately one-half of the second derivative times the squared displacement.

Those qualifications matter. The central slope can contain higher-order odd effects, while the even component can contain higher-order even effects. Calibration regime changes, nonsmooth pricing, and numerical noise can also produce nonzero values. Calling the output an even component preserves its diagnostic meaning without prematurely labelling it gamma PnL.

Both scenarios must start independently from the same unmodified base. Moving a mutable market object up by h and then down by h returns it to the base; it does not generate the negative endpoint.

## Worked example: a shared 200 EUR residual

Use synthetic base PV of 1,000,500 EUR and reported signed risk of −4,500 EUR/bp.

For a two-basis-point displacement, full repricing gives:

- Up PV: 991,700 EUR, a change of −8,800.
- Down PV: 1,009,700 EUR, a change of +9,200.
- Linear predictions: −9,000 and +9,000.

Both actual-minus-predicted residuals are +200 EUR. The central slope is −18,000 divided by four, or −4,500 EUR/bp. The even component is the sum of the changes, 400, divided by two, or +200 EUR.

The reported slope therefore agrees with this finite-width check. The remaining effect points in the same direction on both sides. That supports a symmetric nonlinear interpretation more strongly than the upward residual alone, but it does not independently prove the full model correct.

Now suppose risk was incorrectly reported as −4,000 EUR/bp. The predictions would be −8,000 and +8,000. Residuals become −800 and +1,200 respectively. Their average remains +200, but their asymmetry reveals slope disagreement. Assigning both residuals to gamma would hide that disagreement.

Add independent one-basis-point repricings with changes of −4,450 and +4,550. The central slope remains −4,500 and the even component becomes +50. Halving the displacement quarters the even component, consistent with the quadratic relationship deliberately built into this example.

Real results need not follow that scaling exactly. Deviations should trigger investigation rather than forced fitting.

## Engineering a diagnostic contract

An API should reference the frozen base, both scenario identities, the quote direction, and the displacement. Apply the existing state-compatibility checks before numerical diagnosis.

The following Python-style snippet calculates diagnostic quantities only. It does not construct curves, validate lineage, or decide production tolerances.

```python
def symmetric_check(base, up, down, h_bp, signed_risk):
    if h_bp <= 0:
        raise ValueError("h_bp must be positive")
    # Inputs have already passed state and scenario checks.
    slope = (up - down) / (2 * h_bp)
    even = (up + down - 2 * base) / 2
    return {
        "slope_eur_per_bp": slope,
        "slope_gap": slope - signed_risk,
        "even_component_eur": even,
        "up_residual": up - base - signed_risk * h_bp,
        "down_residual": down - base + signed_risk * h_bp,
    }
```

The output deliberately avoids a field called gamma_pnl. For the matched example, unit tests should recover slope −4,500 and two +200 residuals. Substituting reported risk −4,000 should produce −800 and +1,200, not an unchanged “risk passed” label.

If one endpoint fails calibration, do not replace it with a linear prediction to manufacture a completed symmetric test. Preserve the successful endpoint for investigation and mark the overall diagnosis inconclusive.

## Four production checks worth keeping

1. **Immutable base construction.** Build both scenarios from the same frozen input rather than sequentially modifying a shared curve.
2. **Symmetric scenario meaning.** Use the same quote set, opposite displacements, and identical rebuild rules. A zero-rate bump is not automatically comparable to market-quote DV01.
3. **Adequate precision.** Retain unrounded PV values. Subtraction can magnify rounding effects; tolerances need both monetary and risk-scale context.
4. **Qualified conclusions.** Surface slope disagreement, even component, and endpoint residuals. Failed or unstable repricings are inconclusive, not zero risk.

A small dashboard can show direction, h, slope gap, status, and references to the three PVs. A green “gamma explained” badge implies more than this test establishes.

Also avoid circular validation. If production DV01 was calculated from exactly these endpoints, recomputing the same slope mainly checks wiring and arithmetic. Another width or an independent implementation adds evidence, but its validation scope must remain explicit.

At portfolio level, offsetting trade-level slope errors can cancel. Validate at the granularity required by the acceptance decision; a portfolio pass does not establish that every trade passed.

## Requirement discovery and interview practice

Before agreeing a threshold, ask whether the check supports a diagnostic alert or blocks publication. Near-zero net risk makes a simple percentage unstable, while large base PV can make a misleading error appear small in relative terms.

Clarify the quote set, curve rebuild procedure, sign convention, displacement, aggregation level, and whether the endpoints were also used to produce the original risk.

A useful desk response is: “Both directions leave 200 EUR, and the central slope matches reported risk. The half-size test supports a quadratic effect. These checks are consistent with local curvature, but they do not certify the model or automatically rewrite the daily explain.”

## Key takeaways

Use both directions before naming a residual. Separate a currency-per-basis-point slope from a currency-valued even component. Treat quadratic scaling as evidence, preserve failed-test states, and describe exactly what the validation establishes.

All figures are synthetic and all designs generic. This educational article contains no employer or client information and is not investment advice.
