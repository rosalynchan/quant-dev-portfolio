# A Ten-Second Calculation Is Not a Ten-Second Rates Delivery

## Abstract

A runtime estimate describes computation, not necessarily a usable Rates report. Queueing, validation, publication, and unresolved dependencies can all separate a successful pricing task from a result the desk can rely on. This article builds a simple deadline budget, separates forecast from readiness, and turns a trader's request for a delivery promise into an evidence-based contract.

## The desk question

A trader has thirty seconds before a meeting. The missing hedge valuation is estimated to take ten seconds, so the trader asks whether the complete scenario report is guaranteed to arrive in time.

The developer knows there are eight seconds of queued work ahead of it, followed by validation and publication. Saying “the calculation takes ten seconds” answers only part of the request.

Yesterday's lesson prioritized missing repricing tasks without pretending to bound PnL. Today's primary concept is deadline-aware delivery. The related distinction is forecast versus observed readiness.

## Define what delivery means

For this lesson, delivery means that the specified full-result set is valid and published where the consumer can read it. It does not automatically include every accounting approval or business sign-off. If approval is required, add it explicitly to the contract and budget.

Freeze the expected trade-version set, market snapshot, scenario, currency, and reporting scope. A faster report on different inputs is not the same delivery.

A simple single-path forecast is:

$$
T_{forecast}=T_{now}+T_{queue}+T_{compute}+T_{validate/publish}+T_{buffer}
$$

Queue time covers waiting for resources. Compute time covers remaining work. Validation and publication cover checks and consumer-visible output. Buffer is an explicit planning allowance, not a mathematical guarantee.

For parallel tasks or complex dependencies, analyze the critical path. Adding every task runtime can overstate elapsed time, while ignoring serial dependencies can understate it.

## Worked example

Use elapsed seconds from the current observation point, with a deadline at second thirty.

| Stage | Planning estimate |
| --- | ---: |
| Queue wait | 8 seconds |
| Remaining computation | 10 seconds |
| Validation and publication | 6 seconds |
| Planning buffer | 4 seconds |
| Forecast total | 28 seconds |

The forecast fits with two seconds of margin. The accurate message is: “Current end-to-end forecast is twenty-eight seconds; the report is not ready yet.”

If queue wait increases to thirteen seconds, the forecast becomes thirty-three seconds. The deadline is now at risk. Update the desk rather than retaining the original ten-second statement until the cutoff.

Suppose computation actually ends at second eighteen but validation detects a market-snapshot mismatch. The report is not ready. Meeting the runtime estimate does not justify bypassing the failed check.

Conversely, if the valid set is published at second twenty-four, observed readiness supersedes an earlier pessimistic forecast. Forecasts guide planning; they do not override facts.

## Forecast and readiness are different outputs

A forecast before the deadline is not evidence that work has completed. A forecast beyond the deadline is not proof that valuations are wrong. These states answer different questions.

A missing curve dependency may make a precise completion forecast unavailable. Report the blocker and a next-update time instead of manufacturing an ETA.

Likewise, a permitted mixed-method indicative view is a different product from a complete full-revaluation report. It can be offered under an explicit policy, but silently substituting it does not fulfill a full-only requirement.

## Compact Python connection

The following contract separates deadline risk from actual result readiness. Times use the same elapsed reference for the example.

```python
def delivery_view(*, now_s, deadline_s, queue_s, compute_s,
                  validate_publish_s, buffer_s, blocked,
                  full_set_valid, published):
    estimates = (queue_s, compute_s, validate_publish_s, buffer_s)
    if any(x < 0 for x in estimates):
        raise ValueError("Time estimates must be nonnegative")
    eta_s = None if blocked else now_s + sum(estimates)
    return {
        "forecast_finish_s": eta_s,
        "deadline_at_risk": eta_s is None or eta_s > deadline_s,
        "ready": full_set_valid and published,
    }

view = delivery_view(
    now_s=0, deadline_s=30, queue_s=8, compute_s=10,
    validate_publish_s=6, buffer_s=4, blocked=False,
    full_set_valid=False, published=False,
)
```

The validity flag represents actual expected-set and validation evidence, not a task-success percentage. The publication flag represents a valid version made available to consumers, not merely a message submitted to an asynchronous publisher.

Production inputs also require finite values, appropriate clocks, and a defined reference timestamp. Use a monotonic clock for elapsed durations and explicit timestamps for business cutoffs rather than confusing their purposes.

This code does not predict task distributions or implement a scheduler. It exposes a planning calculation and an independently evidenced readiness state.

## Four focused controls

1. Keep estimates attributable. Record observation time, queue state, remaining-work assumptions, and forecast updates.
2. Base readiness on evidence. Required results, compatibility checks, and publication confirmation must succeed; a fixed waiting period cannot substitute.
3. Make deadline handling explicit. Escalation or a separately labeled permitted alternative must not silently relax valuation standards.
4. Confirm consumer visibility. A completed pricing process or sent publication message does not establish that downstream readers see the full result.

A dashboard should show forecast completion, deadline margin, readiness, blocker, and result version. A countdown reaching zero must not turn the report green.

Tests should reproduce the twenty-eight-second budget, detect the thirty-three-second update, return no ETA for blocked work, and keep readiness false when computation has finished but publication is unconfirmed.

## Percentiles are not promises

A stage's p95 latency is a historical or modeled percentile, not an upper bound on every execution. Adding several stage p95 values does not automatically establish a 95% end-to-end completion probability. Dependencies, correlations, and workload changes matter.

This lesson uses deterministic planning estimates rather than a probabilistic guarantee. If a confidence level is required, it needs appropriate end-to-end evidence or a validated model.

Repeatedly submitting the same job is not a safe response to a queue. Duplicate work may compete for the same capacity and worsen the forecast. Check existing execution and compatible result reuse before applying bounded retries or escalation.

Separating stages also improves diagnosis. If pricing has finished but publication visibility is delayed, investigating the pricer alone will not resolve delivery.

## Requirement discovery

Ask whether the deadline refers to process exit, a readable screen, or an approved report. Confirm the required market snapshot and expected universe, whether an indicative alternative is acceptable, and who receives escalation.

Clarify the frequency of status updates separately from completion. Promising another observation in ten seconds is not promising the blocker will be resolved in ten seconds.

A useful desk response is: “Current end-to-end forecast is twenty-eight seconds, including queue, checks, and publication. The margin is two seconds and the report is not ready. I will flag any deterioration rather than substitute a different result silently.”

## Key takeaways

Delivery is a business-visible state, not a runtime statistic. Bind promises to the requested scope, forecast the complete path, and confirm readiness from validated published output. An honest blocker and update commitment are more useful than a precise but unsupported ETA.

All examples are synthetic and educational, with no confidential employer or client information, proprietary architecture, or investment advice.
