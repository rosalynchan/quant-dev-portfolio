# Safe Republication: Count a Rates Result Once, Even When Delivery Repeats

## Abstract

A missing risk result is not always a pricing problem. Sometimes the calculation exists, but publication failed or its acknowledgement disappeared. Retrying is sensible; counting the retry as another portfolio contribution is not. This article explains idempotent republication through a small Rates scenario, separating stable result identity from delivery attempts and genuine revisions. The engineering objective is narrow and testable: repeated delivery of one immutable result must not change the selected portfolio after its first successful publication.

## Desk context: the repair that changes the number

A trader sees an incomplete scenario report. Two trades are visible; a third has finished calculating but is absent from the consumer's selected results. “Resend C,” the trader says.

The developer sends C, waits for acknowledgement, and times out. A second attempt follows. If the consumer adds every message to a running total, the repair can manufacture PnL without any market movement, trade amendment, or pricing change.

This follows naturally from manifest-based completeness checks: first establish what the consumer is missing, then repair that gap without creating a second contribution. A manifest is the expected set of result identities for a defined report scope. It remains the final acceptance check after republication, not merely a diagnostic used before it.

The primary concept is **idempotent republication**. The closely related distinction is **replay versus revision**. Message-broker configuration, curve construction, and full daily PnL attribution are outside this article's scope.

## A result is not a delivery attempt

Calculation produces a value. Publication makes that value durable and available. Aggregation selects results to build a report. These are separate responsibilities, even when a small application implements them together.

One result may have several delivery attempts. Each attempt can have a different transport identifier, timestamp, or retry count. The result's business identity must remain stable across those attempts.

For this example, identity includes the run, a frozen input-state reference, trade version, scenario, and result revision. The input-state reference resolves to market data, model version, and pricing configuration. A label such as “latest” is insufficient because its meaning can change between retries.

The precise key structure is a design decision. Its essential properties are stable identity for a replay and distinct identity for economically different results. Trade ID alone is too broad; a newly generated message ID is too narrow.

For an incoming result with an existing key, the receiver must distinguish identical content from conflicting content. Identical content produces a no-op: it changes no business state. Different content is a conflict requiring investigation, not permission to overwrite the existing value.

A payload hash can assist that comparison, provided the payload is canonicalized. Currency, numerical units, and precision must follow explicit rules. Attempt timestamps and retry counters should not turn an identical business result into apparently new content. Equal amounts, conversely, do not establish equal identity.

## Worked example: a retry must not create profit

Consider three synthetic trades under one frozen run R2 and input state M0. All figures are EUR scenario PnL, not realized daily trading returns:

- A-v2: −60,000.
- B-v1: −40,000.
- C-v3: +97,500.

Before C becomes visible, the selected subtotal is −100,000. That is a partial subtotal and must not be presented as a complete portfolio.

Publishing C once produces:

$$
P_{\mathrm{complete}}=-60{,}000-40{,}000+97{,}500=-2{,}500\ \mathrm{EUR}
$$

Suppose the acknowledgement is lost after the durable write. The sender cannot infer from its timeout whether publication happened. It retries the same result identity and payload. The correct selected portfolio remains −2,500.

A consumer that sums deliveries instead of selected results would show:

$$
P_{\mathrm{wrong}}=-100{,}000+97{,}500+97{,}500=95{,}000\ \mathrm{EUR}
$$

The discrepancy equals one extra C contribution. That is a useful diagnostic clue, although identity and selection records are still needed to establish the cause.

Now change the incoming C amount to +98,000 while retaining the same key. This must produce a conflict. If +98,000 is an approved new revision, selecting it instead of the old C would give −2,000. But replacement requires an explicit revision and selection process. Adding both revisions is not a valid repair. Revision switching deserves its own design discussion.

## Engineering the decision, not promising perfect delivery

The following compact Python-style example describes the receiver's decision. It is deliberately not a complete database transaction.

```python
def publication_action(existing, incoming, *, target_run, expected_keys):
    if incoming["run"] != target_run:
        return "STALE_OR_OTHER_RUN"
    key = incoming["result_key"]
    if key not in expected_keys:
        return "UNEXPECTED"
    if existing is None:  # loaded by this same result_key
        return "INSERT_IF_ABSENT"
    if existing["payload_hash"] == incoming["payload_hash"]:
        return "NOOP_REPLAY"
    return "CONFLICT"

```

The existing record must be loaded using the incoming result key. Crucially, an INSERT_IF_ABSENT decision must execute through a unique constraint, conditional write, or equivalent atomic mechanism. A normal read followed by an unrestricted insert is unsafe: two concurrent requests can both observe absence.

After losing an insertion race, the receiver should reload the record and compare content. The winner may have written the same payload, making the loser a harmless replay, or different content, exposing a conflict.

Do not independently mark a message processed before saving its result; a crash between those operations can lose the business effect. Equally, do not rely on a separate non-atomic “add contribution” step after storing the result. The durable result and the mechanism preventing duplicate effects need a coherent atomicity strategy.

Aggregation should select one eligible result for each expected identity. It should not sum the transport log. This allows repeated attempts to remain observable without increasing portfolio coverage beyond its expected set.

## Four selective production controls

1. **Stable identity and canonical content.** A retry preserves its run, frozen inputs, and revision. Hash comparison uses an agreed business representation.
2. **Atomic persistence.** Concurrent retries cannot create two effective contributions. Test the acknowledgement-loss case as well as ordinary sequential repetition.
3. **Version-guarded selection.** A late R1 result may be valid history, but it must not replace the current R2 selection simply because it arrived later.
4. **Consumer reconciliation.** After repair, recheck expected identities and selected versions against the manifest. Producer acknowledgement alone does not establish report completeness.

An API should distinguish inserted, replayed, conflicting, and out-of-scope outcomes. A dashboard should separate duplicate delivery attempts from selected result counts. Audit evidence should connect the stable result key, attempt identifier, decision, and consumer verification status.

The strongest test assertions concern business state: identical retries leave the selected portfolio unchanged; conflicting content stays visible; and the final report can be reconstructed from durable selected results. A green HTTP response is weaker evidence.

## Discovering what “resend” means

Before implementing a repair button, ask whether “failed” means calculation failed, publication failed, or acknowledgement is unknown. Replaying an existing result and running the pricer again are different operations.

Useful requirement and interview questions include:

- Which run and frozen inputs must the repair preserve?
- Does completion mean durable storage or visibility in the trader's report?
- Who authorizes a changed amount as a new revision?
- Can historical results be backfilled without changing current selection?
- What observable evidence proves that a retry changed no portfolio contribution?

A concise desk response is: “I will replay the existing R2 result without repricing. Retries preserve its identity. Identical content adds nothing twice; conflicting content is flagged. Completion means the consumer manifest passes.”

## Key takeaways

Idempotence concerns repeated business effects, not a promise that the network delivers only once. Separate delivery attempts from immutable result identity, reject silent same-key changes, and enforce uniqueness atomically. Then verify the consumer's selected report.

All examples are synthetic and generic. This is an engineering learning example, not investment advice or a description of any employer's systems.
