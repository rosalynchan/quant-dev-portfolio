# A Better Number Is Not Necessarily Market PnL: Bridge the Method Replacement

## Abstract

When full revaluation replaces a fast Rates scenario estimate, the displayed result can change even with no market movement. If the market also refreshes while calculation runs, the endpoint difference combines two effects. A same-snapshot full result supplies the intermediate evidence needed to distinguish approximation replacement from subsequent market change.

## The desk question

A twenty-basis-point scenario initially shows negative EUR 23,000 using delta-gamma. Full revaluation on the same market later reports negative EUR 22,700. After another market snapshot, the full result is negative EUR 22,820.

The trader sees an improvement of EUR 180 and asks whether it came from the market. Not entirely: the first comparison changes calculation method, while the second changes market inputs.

Yesterday's lesson routed out-of-envelope requests to full revaluation. Today's primary concept is a method-versus-market bridge; the related technique is a same-snapshot counterfactual comparison.

## Define comparable results

Let $A(M_0)$ be the approximate scenario result on snapshot $M_0$, $F(M_0)$ full revaluation on that snapshot, and $F(M_1)$ full revaluation on updated market inputs.

Freeze trade economics, valuation date, fixings, model configuration, scenario definition, currency, and a common base valuation. Only specified market inputs change between the full results. All three numbers are scenario PnLs against that same base, not a mixture of scenario PV, rolling-base PnL, and actual daily trading PnL.

$$
F(M_1)-A(M_0)=[F(M_0)-A(M_0)]+[F(M_1)-F(M_0)]
$$

The first bracket is the method gap: replace approximation while holding market fixed. The second is market-snapshot change under the full method. The identity is exact, but its labels require controlled inputs. A changed trade or fixing in the intermediate run invalidates a pure method interpretation.

## Worked example

| Result | Method | Market | Scenario PnL, EUR |
| --- | --- | --- | ---: |
| A(M0) | Delta-gamma | M0 | -23,000 |
| F(M0) | Full revaluation | M0 | -22,700 |
| F(M1) | Full revaluation | M1 | -22,820 |

The method gap is positive EUR 300. The market-snapshot contribution is negative EUR 120. Together they equal positive EUR 180, the endpoint difference.

Current scenario PnL is negative EUR 22,820. Do not add the EUR 300 again: it explains a replacement already represented in the result, not another cash receipt or trading gain.

If market inputs did not change, the market bracket would be zero. Conversely, offsetting method and market effects could leave the screen unchanged despite both effects occurring. These are synthetic scenario results, not realized gains on a position.

## Why the intermediate calculation matters

With only the approximate old result and full new result, the total change is known but its decomposition generally is not. A response arriving seconds later does not establish unchanged market inputs. A new timestamp does not prove every difference came from market movement.

The necessary counterfactual is: what would full revaluation return if inputs stayed at the original snapshot?

Do not reuse yesterday's EUR 300 approximation error as a universal adjustment. Error varies with trade state, market level, and scenario. The bridge requires actual compatible evidence.

The selected attribution path replaces method first, then market. Updating market under the approximate method first could yield different components because approximation error depends on market state. Endpoint change is unchanged; specify one path rather than mixing conventions.

## Compact Python connection

Retain explicit result identities and the intermediate run. Validate compatibility before subtracting.

```python
from decimal import Decimal

def method_market_bridge(approx_m0, full_m0, full_m1):
    fixed = ("trade_state", "base_id", "scenario", "currency")
    if any(len({r[k] for r in (approx_m0, full_m0, full_m1)}) != 1
           for k in fixed):
        raise ValueError("Incompatible comparison")
    if approx_m0["market_id"] != full_m0["market_id"]:
        raise ValueError("Missing same-market full revaluation")
    method_gap = full_m0["pnl"] - approx_m0["pnl"]
    market_gap = full_m1["pnl"] - full_m0["pnl"]
    return {"method_gap": method_gap, "market_gap": market_gap,
            "replacement_value": full_m1["pnl"]}

common = dict(trade_state="T1", base_id="B0",
              scenario="parallel+20bp", currency="EUR")
a0 = dict(common, market_id="M0", pnl=Decimal("-23000"))
f0 = dict(common, market_id="M0", pnl=Decimal("-22700"))
f1 = dict(common, market_id="M1", pnl=Decimal("-22820"))
result = method_market_bridge(a0, f0, f1)
```

The function reconciles supplied values; it does not run a pricer. Production checks must also enforce expected method identifiers, finite amounts, and the full frozen configuration. Trade state means more than a bare trade ID.

If the service returns scenario PV, convert it using the agreed base before comparing. A business definition that measures every scenario against its own refreshed base needs all three metrics reconstructed consistently under that definition.

## Four selective production controls

1. Validate the intermediate comparison. Approximate and full results at the old snapshot need identical market, base, and scenario scope. Otherwise retain unclassified change.
2. Separate market time from completion time. Later completion can still refer to an older market snapshot.
3. Publish replacement semantics. Full output supersedes the corresponding estimate; method attribution must not become another economic event.
4. Guard asynchronous ordering. Select by target snapshot and request version, not simply the last response to arrive.

A dashboard can show current result negative EUR 22,820; change positive EUR 180; method replacement positive EUR 300; market-snapshot contribution negative EUR 120.

If the intermediate run is missing, display that the total change is known but attribution is incomplete. A valid current full result need not be hidden while explain remains pending. Result availability and attribution completeness are separate states.

## Test explanations, not only endpoints

Test the three-value identity, unchanged market, offsetting contributions, and a late old-snapshot response that must not overwrite the newer full result. Reject mismatched bases.

An endpoint-only test can pass while all EUR 180 is wrongly labeled market PnL. Assert each component and its source identities separately.

Do not broaden the market label when time, fixing publication, or trade amendments also changed. Likewise, replacing a fast approximation within the same pricing configuration is not automatically formal model-change PnL. A model upgrade requires its own controlled comparison.

## Requirement discovery and takeaways

Ask whether the displayed number is scenario PV, scenario PnL, or actual desk PnL; whether the base is fixed or rolling; and whether the latest valid result should appear before attribution completes.

A clear response is: “On the original snapshot, full revaluation improves the estimate by EUR 300. The market refresh then reduces the full result by EUR 120. The EUR 180 display change is not all market movement.”

Preserve intermediate evidence, identify the attribution path, and replace estimates without fictitious gains. The most useful developer question is often not “Why did the number change?” but “Which fixed-input comparison would separate the possible causes?”

All examples are synthetic and educational, with no confidential employer or client information, proprietary architecture, or investment advice.
