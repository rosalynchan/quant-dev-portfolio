# Unsettled Coupons: Preserve the Receivable Before Finalizing PnL

## Abstract

Removing a due coupon from a swap's remaining cashflows does not establish that payment has settled. A complete valuation boundary must retain an unsettled receivable until credible settlement evidence supports its transfer into cash. This article separates economic completeness from operational finality, illustrates the transfer numerically, and develops a compact contract for reporting value and publication status independently.

## When a balanced report is not ready

A Rates trader asks whether a payment-day PnL report can be finalized. The numbers reconcile, but the cash source has not confirmed receipt of a EUR 100,000 coupon. The report balances only because an outstanding receivable has been retained.

The correct developer response is neither to manufacture cash nor to hide the entire valuation. It is to explain what is known: economic value is represented under an explicit receivable valuation assumption, while settlement evidence or exception approval remains incomplete.

The previous lesson added signed contractual cash to changes in remaining trade PV. Today we examine the intermediate state: a coupon has left the pricer's included schedule but has not yet become confirmed cash. The primary concept is preserving the unsettled receivable. The related concept is a policy-driven finality gate.

## Separate valuation coverage from settlement status

A scheduled payment, a due receivable, and settled cash represent different facts. A payment schedule describes a contractual expectation. A receivable represents an outstanding economic claim. Settled cash requires an authoritative settlement record under the chosen reporting policy.

A pricer may exclude payment-date cashflows according to its inclusion policy. That exclusion is not a settlement confirmation. If the coupon is removed from trade PV, its outstanding value needs a separate receivable bucket within the economic boundary.

Conversely, if trade PV still contains the coupon, adding a separate receivable duplicates its value. The implementation must know valuation coverage before aggregating buckets.

For this lesson, use a single-currency swap with a known coupon amount. Exclude amendments, new trades, collateral, financing, compensation, and reporting-currency conversion. Assume a short delay and value the receivable at face amount solely to isolate the state transition. Real overdue claims can require discounting, credit, dispute, or other valuation treatment; a developer should obtain that treatment from the responsible valuation policy rather than create a balancing adjustment.

## A three-bucket boundary

Let $F$ be remaining trade value excluding this coupon, $R$ the separately valued outstanding receivable, and $C$ cumulative confirmed cash received within the observation interval.

$$
W=F+R+C
$$

With no other external activity, the economic PnL over two snapshots is the change in $W$. This boundary is a desk valuation illustration, not a financial-accounting recognition rule. It must not be layered onto an existing wealth measure that already includes the same cash.

At settlement, the receivable disappears and cash replaces it. If no other value changes, total economic value is unchanged. What changes is the asset's location and the evidence supporting its state.

## Worked example

Suppose the other swap cashflows are worth EUR 1,100 and a due coupon is EUR 100,000.

| Snapshot | Remaining trade value | Receivable | Confirmed cash | Total |
| --- | ---: | ---: | ---: | ---: |
| Due and outstanding | 1,100 | 100,000 | 0 | 101,100 |
| Settlement confirmed | 1,100 | 0 | 100,000 | 101,100 |

The pure settlement transition produces zero PnL. If remaining trade value instead rises to EUR 1,350, total value becomes EUR 101,350 and the interval result is positive EUR 250. Further attribution is needed before calling that residual pure market PnL.

Two obvious mistakes are deleting the receivable before cash exists, creating a false EUR 100,000 loss, and keeping the receivable after adding cash, creating a false EUR 100,000 gain.

A less obvious mistake leaves the total unchanged: delete the receivable and populate confirmed cash with the scheduled amount. Arithmetic reconciles, but the meaning of confirmed cash has been falsified. This is why a zero numerical residual cannot establish operational completeness.

## Finality is a policy, not an arithmetic identity

A provisional result can be economically useful when its assumptions and unresolved items are visible. Finalization requires the evidence and approvals specified by the desk's reporting policy.

Some workflows allow an approved outstanding receivable in a final report. Others require a particular settlement exception to be resolved first. It is therefore wrong to hard-code either “all cash must settle” or “all residuals must be zero” as the universal finality condition.

Final also does not mean immutable forever. Later corrections can require a controlled revision. Today's lesson stops at the decision to publish a status, rather than designing a full revision workflow.

## Compact Python design

Return economic value and report status as separate outputs. Treat valuation coverage and evidence checks as upstream facts, not optional user bypasses.

```python
from decimal import Decimal

def coupon_view(future_pv, receivable_pv, cash, *, included_in_trade,
                evidence_ok, unresolved_break):
    if included_in_trade and receivable_pv != 0:
        raise ValueError("Coupon counted in two valuation buckets")
    wealth = future_pv + receivable_pv + cash
    return {
        "economic_value": wealth,
        "pnl_status": "FINAL" if evidence_ok and not unresolved_break
                      else "PROVISIONAL",
    }

view = coupon_view(
    Decimal("1100"), Decimal("100000"), Decimal("0"),
    included_in_trade=False, evidence_ok=True, unresolved_break=True,
)
```

Here, evidence completeness does not mean that cash has necessarily settled. It means the required source information and cutoffs are available. An unresolved exception can still block final status even when the source explicitly confirms that the receivable remains outstanding.

The example returns economic value EUR 101,100 and a provisional status. It does not authenticate a bank receipt, price an overdue claim, or implement settlement processing. Currency, trade version, finite amounts, and coupon ownership must already have been validated.

In production, inclusion metadata and coupon identity should determine whether a receivable duplicates trade PV. A caller should not guess the flag.

## Four focused production controls

1. Enforce unique representation. The same coupon cannot be counted in trade PV, a standalone receivable, and confirmed cash simultaneously.
2. Preserve unknown states. A missing source is not proof of nonpayment; distinguish unknown from explicitly outstanding.
3. Gate status on evidence and approvals. A balanced total cannot substitute for the required exception treatment.
4. Publish consistent transitions. Use a coherent snapshot or complete publication version so readers do not see the receivable deletion without the associated cash update.

Show the receivable status, evidence cutoff, and specific finalization blocker beside the value. An alert about a deleted receivable with no matching cash evidence is more actionable than a generic large-PV-change alarm.

Tests should cover retained outstanding value, successful transfer into cash, duplicated valuation buckets, and balanced numbers with missing evidence. That last case should remain provisional.

## Requirement discovery and takeaways

Ask the trader which source confirms settlement, whether the pricer includes today's coupon, how outstanding claims are valued, and whether an approved exception permits finalization.

A useful response is: “The value reconciles because we retained the receivable. Settlement is unconfirmed, so the report remains provisional until the required exception is resolved or approved.”

Preserve value without inventing cash. Separate arithmetic completeness from evidence completeness. Make finality an explicit reporting contract rather than a color inferred from a zero residual.

All examples are synthetic and educational, with no confidential employer or client information, proprietary architecture, or investment advice.
