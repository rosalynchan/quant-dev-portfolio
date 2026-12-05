# Portfolio Coverage: A Completed Subtotal Is Not a Complete Rates Result

## Abstract

A portfolio scenario can be 99% complete by trade count while missing half its gross first-order exposure. Counting successful tasks is useful for operations, but it does not establish economic completeness. This article separates completed full-revaluation subtotals, mixed-method indicative estimates, and complete portfolio results, using a missing hedge to illustrate why absent output must never silently become zero.

## The desk question

A Rates scenario service expects 100 trades. Full revaluation succeeds for 99. The dashboard shows a negative EUR 100,000 total and a green 99% completion indicator.

The remaining trade is a large hedge. Its approved approximate scenario result is positive EUR 98,000 while full revaluation is pending.

The trader asks whether the book is really down EUR 100,000. The honest answer is that this is the full-revaluation subtotal for the completed set, not yet the complete book result.

Yesterday's lesson separated method replacement from market change for one result. Today's primary concept is portfolio calculation coverage. The related diagnostic is gross risk-weighted coverage, used to expose concentration hidden by trade counts.

## Start with an expected universe

Define the expected trade-version set before counting results. A denominator built from rows that happened to arrive will report 100% even when an entire partition is absent.

Use a fixed portfolio manifest, market snapshot, scenario, currency, and compatible base definition. Select at most one applicable result for each expected trade version.

For this lesson, trades are independently valued and scenario PnLs are additive. Exclude portfolio-level netting adjustments, collateral interactions, and reporting-currency conversion. Those features can invalidate a simple sum of standalone trade results.

Let $U$ be the expected universe and $F$ the subset with valid full results:

$$
P_{full\ subtotal}=\sum_{i\in F}P_i
$$

Unless $F=U$, this subtotal does not establish the full-revaluation portfolio result. A missing trade has unknown scenario PnL, not zero scenario PnL.

## Worked example: the missing hedge

The 99 completed trades have combined full-revaluation scenario PnL of negative EUR 100,000. Their frozen opening signed PV01s sum to negative EUR 5,000 per basis point.

The pending hedge has opening signed PV01 positive EUR 4,900 per basis point and a compatible, policy-permitted approximate scenario result of positive EUR 98,000.

Assume, for this synthetic example, that the sum of absolute opening trade sensitivities for the completed group is EUR 5,000 per basis point. The hedge contributes another EUR 4,900.

| View | Scenario PnL, EUR | Meaning |
| --- | ---: | --- |
| Completed full subtotal | -100,000 | 99 completed trades only |
| Mixed indicative estimate | -2,000 | Full subtotal plus approximate hedge |
| Complete full result | Unknown | Hedge full revaluation still pending |

The negative EUR 2,000 mixed estimate is not confirmed full coverage. It is a separately labeled provisional calculation. If the hedge has no permitted approximation, do not manufacture that estimate.

Later, suppose compatible full revaluation for the hedge returns positive EUR 97,500. The complete full result becomes negative EUR 2,500. The full hedge replaces its positive EUR 98,000 approximation; it is not added alongside it.

At the same fixed inputs, the mixed-to-full method replacement changes the aggregate by negative EUR 500. It does not represent a new market loss.

## Count coverage versus risk-weighted coverage

Count coverage is 99 out of 100, or 99%. Now use frozen opening weights $w_i=|S_i|$, where $S_i$ is each trade's signed PV01 in the same factor coordinate and currency:

$$
C_{risk}=\frac{\sum_{i\in F}w_i}{\sum_{i\in U}w_i}
=\frac{5000}{5000+4900}\approx50.5\%
$$

This reveals that the missing 1% of trades represents nearly half the gross first-order weight.

Do not use the absolute net sensitivity as denominator. Here the signed portfolio net is negative EUR 100 per basis point, because the hedge offsets the other trades. Netting would make a coverage ratio unstable or economically misleading.

Compute absolute weights at the agreed trade or risk-unit granularity before summing. Taking an absolute value after aggregating a group can hide internal offsets.

Risk-weighted coverage is a diagnostic, not an error bound. PV01 can miss curvature, basis, and other important exposures. Fifty percent risk coverage does not mean fifty percent accuracy, and 100% PV01-weight coverage does not guarantee every required result exists.

## Compact Python connection

The aggregator should return coverage and result type, not just a number.

```python
from decimal import Decimal

def portfolio_view(expected, full, approx):
    universe = set(expected)
    if not universe or (set(full) | set(approx)) - universe:
        raise ValueError("Invalid expected universe or unexpected trade")
    missing_full = universe - set(full)
    selected = {i: full[i] if i in full else approx[i]
                for i in universe if i in full or i in approx}
    gross = sum((abs(v) for v in expected.values()), Decimal("0"))
    covered = sum((abs(expected[i]) for i in full), Decimal("0"))
    return {
        "full_subtotal": sum(full.values(), Decimal("0")),
        "full_count_coverage": len(full) / len(universe),
        "full_risk_coverage": covered / gross if gross else None,
        "mixed_indicative": sum(selected.values(), Decimal("0"))
                            if set(selected) == universe else None,
        "full_portfolio": sum(full.values(), Decimal("0"))
                          if not missing_full else None,
        "missing_full": sorted(missing_full),
    }
```

The expected mapping contains frozen opening signed sensitivities; the result mappings contain scenario PnLs. Upstream selection must validate trade versions, snapshot, scenario, base, units, finite values, and approximation eligibility. These are not arbitrary dictionaries supplied by an untrusted caller.

The full result takes precedence over approximation for the same trade. A zero gross-weight denominator returns unavailable risk coverage, not a fabricated percentage.

## Four production controls

1. Freeze the expected universe and weights. Do not let arriving output define the denominator.
2. Preserve mutually exclusive result categories. Full, approximate, and absent results must not collapse into one success flag.
3. Enforce compatible inputs and one result per expected trade version. Duplicate retries must not inflate totals.
4. Gate publication by explicit policy. A completed subtotal or mixed estimate must not silently acquire a complete-full label.

Show missing identities and their gross weights beside coverage. A single pending hedge may deserve attention before dozens of small completed trades.

Tests should include the missing-hedge example, unexpected identities, duplicate upstream messages, missing approximations, zero gross weights, and replacement by a completed full result.

## Requirement discovery and takeaways

When the trader asks for a portfolio total, ask whether mixed methods are permitted, which universe is expected, and whether the output is for indicative monitoring or a full-revaluation requirement. Clarify who approves any exception; a generic 99% threshold is not enough.

A useful response is: “The full subtotal is negative EUR 100,000. With the permitted hedge approximation, the indicative book estimate is negative EUR 2,000. Full coverage remains pending.”

Coverage is about what a result represents. Publish the number with its universe, method composition, and missing scope. Never allow a successful sum to conceal an incomplete portfolio.

All examples are synthetic and educational, with no confidential employer or client information, proprietary architecture, or investment advice.
