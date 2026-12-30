# Replay the Evidence Before Blaming the Rates Risk Engine

## Abstract

A deteriorating PnL-explain residual does not immediately identify a defective sensitivity calculation. The report may have consumed the wrong shock or assembled otherwise valid artifacts incorrectly. This article separates frozen-artifact replay from calculation replay and uses a synthetic swap example to localize an explanation mismatch. The objective is reproducible evidence and bounded conclusions, not automatic root-cause diagnosis. All figures are generic and educational, not investment advice.

## The desk question

“The candidate residual worsened by one hundred euros. Is DV01 wrong?”

A contribution ranking tells a developer which observation deserves attention, not why it changed. Before rebuilding curves or adjusting numerical settings, reproduce what the report should have calculated from its saved evidence.

The workflow has distinct objects: a target revaluation, a saved risk artifact, and explain assembly. Correct risk can still produce a misleading report if assembly selects another snapshot's market move.

We use a frozen-time, market-only EUR swap revaluation. Trade economics, fixings, cash flows, and valuation time remain fixed. This is narrower than full daily PnL.

## Two different replay questions

Artifact replay reads the immutable risk and shock referenced by a historical report and independently recomputes the explanation and residual. It does not invoke the pricer. Its question is whether the report faithfully used the specified evidence.

Calculation replay rebuilds the sensitivity using the original trade, market, configuration, and calculation version, then compares it with the saved artifact. Its question is whether that artifact can be reproduced.

Neither establishes financial correctness by itself. A report may faithfully assemble wrong risk; a calculation may reproducibly generate the same error. Independent references, scenarios, or methodological evidence are separate requirements.

“Frozen” must mean more than a date label. Evidence identities should resolve valuation time, trade revision, opening and endpoint markets, fixings, risk definition, and calculation and assembly versions. If historical inputs are unavailable, report that limitation rather than silently substituting latest data.

## The arithmetic boundary

For signed quote DV01 $D$ in EUR/bp, quote move $\Delta q$ in bp, and fixed target $P$:

$$
E=D\Delta q,\qquad R=P-E,\qquad
g_E=E_{\mathrm{reported}}-E_{\mathrm{replayed}}.
$$

The explain gap is a discrepancy between a reported result and evidence replay. It is not trading profit or a sensitivity error against an independent reference.

With the same target, reported-minus-replayed residual gap should have the opposite sign. That gives a useful reconciliation check, but not a complete diagnosis.

## Worked example

Benchmark PV moves from 100,000 to 97,950 EUR, giving fixed market revaluation of -2,050 EUR. The quote moves from 4.0000% to 4.0200%: 0.0200 percentage points, or 2 bp.

Official and candidate saved opening DV01 are both -1,000 EUR/bp.

The official report explains -2,000 EUR and leaves residual -50. The candidate report explains -1,900 and leaves residual -150.

Replaying the candidate's saved DV01 against the manifest's 2 bp shock produces -2,000 EUR explanation and -50 residual:

| Quantity, EUR | Official report | Candidate report | Candidate artifact replay |
|---|---:|---:|---:|
| Fixed target | -2,050 | -2,050 | -2,050 |
| Explanation | -2,000 | -1,900 | -2,000 |
| Residual | -50 | -150 | -50 |

The candidate explain gap is +100 EUR; its residual gap is -100. The first observed inconsistency is between assembly output and saved evidence, not between the two saved DV01 values.

Inspecting the consumption record reveals that candidate assembly actually used 1.9 bp from another snapshot. Multiplying -1,000 by 1.9 reproduces -1,900. Replacing only that input with the manifest's 2 bp, while holding other assembly inputs fixed, restores -2,000.

This supports a precise conclusion: the mismatched shock selection accounts for this observation's hundred-euro discrepancy. It does not establish why the wrong snapshot was selected. A cache key, selector rule, or message binding remains a hypothesis until code and logs support it.

The remaining -50 EUR residual is also unresolved. Repairing assembly does not explain every remaining financial effect or recover a trading loss. The target stays -2,050 EUR.

## A compact replay design

The following Python-style core performs single-factor artifact replay. Production preconditions validate finite values, currency, coordinates, units, and evidence identities.


```python
def replay_explain(evidence):
    p = evidence.target_revaluation_eur
    d = evidence.saved_dv01_eur_per_bp
    dq = evidence.manifest_move_bp
    e = d * dq
    r = p - e
    return {
        "evidence_id": evidence.id,
        "replayed_explain_eur": e,
        "replayed_residual_eur": r,
        "explain_gap_eur": evidence.reported_explain_eur - e,
        "residual_gap_eur": evidence.reported_residual_eur - r,
        "consumed_shock_matches_manifest":
            evidence.consumed_shock_id == evidence.manifest_shock_id,
    }
```

A consumption identity mismatch prevents normal acceptance. Numerical replay remains an isolated diagnostic, not permission to publish the result.

Retain reported and replayed values together. Give the diagnostic its own run identity and investigation purpose. Do not overwrite the historical report. Any authorized report revision should follow the existing versioned correction process and preserve the original evidence.

## Four selective controls

1. **Evidence resolution:** historical references must locate the intended artifacts; missing evidence cannot fall back to latest.
2. **Consumption matching:** compare manifest identities with what assembly actually consumed.
3. **Numerical reconciliation:** explain and residual gaps must offset for the fixed target, within the agreed monetary tolerance.
4. **Output isolation:** investigation runs do not automatically replace official reports.

Tests should reproduce +100 and -100 EUR gaps, a zero-gap matching case, and a missing-evidence rejection.

A shared scaling bug can make report and replay agree incorrectly if both use the same defective helper. Preserve an independently hand-worked expectation and explicit quote-unit contract. Identity tests and arithmetic tests complement each other.

The most useful dashboard labels are “assembly replay mismatch” and “consumed shock mismatch,” not an automatically asserted “model defect.” Logs should identify selected and manifest shock references and run identities without unnecessarily exposing trade details.

A minimal reproducible package should cover the selected observation. Exporting an entire book is not inherently necessary. Keep real work evidence inside authorized systems; public examples should remain synthetic.

## Requirement discovery and desk communication

Clarify whether “rerun” means reproducing a historical report, recalculating current risk, diagnosing a mismatch, or publishing a correction. Ask whether original versions and configurations are available and whether consumed-input identities were recorded.

A useful desk response is: “The saved DV01 is unchanged. A mismatched consumed shock reproduces this observation's explain gap; the selection mechanism remains under investigation.”

That statement separates observation, controlled experiment, and unresolved mechanism. It avoids jumping from a residual alert to an unsupported claim that a DV01 bug has been fixed.

## Key takeaways

Replay saved evidence before adding new calculation variables. Locate the first demonstrated inconsistency, then investigate its mechanism. Reproduction is not correctness, and a single-observation finding does not establish book-wide impact. Preserve history and keep diagnostics separate from official output.
