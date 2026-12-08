# A Completion Message Is Not Proof of a Complete Rates Publication

## Abstract

A downstream Rates calculation can receive a completion notification and read the expected number of rows while still missing the required hedge. Publication readiness requires evidence about identities, versions, scope, and consumer visibility—not merely elapsed time or counts. This article develops manifest-based reconciliation and a compact check that separates missing, unexpected, duplicate, and incompatible results.

## The desk question

A scenario batch reports completed. The consumer reads three rows, matching the expected row count, and prepares to use the portfolio PnL.

The rows are A, B, and X. The required set is A, B, and C. The missing C is the hedge.

The arithmetic can run successfully and still calculate the wrong portfolio. Today's primary concept is publication-completeness evidence. The related technique is manifest-based set reconciliation.

Yesterday's lesson distinguished a delivery forecast from actual readiness. Today we specify what evidence can support the publication part of readiness.

## Three different completion claims

Producer completion describes a producer's stage. Publication acknowledgement describes a receiver's response to a request. Consumer-visible completeness means that the required artifact is readable through the interface the downstream process will use.

These are different facts. A shared success label cannot make them equivalent.

Define a manifest before checking results. It specifies the expected result identities for a particular batch revision and scope. In this lesson each identity is a trade ID and trade version because scenario and market are fixed. A real multi-scenario or bucketed output needs those dimensions in its key too.

Let $E$ be expected keys and $O$ observed unique keys. At minimum:

$$
E=O,\qquad |\mathrm{rows}|=|O|
$$

Set equality detects missing and unexpected identities. Comparing row count with unique-key count detects duplicates that a set alone would hide.

Neither condition proves valuation accuracy. Rows must also match the intended market, scenario, currency, base, model scope, and validity requirements.

## Worked example

Expected batch R2 on market M0 contains A-v2, B-v1, and C-v3. For illustration, their correct scenario PnLs are negative EUR 60,000, negative EUR 40,000, and positive EUR 97,500.

The consumer instead sees:

| Identity | Expected? | Observed scenario PnL, EUR |
| --- | --- | ---: |
| A-v2 | Yes | -60,000 |
| B-v1 | Yes | -40,000 |
| X-v1 | No | 500 |

Both expected and observed row counts are three. Yet C-v3 is missing and X-v1 is unexpected. Summing observed rows gives negative EUR 99,500 rather than the correct negative EUR 2,500.

The known correct hedge value is a teaching assumption, not permission to fill production gaps. A real missing result needs valid publication or an explicitly permitted alternative view.

Another three-row response, A-v2, B-v1, B-v1, contains a duplicate and still lacks C. A response with A-v1 instead of A-v2 has the right trade ID but the wrong economics version.

Even matching all keys is insufficient if C uses market M1 rather than the requested M0. The failure categories are missing, unexpected, duplicate, and incompatible scope.

## A compact consumer-side check

Verify the artifact read through the actual downstream interface rather than only a producer's in-memory success list.

```python
def verify_publication(expected, rows, *, batch, market, committed):
    keys = [(r["trade_id"], r["trade_version"]) for r in rows]
    seen = set(keys)
    bad_scope = any(r["batch"] != batch or r["market"] != market
                    for r in rows)
    missing, extra = set(expected) - seen, seen - set(expected)
    duplicate = len(keys) != len(seen)
    valid = all(r["valid"] for r in rows)
    ready = (committed and not bad_scope and not duplicate
             and not missing and not extra and valid)
    return {"ready": ready, "missing": sorted(missing),
            "unexpected": sorted(extra), "duplicate": duplicate,
            "scope_mismatch": bad_scope}

expected = {("A", 2), ("B", 1), ("C", 3)}
rows = [
    dict(trade_id=t, trade_version=v, batch="R2", market="M0", valid=True)
    for t, v in [("A", 2), ("B", 1), ("X", 1)]
]
check = verify_publication(
    expected, rows, batch="R2", market="M0", committed=True,
)
```

Rows must represent a complete read of the selected view, including every page. The committed flag must be supported by a trusted protocol and bound to this batch and manifest, not supplied as an arbitrary bypass.

Production checks additionally validate finite values, scenario, currency, model configuration, and base definitions. The function highlights identities and publication scope; it does not price trades or prove storage consistency.

## What committed must mean

A committed manifest should identify a complete artifact under the publication protocol, not merely be a done marker written before all data becomes visible.

An immutable batch artifact is one way to let verification and subsequent use reference the same version. A consistent read protocol is another design concern. If rows can change after a successful check, that check may no longer support the consumer's later action.

This lesson does not prescribe a particular database. It requires the storage and publication contract to make the evidence meaningful.

Readiness here means complete publication in the agreed consumer view. It does not automatically prove that a trader's browser has rendered the result or that business approval is complete.

## Four focused controls

1. Freeze the expected manifest independently of arriving results.
2. Read a consistent batch version or snapshot; do not combine one page from R1 with another from R2.
3. Use bounded rechecks for visibility delays. On timeout, report concrete missing items rather than treating a fixed sleep as proof.
4. Retain evidence identity: manifest, read version, verification outcome, and observation time.

Downstream use should remain pinned to the verified artifact instead of immediately performing an unqualified latest query.

A useful dashboard shows missing keys, unexpected keys, duplicates, scope mismatches, and last observation time. A generic published percentage cannot tell support which result needs repair.

## Failure modes worth testing

Test the wrong three-row set, duplicates, old trade versions, wrong markets, and a matching set without commit evidence. A successful test should also establish that subsequent consumption references the verified version.

Do not replace identity reconciliation with aggregate amount checks. An unexpected trade may coincidentally have the same PnL as the missing hedge while having different risk attribution.

Distinguish an authorized empty portfolio manifest from an empty list caused by a failed manifest query. Both expected and observed being empty is not enough unless empty scope is explicitly valid.

Permission filters, replication delays, pagination errors, or query conditions can make producer and consumer views differ. Checking whichever interface most easily returns all rows is not necessarily checking the user's delivery boundary.

## Requirement discovery and takeaways

Ask where the expected universe comes from, what completed refers to, which interface must expose the data, and whether artifacts remain immutable after publication.

A useful response is: “The consumer has A, B, and X, but the committed manifest requires A, B, and C. We know publication coverage is wrong; we must locate C before deciding whether to reprice or republish.”

Notifications prompt verification. Manifests define required scope. Consumer reads establish visible artifacts. Keeping these roles distinct turns readiness into a testable contract rather than a reassuring log message.

All examples are synthetic and educational, with no confidential employer or client information, proprietary architecture, or investment advice.
