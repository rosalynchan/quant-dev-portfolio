# Restated Closes Need Linked Openings: Avoid Recognizing a Correction Twice

## Abstract

A historical closing valuation can be corrected while the following day's opening baseline remains stale. Each daily PnL calculation may be arithmetically valid, yet their sum contains the same correction twice. This article explains opening-baseline restatement through a two-day reconciliation, shows how report dependencies should be represented, and separates daily allocation changes from new market losses.

## The desk question

Yesterday's reported closing economic value has been revised upward by EUR 100. Today's report still uses yesterday's old close as its opening baseline. The trader sees a gain in the revised historical report and the same catch-up effect in today's PnL.

This is not a pricing-model failure. It is an inconsistent intermediate state between two reports.

The previous lesson distinguished late settlement evidence from new trading income. Today we handle the nonzero revision case: once a historical close changes, the next opening and any dependent result need an explicit treatment. The primary concept is opening-baseline restatement. The related concept is telescoping reconciliation across daily PnL.

## Set a deliberately narrow boundary

Use a fixed-scope, single-currency economic value that includes remaining trade value, receivables, and cash without duplication. There are no external contributions or withdrawals, new trades, or other independent activities during the two-day illustration. Ignore financing and similar additional effects.

Let $A$ be the initial value, $B$ the first day's close, and $E$ the second day's close. Daily results are differences in the same complete economic-value measure:

$$
(B-A)+(E-B)=E-A
$$

The intermediate value cancels. This elementary identity is a powerful production contract: the close used in the first report must be the same economic baseline used to open the second.

If a real implementation measures trade PV rather than complete economic value, it needs the appropriate cash-inclusive bridge. Do not force this simplified identity onto a scope with omitted cash or external activity.

## What changes after a revision?

Suppose the old first-day close is $B_0$ and its corrected value is $B_1$. If historical day D now uses the correction but day D+1 still opens from the old value, the combined result becomes:

$$
(B_1-A)+(E-B_0)=(E-A)+(B_1-B_0)
$$

The extra amount is exactly the historical correction. A negative correction produces the opposite signed error; this is not only an overstatement problem.

This lesson chooses a restated-history view: replace D's result and recompute D+1 from the revised opening. Another authorized policy may freeze published history and show a prior-period adjustment today. That requires a separately specified contract. Combining the revised historical result with the old-baseline catch-up is not a consistent choice.

Nor should a developer assume that today's close remains unaffected. A correction to a surviving trade or receivable may change today's valuation too. Here, $E$ is supplied as already correct and compatible so that we can isolate the opening-baseline effect.

## Worked numerical example

Start with economic value EUR 101,100. The original D close is EUR 101,250. A correction raises it to EUR 101,350. The correct D+1 close is EUR 101,500.

| View | D PnL | D+1 PnL | Two-day total |
| --- | ---: | ---: | ---: |
| Original baseline allocation | 150 | 250 | 400 |
| Revised D, stale next opening | 250 | 250 | 500 |
| Consistently revised baseline | 250 | 150 | 400 |

The first row illustrates the former allocation; it does not endorse the superseded valuation as currently correct.

The endpoint change is EUR 400. The mixed-version result is EUR 500 because it includes the EUR 100 correction twice.

After consistent restatement, yesterday increases by EUR 100 and today decreases by EUR 100. Today's lower reported result is not, by itself, a new market loss. It is a redistribution of the same endpoint result between daily periods.

Risk-based explains must use the corresponding corrected baseline as well. Otherwise a revised total can be compared against an explain still anchored to the superseded state.

## A compact dependency contract

Store the report or valuation-state identity supplying the opening, not just its amount. This lets a revision identify affected dependants instead of relying on unrelated caches to refresh together.

```python
from decimal import Decimal

def linked_pnl(start, revised_close, next_open, end,
               *, close_id, opening_source_id):
    if close_id != opening_source_id or revised_close != next_open:
        raise ValueError("Opening baseline is not linked to revised close")
    day_d = revised_close - start
    day_next = end - next_open
    if day_d + day_next != end - start:
        raise ValueError("Two-day PnL does not reconcile")
    return {"day_d": day_d, "day_next": day_next,
            "two_day_total": day_d + day_next}

result = linked_pnl(
    Decimal("101100"), Decimal("101350"), Decimal("101350"),
    Decimal("101500"), close_id="D-r2", opening_source_id="D-r2",
)
```

The function demonstrates the selected restated-history policy. It does not approve revisions or publish reports. Production validation also needs matching currency, trade scope, time boundaries, and agreed numerical tolerances.

Matching amounts are insufficient: two states can happen to share a value while differing in source version or economic coverage. Conversely, systems with separate identifiers need a validated mapping to the same approved state rather than a naive string comparison.

## Four focused controls

1. Track dependency identity. Every next-day opening identifies the prior closing state it uses, with enough provenance to reproduce the result.
2. Analyze the impact. Mark dependent reports for recalculation and assess whether the current closing valuation is affected too.
3. Publish a consistent report set. Do not label a mixed pair of revised D and stale D+1 as the confirmed current aggregate.
4. Reconcile to endpoints. Within the stated no-other-activity boundary, the daily sum must equal the final value minus the initial value.

A useful dashboard exposes the opening-source revision and the mismatch reason. “D+1 revision 1 still references D revision 1; D revision 2 is required” is more actionable than an unexplained PnL break.

Tests should reject the mixed pair, cover negative corrections, and detect equal amounts with incompatible source versions. A successful case produces EUR 250, EUR 150, and EUR 400. Test the report pair, not only each subtraction in isolation.

## Why latest is not a stable input

A calculation that reads the latest prior close at one stage and rereads it during aggregation can cross a revision boundary mid-run. Pin an input-version set for each report run. A recalculation creates another identifiable result rather than changing inputs halfway through execution.

Retain the original next-day report with its original opening dependency. The replacement report references the corrected state. This explains why users previously saw EUR 250 and now see EUR 150 without suggesting that numbers changed randomly.

Avoid adding an adjustment on top of a fully recomputed replacement result. The corrected opening has already incorporated the baseline change.

## Requirement discovery and takeaways

Ask whether the user wants restated history or frozen published history, whether today's close is affected, and whether another downstream process already posts a prior-period adjustment. Clarify the approved publication set and who authorizes replacement.

A useful desk response is: “Today's opening now references the revised prior close. The EUR 100 belongs in yesterday's result rather than being recognized again today. In this controlled example, the two-day total remains EUR 400.”

The core lesson is continuity: accurate valuations need compatible boundaries between reports. Preserve dependency provenance, recompute the affected scope, and reconcile the chain to its endpoints.

All examples are synthetic and educational, with no confidential employer or client information, proprietary architecture, or investment advice.
