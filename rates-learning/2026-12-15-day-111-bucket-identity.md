# Matching Total DV01 Does Not Validate the Risk Buckets

## Abstract

A Rates risk vector can have the correct total and the wrong economic meaning. Swapping two maturity labels preserves the sum, so a parallel-shift check may pass while a non-parallel PnL prediction reverses sign. This article develops bucket identity through a synthetic two-quote example. It connects directional validation to keyed data alignment, explains what set checks cannot establish, and translates “show me 2Y and 10Y risk” into an explicit engineering contract.

## Desk context: the total is right, the explain is wrong

A trader sees matching total DV01 but an implausible curve PnL explain. The developer discovers that the values for two quote buckets have been attached to opposite labels.

Nothing changed in the sum. A parallel scenario still produces the same first-order prediction. Yet a move in which the short and long quotes travel in opposite directions exposes a large error.

The primary concept is bucket identity. The closely related idea is directional coverage: what market directions the validation evidence actually tests. This is not a new introduction to curve construction, gamma, or hedge optimization.

## A total is one projection of a vector

Use signed market-quote sensitivities in EUR per basis point. Each component corresponds to perturbing a specified market quote and rebuilding curves under an agreed procedure. A quote bucket is not simply a grouping of cashflows by maturity.

Under compatible coordinates, scope, and local differentiability, summing components gives the first-order response to shifting all included quotes upward together. Finite-size independent repricings may differ because of numerical or nonlinear effects.

For a defined small quote movement, the linear prediction is:

$$
\widehat{\Delta PV}=\sum_k D_k\,\Delta q_k
$$

Risk is in EUR/bp and the movement is in bp, producing EUR. The multiplication is meaningful only when the sensitivity and movement refer to the same coordinate.

A parallel check probes one direction: equal movements in all included components. It cannot detect every change to the vector. Increasing one component and decreasing another by the same amount preserves that projection.

This extends validation granularity from trades to market directions. Aggregate agreement does not certify the components that produced it.

## Worked example: a label swap reverses the prediction

Consider one synthetic currency and quote family with two included coordinates. Other factors remain fixed.

| Quote bucket | Correct sensitivity | Swapped sensitivity | Quote move |
| --- | ---: | ---: | ---: |
| 2Y | −1,000 | +1,000 | +2bp |
| 10Y | +1,000 | −1,000 | −2bp |
| Sum | 0 | 0 | Non-parallel |

Sensitivities are EUR/bp. The correct linear prediction is −1,000 times two plus +1,000 times minus two: −4,000 EUR.

The swapped mapping predicts +4,000 EUR. The difference between predictions is 8,000 EUR, despite identical total DV01.

If both quotes instead rise by two basis points, both mappings predict zero. No tighter tolerance on that parallel result can reveal this particular permutation. The test direction lacks the necessary information.

Suppose independent full repricing in the non-parallel scenario gives −3,980 EUR. Actual minus predicted is +20 with the correct mapping, but −7,980 with the swapped mapping. Repair the coordinate assignment before attributing the large residual to curvature. Even the remaining +20 does not identify its own cause.

As a quick additional check, move only the 2Y quote up one basis point. Correct and swapped predictions are −1,000 and +1,000 respectively. That direction exposes this swap, although passing it would not certify every other bucket.

Explicit movements are clearer than an ambiguous scenario nickname. State “2Y +2bp, 10Y −2bp” rather than relying on desk-specific interpretations of a steepener.

## Bucket identity is more than a maturity label

A useful key distinguishes currency, curve or quote family, quote instrument, and maturity point. It also belongs to a controlled risk definition.

Two fields labelled 2Y may refer to different curves. A zero-rate-node sensitivity cannot automatically be multiplied by a par-swap-quote movement merely because both labels contain the same maturity.

Array position is not an economic identifier. If a producer emits 2Y then 10Y while a consumer sorts strings into 10Y then 2Y and zips anonymous values, the numbers remain plausible while their meaning changes.

Sorting should affect presentation, not the pairing used in a financial calculation.

## Align by identity before multiplying

The following Python-style snippet illustrates exact key alignment. Assume upstream validation has rejected duplicate rows, established compatible state and risk definitions, and imported math.

```python
def bucket_explain(risk, moves, expected_keys):
    # Keys identify currency, curve, quote instrument and maturity.
    expected = set(expected_keys)
    if set(risk) != expected or set(moves) != expected:
        raise ValueError("BUCKET_IDENTITY_MISMATCH")
    if any(not math.isfinite(x) for x in (*risk.values(), *moves.values())):
        raise ValueError("INVALID_VALUE")
    contributions = {k: risk[k] * moves[k] for k in expected}
    return {"linear_pnl": sum(contributions.values()),
            "contributions": contributions}
```

Exact set checks prevent an inner join from silently dropping missing coordinates. A missing risk entry does not mean zero unless an explicit, controlled sparse representation defines that behavior.

This function still cannot detect a value already attached to the wrong valid key. Equal key sets establish population alignment, not correct lineage. Each sensitivity needs evidence linking it to its intended perturbation scenario.

## Four selective production controls

1. **Unique identity.** Reject duplicate full keys before building dictionaries; do not let later rows silently overwrite earlier evidence.
2. **Compatible coordinates.** Match risk definition, currency, curve, instrument, and maturity to the quote movement.
3. **Stable mapping.** Reordering inputs leaves results unchanged. Deliberate label permutations are caught by controlled bucket-direction tests or known mapping regressions.
4. **Honest coverage.** Distinguish a passed parallel check from completed checks of the required bucket directions.

Regression tests should assert the correct non-parallel prediction of −4,000 and the swapped prediction of +4,000. Testing only a zero total would preserve the defect.

A practical dashboard exposes contribution-level pairs: sensitivity, movement, full key, and scenario reference. Investigate those before widening tolerances or changing gamma logic.

A display-only label error and a calculation-join error require different incident descriptions. Neither should be minimized, but a presentation issue should not be inaccurately reported as a pricing-engine defect.

Exports and APIs should retain keys, not only anonymous lists. A page's visible headers do not automatically travel with downstream scripts.

## Discovering the real requirement

When asked for “2Y and 10Y DV01,” clarify the curve, quote type, perturbation, rebuild procedure, and sign convention. Then establish whether users only view parallel totals or consume non-parallel explains and maturity-specific hedge information.

Ask how missing buckets are represented and whether sparse zeros are explicitly supported. A stable column name does not guarantee a stable economic coordinate after a risk-definition change.

A concise desk response is: “The total matches because the label swap preserves the sum. That validates neither bucket assignment nor the non-parallel explain. We need the agreed coordinate identities and direction checks before marking the vector validated.”

Partial direction coverage may be a legitimate labelled deliverable. It is not permission to present an untested remainder as a complete pass.

## Key takeaways

Risk numbers need market-direction identities. A parallel total is only one projection, and exact key alignment is only one control. Preserve value lineage, validate the directions required by the use case, and keep missing evidence distinct from zero.

All figures and designs are synthetic and generic. This educational engineering article contains no employer or client information and is not investment advice.
