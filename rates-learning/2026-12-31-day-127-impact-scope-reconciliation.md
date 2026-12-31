# Reconciling the Impact Scope of a Rates Explain Incident

## Abstract

Finding one mismatched market shock does not establish the impact across a Rates book. A defensible scope assessment starts from an explicit observation manifest, distinguishes confirmed numerical gaps from missing evidence, and preserves consumption-identity exceptions separately. This article uses five synthetic swap observations to show why zero net explain impact can coexist with material row-level discrepancies and unresolved coverage. The figures are diagnostic, not trading losses, investment advice, or a book-wide error bound.

## The desk question after the first finding

“Which other records are affected, and what is the total impact?”

A successful replay of one observation answers neither question completely. Shared code versions or consumer paths can identify a candidate population, but membership is not proof of numerical impact.

The developer's task is to turn a plausible search boundary into a reconciled evidence assessment. That means accounting for every expected observation, including records for which replay cannot yet succeed.

We consider frozen-time market-only EUR swap explanations. The target revaluation is held fixed within each replay. A change in the explanation is offset by a change in residual; it does not create or recover trading PnL.

## Candidate scope versus confirmed impact

A candidate population may be defined by an implicated selector version, run window, and consumption path. Document why these conditions are relevant. They identify observations worth checking, not observations already proven wrong.

For this exercise, numerical impact means a reported explanation differs from manifest-based replay by more than a pre-agreed monetary tolerance. Record consumption-identity mismatches separately: a wrong shock identity can produce zero numerical difference when sensitivity is zero.

Use three mutually exclusive numerical states:

- CONFIRMED_GAP: replay demonstrates a gap beyond tolerance.
- NO_GAP_DEMONSTRATED: the specified check finds no gap beyond tolerance.
- UNKNOWN: evidence is insufficient or replay fails.

The second state is deliberately narrower than “unaffected.” It does not certify the entire trade, valuation, or risk calculation.

## Define amount direction and coverage

Let the explain gap be reported minus replayed:

$$
g_i=E_i^{reported}-E_i^{replay},\qquad
G_{net}=\sum_{i\in C}g_i,\qquad
G_{abs}=\sum_{i\in C}|g_i|.
$$

The set $C$ contains confirmed numerical gaps. A proposed explanation correction has the opposite sign, while the residual gap is also opposite for a fixed target.

Net gap reveals cancellation. Absolute gap sum reveals the size of confirmed row discrepancies without cancellation. Neither statistic bounds unknown records or represents a loss estimate.

A missing amount is not zero. Naming a confirmed-only sum total_book_impact silently overstates coverage even when the displayed number happens to be unchanged.

## Worked example: five observations

A frozen manifest expects five observations, each with a 2 bp shock. Saved DV01 values for A, B, and C are -1,000, +500, and -200 EUR/bp. Their consumed shocks are 1.9, 1.8, and 2 bp. D has zero DV01 and consumes 1.9 bp. E lacks sufficient consumption and risk evidence.

Use an illustrative tolerance of 0.01 EUR, with values at or below the boundary treated as no gap demonstrated.

| Observation | Reported explain, EUR | Manifest replay, EUR | Gap, EUR | Numerical state |
|---|---:|---:|---:|---|
| A | -1,900 | -2,000 | +100 | Confirmed gap |
| B | +900 | +1,000 | -100 | Confirmed gap |
| C | -400 | -400 | 0 | No gap demonstrated |
| D | 0 | 0 | 0 | No gap demonstrated |
| E | Insufficient evidence | Unavailable | Unknown | Unknown |

A and B net to zero, but their absolute gap sum is 200 EUR. Both row discrepancies still require attention. If corrections are authorized, explanation changes would be -100 for A and +100 for B; this assessment does not publish those corrections.

Four of five observations have determinate numerical outcomes: two confirmed gaps and two with no gap demonstrated. One remains unknown.

A, B, and D have known consumption-identity mismatches. D's zero numerical gap must not erase its identity exception.

A precise desk statement is: “Within the frozen five-observation candidate scope, four were replayed. Two confirmed explain gaps net to zero with 200 EUR of absolute gaps; one observation remains unknown. These are confirmed-only amounts, not a book-wide total or bound.”

## Engineering the scope wrapper

Iterate the expected manifest rather than successful replay results. Otherwise an inner join can remove missing observations before classification.

The following Python-style core assumes upstream validation of unique identities, finite amounts, compatible currency, and finite tolerance.


```python
def reconcile_scope(expected_ids, replay_by_id, tolerance_eur):
    assert tolerance_eur >= 0
    states, gaps = {}, []
    for key in expected_ids:
        r = replay_by_id.get(key)
        if r is None or not r.evidence_complete or not r.replay_succeeded:
            states[key] = "UNKNOWN"
            continue
        gap = r.reported_explain_eur - r.replayed_explain_eur
        states[key] = ("CONFIRMED_GAP" if abs(gap) > tolerance_eur
                       else "NO_GAP_DEMONSTRATED")
        if states[key] == "CONFIRMED_GAP":
            gaps.append(gap)
    return {
        "states": states,
        "confirmed_only_net_gap_eur": sum(gaps),
        "confirmed_only_abs_gap_eur": sum(abs(x) for x in gaps),
        "unknown_count": sum(v == "UNKNOWN" for v in states.values()),
    }
```

Non-finite values must not fall through a comparison into a clean state. Unexpected results outside the manifest should be reported separately, not silently expand the denominator. Consumption mismatch remains an independent field.

Attach population identity, scope-query version, and evidence cutoff to the assessment. Preserve these qualifiers in exports, not just on the webpage.

## Four focused controls

1. The three numerical-state counts must reconcile to the expected population count.
2. Missing evidence remains unknown rather than being imputed as zero.
3. Net and absolute confirmed-gap amounts are reported separately.
4. Scope and evidence versions remain traceable through reruns.

The worked test should produce two confirmed gaps, one unknown, zero net gap, and 200 EUR absolute gap sum. A separate test should confirm that D's identity exception survives its zero amount.

When E becomes replayable, create a new assessment version and retain the previous unknown state with its evidence context. Additional evidence is not new trading PnL.

Completeness inside the candidate manifest is not completeness across the platform. Other paths may call the same logic. Expanding the scope requires supporting code or lineage evidence and a new manifest, not a retroactive claim that the original query covered everything.

## Requirement discovery and communication

Ask whether “affected” means identity mismatch, numerical discrepancy, or an output requiring authorized revision. Clarify the candidate conditions, time-window semantics, evidence sources, currency, and tolerance.

If a trader asks whether zero net impact permits closure, explain the opposing confirmed gaps and remaining unknown. If asked whether 200 EUR is the maximum book loss, explain that it is neither a loss nor an upper bound.

Unknown is an actionable state: obtain evidence or rerun the replay. Whether a restricted use may resume before all unknowns are resolved is a separate authorized decision, not something the classification function grants.

## Key takeaways

Reconcile scope before summarizing amounts. Candidate membership is not confirmed impact, and no gap demonstrated is not universal correctness. Preserve identity exceptions, unknowns, and confirmed-only labels. A single-observation fix does not justify a book-wide repair claim.
