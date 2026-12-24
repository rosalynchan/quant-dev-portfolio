# Scoped Exceptions in Rates Risk: Accept a Use, Not a False PASS

## Abstract

A regression breach does not disappear when a reviewer accepts a limited use of the result. Rates developers need to preserve that distinction in both desk communication and software. This article develops a narrow example: a time-limited exception permitting a read-only shadow comparison of signed quote DV01, without authorizing production hedging. The design binds permission to evidence, purpose, coverage, and time. All figures and approval arrangements are synthetic illustrations, not institutional policy or investment advice.

## The desk request

“Let it through so I can compare the new numbers.”

That sentence is a requirement-discovery problem. It may mean that a trader wants a read-only diagnostic report, or it may mean that a production hedge consumer should start using candidate risk. Those are materially different uses.

A developer should not infer approval authority from urgency or job title. Whether exceptions are allowed, who may approve them, and which conditions apply must come from the actual organization's process. The engineering task begins after that authority is established: encode the decision accurately, without altering the evidence it considered.

## Two statements that can coexist

A check outcome describes whether a result satisfies a specified rule. A use decision describes whether a particular consumer may use particular evidence under stated conditions.

Consequently, “trade-level check failed” and “accepted for read-only shadow comparison” can both be true. Replacing the first with PASS would discard information. Keeping only the failure would omit the qualified decision.

Teams use words such as waiver, exception, and override differently. Define them before designing an API. Here, a scoped exception is a separate, authorized decision attached to immutable check evidence. It neither changes the calculation nor edits the general acceptance policy.

At minimum, specify the result identity, population, covered failures, allowed purpose, validity interval, approval reference, and required conditions. A rationale explains the decision; it is not a substitute for authority. Missing evidence, non-finite outputs, and incomplete trade matching must not quietly become known numerical breaches eligible for this particular exception.

## Worked example

Three synthetic EUR swaps have the following signed parallel quote DV01 changes. The sign convention is the local PV response to an upward quote move, in EUR per basis point.

| Trade | Old DV01 | New DV01 | Change |
|---|---:|---:|---:|
| A | -1,000 | -988 | +12 |
| B | +800 | +789 | -11 |
| C | -200 | -200 | 0 |

An illustrative rule permits an absolute trade-level change of at most 5 EUR/bp and an absolute portfolio net change of at most 2 EUR/bp. Both conditions are required. A exceeds its threshold by 7 EUR/bp; B exceeds by 6. The portfolio net change is +1 EUR/bp and passes its aggregate check, but the trade-level failures remain.

The excess above a threshold is not the sensitivity itself. Nor is it a loss amount. No realized PnL follows from accepting these differences.

Suppose an appropriately authorized process issues exception E1. It covers the two named failed checks on result R1 and permits only shadow_compare, from 16:00 inclusive until 18:00 exclusive on the specified day. The report must retain breach warnings. E1 does not authorize the production hedge feed or a rerun R2.

At 17:00, a compliant read-only request for R1 may qualify. A hedge request at the same time does not. At exactly 18:00, the exception no longer applies. A request for R2 also fails the identity match, even if its displayed numbers happen to look similar.

If E1 covered only A, it would not authorize consumption of the whole batch through this exception: B remains uncovered. Removing B from the report without changing the claimed population would be misleading. Partial-publication policy is a separate design question, not an implied permission.

## Engineering the applicability decision

An API should return separate check and use outcomes, with the exception identifier and an explicit reason when it does not apply. Avoid a single accepted boolean that consumers might interpret as numerical correctness.

The following Python-style pseudocode evaluates an existing decision. It does not grant approval authority.

```python
def exception_applies(e, request, failed_check_ids, now):
    return (
        e.authorization_verified
        and not e.revoked
        and e.result_id == request.result_id
        and e.population_id == request.population_id
        and request.purpose in e.allowed_purposes
        and e.valid_from <= now < e.expires_at
        and set(failed_check_ids) <= set(e.covered_check_ids)
        and request.required_conditions_met
    )
```

Authorization must be verified against a trusted approval source, not accepted as a client-supplied boolean. Check identifiers should resolve to immutable evidence containing trade identity and policy version. A label such as “A failed” is not sufficiently specific for future reuse.

The data flow is simple: preserve the check evidence, record the authorized decision separately, evaluate applicability at consumption, and retain the use outcome. A rerun receives its own evidence and cannot inherit an exception merely because the product or trade names match.

A dashboard should display CHECK FAILED alongside SHADOW USE ACCEPTED and the expiry. One green icon cannot express those dimensions reliably.

## Four selective production controls

First, enforce purpose matching. A disclaimer saying “for comparison only” is insufficient if the same unrestricted export is consumed by a hedge process. Existing consumer identity, routing, or access mechanisms must make the restriction real.

Second, match the evidence. Result and population identity prevent yesterday's exception from attaching to today's recalculation. The upstream construction of those identities also needs validation.

Third, enforce validity and revocation. Use timezone-aware timestamps and test the exact expiry boundary. A cached decision must not outlive revocation. Historical reports should retain the decision applicable when they were produced; correcting history and notifying consumers are separate operational actions.

Fourth, require complete coverage of the relevant failed checks. Tests should reject a request when B is missing from the exception, rather than treating a partially covered batch as fully accepted.

Useful operational signals are rejection reasons and expiring exceptions. These support action without pretending that a permission metric measures risk accuracy.

## Requirement discovery and interview practice

Ask what “accept” means, which exact evidence and failures are involved, which purpose is permitted, when permission ends, and how approval authority is verified.

A concise desk response is: “The checks still fail. Subject to the required approval, R1 can be used only for the specified shadow comparison until expiry; the production hedge path is unchanged.”

For an interview, explain why a new result cannot automatically inherit E1, why covering A alone does not cover the batch, and why a numerical threshold should not be widened merely to implement a one-off decision.

## Key takeaways

Preserve failed checks as facts. Attach limited decisions to exact evidence. Enforce purpose, coverage, expiry, and revocation at consumption. Most importantly, an accepted exception is not a repaired calculation, a general policy change, or unrestricted production approval.
