# Quote Risk and Zero-Rate Risk: Match the Coordinates Before Explaining PnL

## Abstract

Two DV01 reports can disagree without either being wrong. One may measure sensitivity to market quotes after curve rebuilding, while another measures sensitivity to internal zero-rate nodes. Both can use currency per basis point and familiar maturity labels. This article explains the distinction through a synthetic two-coordinate mapping and a local Jacobian. It shows two consistent paths to the same linear PnL prediction, then separates algebraic consistency from independent validation of the mapping.

## Desk context: identical units, incompatible inputs

A trader supplies changes in swap quotes. A developer multiplies them by a risk vector labelled 2Y and 10Y. The calculation runs, the units appear correct, and the resulting explain is wrong.

The missing question is what was perturbed to produce that risk.

A zero-node bump and a market-quote bump followed by curve rebuilding are different experiments. Matching maturity labels does not make their sensitivities interchangeable.

The primary concept is risk coordinates. The closely related tool is a local Jacobian, interpreted simply as a table describing how zero nodes respond when market quotes change. We do not derive calibration algorithms or invert matrices.

## Two descriptions of the same local valuation change

Market quotes are inputs to curve construction. Zero rates are part of a curve representation. A single quote change can affect several zero nodes; a quote and a zero rate with the same maturity need not move one for one.

Zero sensitivity measures value response when an independent zero coordinate changes under a defined representation. Quote sensitivity measures value response when a quote changes and the agreed curve construction is repeated.

Let q denote quote movements and z zero-node movements, both measured in basis points. Entry i,j of J describes how many basis points zero node i changes locally when quote j increases by one basis point.

For small movements:

$$
\Delta z\approx J\Delta q,\qquad g_q=J^\mathsf{T}g_z
$$

The sensitivity vectors are signed currency-per-basis-point values. J has units of basis points per basis point under this convention.

A quote sensitivity is the sum of zero sensitivities weighted by how that quote moves their nodes. This is the chain rule expressed as an engineering mapping.

There are two coherent prediction paths: map quote movements into zero movements and use zero risk, or map zero risk into quote risk and use quote movements.

$$
g_z^\mathsf{T}(J\Delta q)=(J^\mathsf{T}g_z)^\mathsf{T}\Delta q
$$

This identity concerns matched linear quantities. It does not promise that full repricing under a finite market move exactly equals the approximation.

## Worked example: two routes to minus 1,200 EUR

Use a synthetic complete two-quote, two-zero-node system, with other inputs fixed. Zero sensitivities are −1,000 and −2,000 EUR/bp.

The local mapping is:

| Zero-node response to a 1bp quote increase | q1 | q2 |
| --- | ---: | ---: |
| z1 | 1.0 | 0.0 |
| z2 | 0.2 | 0.8 |

These illustrative coefficients are not a representation of a real market curve.

Suppose q1 rises two basis points and q2 falls one. The mapped zero movements are +2bp for z1 and −0.4bp for z2.

Using zero risk gives −1,000 times two plus −2,000 times minus 0.4: a prediction of −1,200 EUR.

Alternatively, q1 sensitivity is −1,000 times one plus −2,000 times 0.2, or −1,400 EUR/bp. q2 sensitivity is −2,000 times 0.8, or −1,600 EUR/bp. Multiplying these quote sensitivities by +2 and −1 again gives −1,200 EUR.

The incompatible calculation directly multiplies zero risk by quote movements. It gives zero, incorrectly suggesting cancellation.

If only q2 rises one basis point, the matched prediction is −1,600 rather than −2,000. The difference comes from the mapping coefficient, not a changed sign convention.

If independent full repricing returns −1,180, the remaining +20 residual concerns local approximation accuracy or other effects. It does not invalidate the equality between the two matched linear paths, nor identify itself automatically as gamma.

## Make coordinates part of the API contract

A risk response should identify its coordinate system, ordered axis identities, units, and base curve state. A mapping artifact needs source and target axes plus its calibration build and configuration.

Rows of J are zero nodes and columns are market quotes in this example. Naming both axes merely tenor invites accidental transposition. Equal dimensions make that defect especially dangerous because the code can still execute.

The Python-style snippet below illustrates arithmetic only. Production inputs must already pass identity, finite-value, and unit validation; anonymous positional arrays are not a sufficient external contract.

```python
def coordinate_check(g_z, jacobian, dq_bp):
    # J rows: zero nodes; columns: market quotes; all moves in bp.
    n_z, n_q = len(g_z), len(dq_bp)
    if len(jacobian) != n_z or any(len(r) != n_q for r in jacobian):
        raise ValueError("AXIS_MISMATCH")
    dz = [sum(jacobian[i][j] * dq_bp[j] for j in range(n_q))
          for i in range(n_z)]
    g_q = [sum(g_z[i] * jacobian[i][j] for i in range(n_z))
           for j in range(n_q)]
    return {"zero_moves_bp": dz, "quote_risk": g_q,
            "pnl_zero": sum(a*b for a, b in zip(g_z, dz)),
            "pnl_quote": sum(a*b for a, b in zip(g_q, dq_bp))}
```

Matching dimensions is necessary but cannot establish economic meaning. Explicitly align every axis using controlled identities before passing arrays to numerical code.

## Four selective production checks

1. **Axis contract.** Record the zero-node rows and quote columns, and align vectors by identity rather than arrival order.
2. **Unit consistency.** All movements here are in basis points. Decimal-rate coordinates require explicit conversion.
3. **Compatible state.** Use a mapping from the appropriate base market, curve method, and configuration. A date alone does not establish compatibility.
4. **Independent evidence.** Treat equal linear paths as a wiring check, then validate mapping columns and quote sensitivities using controlled quote perturbations and rebuilding.

A circular test computes both sides from the same J and congratulates itself on equality. The identity will usually hold even when J is wrong. Independently bumping q1, rebuilding, and observing the zero-node response tests the first column's meaning.

A useful negative test swaps J's columns without changing their declared quote identities. Algebraic paths can still agree, while the independent q1 check fails.

If calibration fails or required nodes are unavailable, do not create an all-zero mapping. Unavailable conversion evidence and zero sensitivity are different states.

Logs need coordinate identifiers, axis references, mapping identity, both predictions, and independent-check status. Dumping a large matrix is not necessarily useful desk communication.

## Discovering what “DV01” means

Ask which quotes or nodes are perturbed, whether curves are rebuilt, what interpolation and zero-rate conventions apply, and whether the requested explain is an intraday approximation or a formal output.

When a quant provides a Jacobian, confirm its direction and units, not only its dimensions. A small hand-checkable column example can resolve ambiguity faster than saying the matrix integration is complete.

A useful desk response is: “One report is zero-node risk; the other is market-quote risk after rebuilding. Your quote moves need matched quote risk, or zero risk paired with mapped zero moves. We should not multiply across coordinates.”

Direct bump-and-rebootstrap can also produce quote risk. Constructing J manually is not mandatory for every production pricer. The mapping explains semantics and provides a validation route, not a universal implementation prescription.

If a dashboard switches coordinate systems, update both labels and data references. Exports must preserve coordinate metadata so downstream users cannot accidentally join zero risk to quote movements by maturity text alone.

## Key takeaways

Ask “sensitivity to what?” before comparing values. Identical units do not imply identical coordinates. Two matched linear paths should agree, but that agreement does not validate the calibration mapping itself.

All figures and designs are synthetic and generic. This educational engineering article contains no employer or client information and is not investment advice.
