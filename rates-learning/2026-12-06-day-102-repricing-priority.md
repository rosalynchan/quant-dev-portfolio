# Repricing Triage: Prioritize Missing Rates Results Without Pretending to Bound PnL

## Abstract

When portfolio full revaluation is incomplete, task order affects how quickly useful coverage becomes available. A simple risk-per-runtime heuristic can prioritize ordinary ready tasks, but it is not an error bound and must not suppress nonlinear or unknown-risk cases. This article separates ranking, review, and blocked work, using a missing hedge to make the tradeoffs concrete.

## The desk request

A Rates queue contains three missing full results: a large hedge expected to take ten seconds, a small swap expected to take one second, and a zero-delta nonlinear position expected to take twenty seconds.

The trader wants the shortest jobs first to improve completion count. The quant warns that the nonlinear position must not disappear at the bottom of a PV01 ranking.

Both concerns are legitimate because they express different objectives. The developer should make the scheduling goal explicit before optimizing a score.

Yesterday's lesson distinguished trade-count coverage from gross risk-weighted coverage. Today's primary concept is repricing triage. The related distinction is between a prioritization proxy and a bound on missing scenario PnL.

## Choose the objective before the formula

Shortest-first can increase completed task count quickly. Risk-weighted-first can bring important exposures into the completed set sooner. A hard deadline, limited workers, or mandatory review can change the preferred order.

For ordinary ready tasks, consider a deliberately simple heuristic. Let $S_i$ be frozen opening signed PV01 in a common factor coordinate and currency, and $t_i$ the estimated runtime in seconds:

$$
s_i=\frac{|S_i|}{t_i}
$$

The score measures known first-order weight per estimated compute second. It is neither predicted PnL nor the expected error of an approximation.

Absolute sensitivity matters because direction is not importance. A positive hedge and a negative position can both be material. Net portfolio PV01 can obscure the importance of a missing offsetting leg.

The formula is not a universal optimizer. It omits dependencies, parallel resources, uncertain completion times, and other risks. Use it only within a clearly defined ordinary-task lane.

## Worked example

| Task | Opening signed PV01, EUR/bp | Estimated seconds | Classification |
| --- | ---: | ---: | --- |
| H: large hedge | 4,900 | 10 | Ordinary and ready |
| S: small swap | -100 | 1 | Ordinary and ready |
| X: nonlinear position | 0 | 20 | Review required |

H scores 490 and S scores 100, so H precedes S in the ordinary lane. Shortest-first would reverse them.

Assume one worker for this lane and exact runtime estimates solely for illustration. Both orders finish H and S after eleven seconds. At ten seconds, H-first has completed EUR 4,900 per basis point of weight. S-first completed EUR 100 immediately, but H does not finish until second eleven. Do not count an in-progress valuation as partially completed full coverage.

This does not prove H-first is best for every deadline. At a nine-second hard cutoff, H would not finish while S could. The objective and time budget matter.

X is not assigned zero importance. Its review flag removes it from the simple ranking. Policy may reserve capacity or require escalation before ordinary work. The table alone does not determine how that review lane competes for resources.

## Why the score is not a loss bound

A zero first-order sensitivity can coexist with important curvature, volatility, basis, or other exposure. A large shock can also invalidate local risk approximations.

Therefore, completing H first does not establish that the remaining PnL error is bounded by S's PV01 times the shock. PV01 is a local proxy, not a guarantee about omitted valuation behavior.

Unknown sensitivity must remain unknown rather than becoming zero. A task without valid curve or fixing inputs is blocked, not simply low priority. Repeatedly launching it without repairing the dependency wastes capacity.

The defensible statement is: “This order is expected to restore more known first-order weight per compute time among ordinary ready tasks.” It is not: “This order guarantees the smallest portfolio error.”

## Compact Python connection

Return separate classifications rather than squeezing every task into one numeric score.

```python
def rank_missing(rows):
    urgent, normal, blocked = [], [], []
    for r in rows:
        if not r["ready"]:
            blocked.append(r["id"])
            continue
        if r["review_required"] or r["pv01"] is None:
            urgent.append(r["id"])
            continue
        if r["seconds"] <= 0:
            raise ValueError("Runtime estimate must be positive")
        score = abs(r["pv01"]) / r["seconds"]
        normal.append((score, r["id"]))
    normal.sort(key=lambda item: (-item[0], item[1]))
    return {"review_lane": sorted(urgent),
            "ranked_ready": [i for _, i in normal],
            "blocked": sorted(blocked)}

rows = [
    dict(id="H", ready=True, review_required=False, pv01=4900, seconds=10),
    dict(id="S", ready=True, review_required=False, pv01=100, seconds=1),
    dict(id="X", ready=True, review_required=True, pv01=0, seconds=20),
]
queue = rank_missing(rows)
```

The review list is a request for policy-based handling, not an automatic decision about resource precedence. A real scheduler needs explicit capacity allocation, escalation ownership, and deadline rules.

Production validation also needs finite sensitivities and runtimes, common units, and compatible task identities. This function does not launch jobs, approve exceptions, or publish portfolio results.

## Four selective production controls

1. Keep ranking evidence traceable. Record the weight snapshot, runtime-estimate source, and strategy version. A stale runtime is not a reliable delivery promise.
2. Escalate unknown and special risks. Do not overwrite missing sensitivities with zero or let a score defeat a mandatory review flag.
3. Prevent starvation. Waiting-time limits or explicit resource quotas should protect persistently low-scored work.
4. Separate queue position from publication eligibility. A first-ranked pending job still contributes no completed full-revaluation result.

Show the oldest waiting task and concrete blocked reasons, not just jobs completed per second. A high-risk missing result may need a data repair rather than another compute attempt.

Tests should place H before S, send X and unknown-risk tasks to review, keep unready work out of the executable list, reject nonpositive runtime estimates, and preserve deterministic ordering for ties.

## Runtime and partial reporting have semantics

Ten estimated seconds does not mean guaranteed completion in ten seconds. Changing runtime behavior should update the estimate and its explanation. This lesson does not introduce probabilistic scheduling; it simply avoids turning an estimate into a promise.

Separate transient execution failures from missing data. A bounded retry may help a worker failure. Missing market inputs require dependency repair first.

Compatible shared calculations can reduce actual work, but reusing an old market result merely to improve throughput violates the valuation scope.

Completing one hedge leg first can make a partial subtotal look worse. Do not choose jobs based on whether their expected result makes the screen attractive. Prioritize through predeclared objectives, not favorable PnL signs.

## Requirement discovery and takeaways

Ask whether the goal is completed count, early gross coverage, or a specific report before a hard deadline. Clarify special-product handling, review authority, runtime evidence, and maximum waiting time.

A useful desk response is: “The hedge restores more known PV01 weight per expected second. The zero-delta nonlinear position remains in a separate review lane. Neither choice bounds the missing PnL.”

Queue design is part of economic communication. Explain what the score optimizes, what it omits, and why a task is blocked. Keep portfolio completeness rules unchanged while improving the order in which evidence arrives.

All examples are synthetic and educational, with no confidential employer or client information, proprietary architecture, or investment advice.
