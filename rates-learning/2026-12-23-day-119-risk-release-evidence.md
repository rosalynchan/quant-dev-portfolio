# Writing Rates Release Notes That the Evidence Can Support

## Abstract

A small portfolio-level change can conceal meaningful trade-level differences. For a front-office developer, a useful Rates release note is therefore an evidence-backed impact statement, not a summary of green test badges. This article shows how to compare signed quote DV01 across calculation versions, preserve the distinction between net and gross changes, and communicate a bounded conclusion. It also separates validated scope from approved production use. All figures, identifiers, and policies below are synthetic; the discussion is educational, not investment advice.

## The desk question behind the release note

A trader asks: “Has risk changed materially, and can we switch?”

Those are two different questions. The first requires a comparable old-versus-new calculation and a definition of materiality. The second requires a decision about permitted use. A regression report can inform that decision without making it.

Yesterday's conceptual trap was that a result can turn green because an acceptance rule changes, even when the numerical output does not improve. Release communication introduces another trap: a numerical statement may be true but too narrow to support the conclusion attached to it. “Net DV01 moved by only one” does not establish that every trade is unaffected.

The practical objective is to make each claim traceable to an observable result, a population, and a limitation.

## Define the comparison before describing its impact

For this example, signed parallel quote DV01 means the first-order PV response, in EUR per basis point, to an upward parallel move in the specified market quotes. Negative risk means an upward move reduces PV locally. This convention must be stated: some systems instead display a positive loss amount.

Hold trade economics, valuation time, market snapshot, fixings, and the risk definition fixed. Replace only the calculation version under review. A changed market snapshot is not an innocuous implementation detail; it changes what the difference can mean.

For trade $i$, define the version difference, portfolio net change, and gross change:

$$
\Delta D_i=D_i^{new}-D_i^{old},\qquad
N=\sum_i\Delta D_i,\qquad
G=\sum_i|\Delta D_i|.
$$

Gross change here is a diagnostic of version differences. It is not gross market exposure, a hedge notional, or a loss bound. Its meaning also depends on aggregation granularity. One parallel DV01 per trade does not reveal migration between maturity buckets. A statement supported by parallel-risk evidence should not quietly become a claim about bucketed risk.

## Worked example: a small net movement with two exceptions

Consider three synthetic EUR vanilla swaps, valued against the same frozen inputs.

| Trade | Old DV01, EUR/bp | New DV01, EUR/bp | New minus old, EUR/bp |
|---|---:|---:|---:|
| A | -1,000 | -988 | +12 |
| B | +800 | +789 | -11 |
| C | -200 | -200 | 0 |
| Portfolio | -400 | -399 | +1 |

The net change is +1 EUR/bp. Gross change is 23 EUR/bp, and the largest absolute trade-level change is 12 EUR/bp on A. The opposite changes on A and B largely cancel. Reporting the net change as 0.25% of the old portfolio's absolute DV01 does not resolve that cancellation.

Suppose the pre-agreed demonstration policy requires both an absolute net change no greater than 2 EUR/bp and every absolute trade-level change no greater than 5 EUR/bp. Equality passes. The portfolio check passes, but A and B breach the trade-level condition. The overall outcome is REVIEW.

These are old-versus-new consistency checks, not an independent certification of correctness. Both versions could share an error.

For a hypothetical parallel quote move of +3 bp, the old linear PV-change estimate is -1,200 EUR and the new estimate is -1,197 EUR:

$$
(D^{new}_{portfolio}-D^{old}_{portfolio})\times3
=1\times3=3\ \mathrm{EUR}.
$$

That three-euro difference is between first-order scenario predictions. It is neither realized PnL nor an independently repriced scenario difference. It excludes curvature, time passage, and cash flows.

## Generate a summary from matched evidence

A compact implementation should pair complete results before calculating statistics. Missing data must not become a zero sensitivity.

```python
def impact_summary(old, new, expected_ids, state_key):
    # compare complete, matched evidence; never turn missing rows into zero
    assert set(old.rows) == set(new.rows) == set(expected_ids)
    assert old.state_key == new.state_key == state_key
    assert old.risk_definition == new.risk_definition
    delta = {k: new.rows[k].dv01 - old.rows[k].dv01
             for k in expected_ids}
    return {
        "old_run": old.id, "new_run": new.id,
        "population_id": old.population_id,
        "net_change_eur_per_bp": sum(delta.values()),
        "gross_change_eur_per_bp": sum(abs(x) for x in delta.values()),
        "max_abs_change_eur_per_bp": max(map(abs, delta.values())),
        "approval": "NOT_ASSERTED",
    }
```

This is Python-style pseudocode, not a complete validation service. The state key binds the common economic and market inputs. Calculation-version identities remain separate because they are intentionally different. The risk definition covers coordinates, sign, units, and recalibration conventions.

The summary should retain immutable run and population references. A separately versioned policy evaluation determines the test outcome. Neither object should assert deployment approval.

A dashboard can show net change, gross change, maximum absolute change, and the exception list together. Filtering out REVIEW rows before recalculating a headline would create a different population and a misleading headline. If a rerun changes the evidence, create a new summary rather than silently redirecting an old release note to different numbers.

## Four selective production controls

1. **Completeness:** require the expected trade identities on both sides. Missing, duplicate, or unmatched records prevent a full-population claim. An empty sample is not evidence of zero impact.
2. **Comparability:** reject a version-impact comparison when frozen state or risk semantics differ. Matching metadata is necessary, but the upstream construction of those identities also needs testing.
3. **Aggregation semantics:** test that +12 and -11 produce net +1 and gross 23. Reordering input records must not change the summary.
4. **Claim boundaries:** obtain approval and deployment status from their respective records, never infer either from PASS.

For this workflow, expected-versus-matched counts and the number of incomparable records are useful operational signals. More dashboard metrics do not compensate for an undefined population.

## Translate the requirement, then write the note

When a trader says “material,” clarify whether the intended decision concerns portfolio hedging, trade allocation, or another use. Ask whether the requested scope is the frozen sample or the entire book. Confirm whether “difference” means version movement, reference discrepancy, or actual PnL.

A developer can answer:

> “The portfolio net change is one euro per basis point, but two trade-level checks breach the agreed tolerance. This remains a review item, not a production-use approval.”

A defensible release note would identify the three-trade frozen sample, report net +1, gross 23, and maximum absolute change 12 EUR/bp, and state that the combined policy outcome is REVIEW. It would explicitly exclude maturity-bucket coverage and untested products.

If the trader asks whether PnL differs by only three euros, preserve the qualifier: that is a linear prediction difference for one hypothetical +3 bp parallel scenario. Do not promote it into a general impact bound.

Useful interview questions are: Why can a net statistic conceal implementation impact? What does a missing trade do to the claim? Can agreement between two versions establish accuracy? What additional evidence supports “approved” or “deployed”?

## Key takeaways

- Pair the same population and frozen state before attributing differences to a calculation version.
- Report cancellation-sensitive statistics alongside the net number.
- Distinguish consistency evidence from independent accuracy evidence.
- Keep scenario approximations separate from actual PnL.
- Make validated scope explicit; test outcomes do not authorize production use.
