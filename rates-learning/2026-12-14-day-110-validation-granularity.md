# A Portfolio Risk Check Can Pass While Its Trades Fail

## Abstract

Agreement in portfolio DV01 does not establish agreement in every trade that contributes to it. Opposite sensitivity errors can cancel perfectly, leaving a clean aggregate while individual results breach validation tolerances. This article develops validation granularity through a two-trade Rates example. It distinguishes net discrepancy from gross discrepancy, explains why trade and portfolio gates answer different questions, and shows how an API can retain both conclusions without silently dropping failed evidence.

## Desk context: the total matches

A trader sees zero difference between reported portfolio risk and a repricing-based check. The developer nevertheless reports two trade-level failures.

“Why is validation still under review if the total is right?”

The answer depends on the intended use. A fixed portfolio total can agree because errors cancel. If the tool subsequently supports trade drill-down, partial termination, reweighting, or trade-level hedge sizing, those hidden errors matter directly.

The primary concept is validation granularity. The closely related mechanism is error cancellation. We retain the previous mixed tolerance policy but do not add new curve factors, currencies, or nonlinear risk measures.

## Aggregation changes the question

Let D be reported signed sensitivity and C the checked slope, measured in EUR per basis point for the same parallel quote direction. For each trade, the signed discrepancy is C minus D.

Two useful summaries are:

$$
E_{\mathrm{net}}=\left|\sum_i(C_i-D_i)\right|,\qquad
E_{\mathrm{gross}}=\sum_i|C_i-D_i|
$$

Net discrepancy asks whether the aggregate slopes agree for the fixed population and weights. Gross discrepancy preserves the magnitude of disagreements before opposite signs cancel.

Here gross discrepancy means the sum of absolute validation differences. It is not gross DV01, a hedge instruction, or a predicted loss.

Net discrepancy cannot exceed gross discrepancy. A large separation suggests cancellation, but it does not identify a pricing defect or prove a shared cause.

State compatibility remains a prerequisite. Trade versions, market snapshots, valuation times, pricing builds, currency, and risk definitions must be appropriate for the comparison. Aggregating incomparable data is a different problem from cancellation.

## Worked example: zero net, forty gross

Consider two synthetic trades:

| Trade | Reported D | Checked C | Signed discrepancy |
| --- | ---: | ---: | ---: |
| A | −4,500 | −4,480 | +20 |
| B | +4,500 | +4,480 | −20 |
| Portfolio | 0 | 0 | 0 |

All values are EUR/bp. Net discrepancy is zero, while gross discrepancy is forty.

Use illustrative tolerance parameters a = 2 EUR/bp and r = 0.001. The allowed gap is a plus r times the larger absolute sensitivity estimate. These learning parameters are not a recommended desk standard.

A's allowance is 6.5 EUR/bp and its gap is twenty, so it requires review. B has the same result. At portfolio level, the allowance is two and the net gap is zero, so the aggregate check passes.

Under a contract requiring both levels to pass, the final status is REVIEW. Preserve net_pass as true and identify A and B as failing trades. Neither conclusion should erase the other.

For this unchanged portfolio, the linear prediction difference is zero in the shared quote direction. Remove B, however, and A's two sensitivity estimates produce linear predictions differing by forty EUR for a two-basis-point move. That figure is a prediction difference, not an observed trading loss or an error bound.

## The reverse implication also fails

Trade-level passes do not guarantee a portfolio pass. Small discrepancies can accumulate in the same direction.

Suppose three trades each have reported sensitivity zero and checked sensitivity +1.5 EUR/bp. Each gap is below its individual allowance of 2.0015. Aggregated reported sensitivity is zero and checked sensitivity is +4.5. The portfolio gap of 4.5 exceeds its allowance of 2.0045.

This motivates layered validation where the use case requires it. Trade and portfolio parameters need not be identical, but each policy and its scope must be defined before inspecting the current failures.

A portfolio-only diagnostic can be legitimate. What is not legitimate is presenting it as certification of reusable trade-level risk.

## Preserve conclusions in the API

An API returning only portfolio_pass loses important evidence. Retain the aggregate decision, failed trade identities, and final policy status separately.

The compact Python-style example assumes numeric validity and state lineage have already been checked. The supplied gate implements an approved tolerance policy.

```python
def validation_summary(rows, expected_ids, gate):
    ids = [r["trade_id"] for r in rows]
    if len(ids) != len(set(ids)) or set(ids) != set(expected_ids):
        return {"status": "INCONCLUSIVE", "reason": "POPULATION"}
    if any(r["check_status"] != "VALID" for r in rows):
        return {"status": "INCONCLUSIVE", "reason": "INVALID_CHECK"}
    gaps = [r["checked"] - r["reported"] for r in rows]
    failures = [r["trade_id"] for r in rows
                if not gate(r["reported"], r["checked"])]
    net_gap = sum(gaps)
    gross_gap = sum(abs(x) for x in gaps)
    net_pass = gate(sum(r["reported"] for r in rows),
                    sum(r["checked"] for r in rows))
    return {"status": "PASS" if net_pass and not failures else "REVIEW",
            "net_pass": net_pass, "failed_trade_ids": failures,
            "net_gap": net_gap, "gross_gap": gross_gap}
```

The final PASS requires both aggregate agreement and no trade-level failures. Invalid checks or population problems are inconclusive, not opportunities to sum whatever rows remain.

In production, result identity also needs the appropriate trade version and calculation context. A trade identifier alone is used here only to keep the example focused.

## Four selective production controls

1. **Frozen population.** Expected and actual unique identities agree. Missing or duplicated evidence cannot validate the original portfolio.
2. **Explicit sign treatment.** Calculate the net from signed gaps and the gross from absolute gaps. Avoid ambiguous fields all called error.
3. **Failure propagation.** Aggregation retains trade status and reasons. Better net agreement does not clear a trade-level breach.
4. **Declared granularity.** Record whether acceptance requires trade, portfolio, or both levels, and preserve that scope in displays and exports.

A small dashboard can show net gap, gross gap, failing-trade count, and drill-down. “Net check passed; two trades under review” is more informative than one unexplained red or green badge.

Sort investigation by absolute gap if useful, but showing only the largest ten failures must not imply that other failures passed.

Regression tests should include both counterexamples: net pass with trade failures, and trade passes with a net failure. Row order should not affect the decision. Duplicating A should produce a population error rather than a newly plausible portfolio.

Do not remove problematic trades to improve validation. An approved exclusion creates a different declared scope; it does not certify the original scope.

## Requirements behind “the total is enough”

Clarify whether consumers truly use only the fixed total. Can users inspect trades, change quantities, remove a hedge, or calculate individual hedge sizes? A one-off aggregate reconciliation and reusable risk publication need not share acceptance criteria.

Ask whether failed trade validation blocks all output or permits a clearly degraded aggregate reference. Define who can approve exceptions and their scope and expiry. The developer should not infer permission from a zero net discrepancy.

A concise desk response is: “The portfolio slopes agree because A's +20 discrepancy offsets B's −20. Both trades breach their own tolerance. I can display the total with net agreement and trade-review status separated, but it is not certified for trade-level use.”

Similar opposite errors are an investigation clue, not proof of a common cause. One may involve stale risk and another independent numerical error. After repair, rerun the original layered checks rather than merely confirming that the net remains zero.

## Key takeaways

Aggregate agreement and component agreement are distinct claims. Keep signed and absolute discrepancies, preserve the expected population, and carry validation scope with the data. A cancellation is not a repair.

All figures and designs are synthetic and generic. This educational engineering article contains no employer or client information and is not investment advice.
