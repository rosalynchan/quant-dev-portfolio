# Late Settlement Evidence: Revise the Report, Not the Trading PnL

## Abstract

Settlement evidence can arrive after the report it belongs to has been published. That delay changes what a system knows, not necessarily when the economic event occurred. A Rates PnL service must distinguish report revisions from new trading activity, retain the originally published result, and prevent downstream consumers from adding replacement versions together. This article develops the distinction through an equal-value receivable-to-cash transfer.

## The morning-after question

A provisional report for business day D shows positive EUR 250 PnL and a EUR 100,000 receivable. The next morning, a settlement source confirms that the coupon actually settled before D's reporting cutoff.

A trader asks whether today's PnL should increase by EUR 100,000 because the cash appeared in the feed today. The answer depends on the event's effective time, not the message's arrival time.

If the receivable was already represented at the same value, the new evidence replaces that receivable with cash in a revised D report. It does not create another EUR 100,000 of wealth. The engineering challenge is to improve the report's evidence without inventing a new economic gain.

## Two times, one business event

Business time identifies when a fact applies: here, the settlement occurred before D's cutoff. Knowledge time identifies when the reporting system received and accepted reliable evidence of that fact: here, on D+1.

Neither timestamp should silently substitute for the other. Ingestion time is not a settlement confirmation timestamp, and a contractual payment date is not proof that settlement occurred.

A report for D can therefore have revision 1 and revision 2. The original answers, “What did we publish with the information then available?” The revised report answers, “What is our updated view of D under the reporting policy?”

This lesson uses a single known coupon in one local currency. Hold trade economics, market inputs, valuation methodology, and the opening baseline fixed. Ignore financing, credit, compensation, and other activities. Value the receivable at face amount solely to isolate the evidence update. These are desk valuation assumptions, not accounting recognition rules.

## Reuse the value boundary

Let $F$ be remaining trade value excluding the coupon, $R$ its separately represented receivable value, and $C$ cumulative confirmed cash within the observation interval. For revision $r$:

$$
W_D^{(r)}=F_D^{(r)}+R_D^{(r)}+C_D^{(r)}
$$

With a fixed opening value, the difference between revised and original closing wealth is also the report's PnL revision delta. An equal-value transfer from receivable to cash leaves that delta at zero.

The composition and evidence can still change materially. A zero revision delta does not mean the revision is pointless: it can close a settlement exception and support a status transition under the approved finalization policy.

If the evidence instead establishes settlement on D+1, do not revise D into a settled state. D retains the receivable; D+1 contains the actual transition. If effective time is unreliable, preserve the exception rather than guessing from message arrival.

## Worked example

Opening economic value for D is EUR 101,100. Remaining trade value at D's close is EUR 1,350.

| D report | Remaining value | Receivable | Interval cash | Closing wealth | PnL |
| --- | ---: | ---: | ---: | ---: | ---: |
| Revision 1 | 1,350 | 100,000 | 0 | 101,350 | 250 |
| Revision 2 | 1,350 | 0 | 100,000 | 101,350 | 250 |

The revision delta is zero. The cash column refers to cash effective within D's observation interval, not fresh D+1 income or an arbitrary cash-account balance.

Adding EUR 100,000 to today's trading PnL would recognize value already represented in the receivable. Adding the two EUR 250 report results would also be wrong: they are alternative versions of the same result, not independent activities.

Now change one assumption. Suppose revision 1 valued the receivable at EUR 99,900, while accepted evidence supports EUR 100,000. With other inputs fixed, the revision delta is positive EUR 100. That is a historical-report adjustment, not automatically today's market PnL. The authorized reporting policy determines how it is presented or posted.

## A compact revision calculation

A small comparison function should reject mismatched business dates and opening baselines rather than manufacture an attribution.

```python
from decimal import Decimal

def revision_bridge(old, revised):
    if old["business_date"] != revised["business_date"]:
        raise ValueError("Compare revisions of the same business date")
    if old["opening_value"] != revised["opening_value"]:
        raise ValueError("Opening baseline changed: separate attribution needed")
    old_close = sum(old[k] for k in ("future_pv", "receivable", "cash"))
    new_close = sum(revised[k] for k in ("future_pv", "receivable", "cash"))
    return {
        "revision_delta": new_close - old_close,
        "revised_pnl": new_close - revised["opening_value"],
        "new_trading_pnl_event": False,
    }

old = dict(business_date="D", opening_value=Decimal("101100"),
           future_pv=Decimal("1350"), receivable=Decimal("100000"),
           cash=Decimal("0"))
revised = {**old, "receivable": Decimal("0"), "cash": Decimal("100000")}
result = revision_bridge(old, revised)
```

The flag does not suppress nonzero adjustments. It says that a replacement report is not a new trading-PnL event. A nonzero revision delta still needs an explicit historical-adjustment path.

Production inputs must also match currency, trade scope, valuation conventions, and the controlled set of unchanged inputs. This function neither authenticates settlement evidence nor publishes a report.

## Four production controls

1. Validate effective time. Apply settled status to D only when authoritative evidence places settlement within D's boundary; retain receipt time separately.
2. Preserve immutable revisions. Identify the predecessor, reason, evidence, and superseding version without erasing the original publication.
3. Make retries idempotent. Reprocessing the same evidence and input set must not create another cash receipt or unnecessary revision. Handle corrections through explicit revision relationships.
4. Give consumers replacement semantics. Aggregators select one applicable report revision rather than summing every version. Publish the new version and its visible pointer consistently.

A dashboard should show business date, revision identity, predecessor, amount delta, and the receivable-to-cash reclassification. “Cash received EUR 100,000” alone is dangerously ambiguous.

Tests should include an equal-value update, replay of identical evidence, settlement genuinely effective on D+1, and a changed opening baseline. The last case needs separate attribution; otherwise opening and closing revisions become an unexplained combined delta.

## Requirement discovery

Ask which source supplies settlement-effective time, which report is being superseded, and whether approval makes the revision the official downstream input. Clarify who approves amount changes and whether management reporting displays a separate prior-period adjustment.

Also distinguish two retrieval requests: the result originally published for D and the currently applicable result for D. An unqualified latest endpoint cannot reliably express both intentions.

A useful response to the trader is: “We learned about settlement today, but it was effective before yesterday's cutoff. We will revise yesterday's report and retain the original. In this example, total PnL stays EUR 250.”

## Key takeaways

Late knowledge is not necessarily late economic activity. Preserve the business-time boundary, keep identifiable report versions, and make downstream replacement explicit. A settlement-evidence update can improve operational certainty while leaving economic PnL unchanged.

All examples are synthetic and educational. No confidential employer or client data, proprietary architecture, or investment advice is included.
