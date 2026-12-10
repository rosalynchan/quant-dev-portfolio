# Replacing a Rates Result Without Inventing PnL

## Abstract

A corrected risk result should replace its predecessor, not become another portfolio contribution. The difficult part is not retaining two values: it is deciding which value consumers should use, making that decision visible consistently, and explaining the resulting difference. This article develops controlled result promotion through a synthetic Rates scenario. It separates immutable calculation evidence from report selection and shows why a revision delta is not automatically market PnL.

## The desk request hiding two requirements

“Use the corrected C, but keep the history.”

A trader's short request contains two distinct requirements. The system must retain the previous calculation for investigation, while the current report must count only the selected replacement. Overwriting the old row sacrifices evidence. Appending the new row and summing everything manufactures exposure.

Yesterday's engineering problem was replay: delivering an existing result again without counting it twice. Today's problem is revision: introducing a genuinely different result and deliberately changing the report's selection. Deduplication alone cannot decide whether a new calculation deserves to become current.

The discussion is intentionally narrow. It covers promotion of an already validated candidate report and the closely related interpretation of its revision delta. It does not prescribe an approval organization or solve coordinated recalculation across every market-data dependency.

## Separate calculation evidence from report selection

A trade version identifies economic terms. A result revision identifies a particular calculation result. These should not share an ambiguous field called “version.” One unchanged trade can legitimately have several result revisions after a calculation defect is corrected.

Assume a frozen market snapshot M0, valuation time, scenario definition, currency, and trade population. A defect affecting only C has been repaired. Its new calculation build and correction reason are recorded. A and B are unaffected and explicitly eligible for reuse. That last assumption is essential: a broader defect could require recalculating more than C.

An immutable result preserves what was calculated and under which inputs and configuration. A selection manifest identifies which immutable results belong to a report revision. New results may exist as candidates without contributing to the current report.

For example, report S1 selects A, B, and C-r1. Report S2 selects A, B, and C-r2. Both manifests remain available, but a current-report pointer identifies the one intended for current consumption.

“Latest” is therefore a business rule, not a timestamp comparison. Latest arrival, latest calculation, and latest approved candidate can disagree. A larger revision number does not establish eligibility, and an old message arriving late should not undo a deliberate selection.

## Worked example: replacement, not addition

Consider synthetic EUR scenario PnL values:

- A: −60,000.
- B: −40,000.
- C-r1: +97,500.
- Corrected C-r2: +98,000.

The original complete report S1 totals −2,500 EUR. The replacement report totals:

$$
P_{S2}=-60{,}000-40{,}000+98{,}000=-2{,}000\ \mathrm{EUR}
$$

The revision delta is:

$$
\Delta_{\mathrm{revision}}=P_{S2}-P_{S1}=98{,}000-97{,}500=500\ \mathrm{EUR}
$$

The accurate explanation is: “The corrected report is 500 EUR higher because C's calculation was repaired.” The example holds market inputs fixed, so the difference does not demonstrate a profitable market move. These are scenario PnL figures, not cash receipts or realized trading returns.

Appending the full corrected C to S1 instead would show +95,500 EUR. Another implementation error is applying the +500 delta and subsequently rebuilding from the corrected full values while retaining that adjustment. Both paths count a correction more than once.

Choose a coherent accounting mechanism. This design rebuilds a complete selection manifest and computes totals from its selected full results. It does not mix that approach with an additional incremental adjustment ledger.

As a quick sensitivity exercise, if corrected C were +97,000, the report would total −3,000 and the revision delta would be −500. The negative sign still would not make it market loss. Attribution follows the documented cause, not the direction of the number.

## Promote a complete candidate atomically

Atomic promotion does not mean every pricing calculation finishes simultaneously. It means consumers move from one complete selected report to another without observing an intermediate state in which C is missing or both revisions contribute.

Persist the candidate manifest and all referenced results before promotion. Validate the scope and obtain the required approval. Then conditionally switch the current pointer.

```python
def promote(store, report_id, expected_revision, candidate):
    assert candidate.validated and candidate.approved
    assert candidate.scope_id == report_id
    assert store.all_results_durable(candidate.manifest)
    ok = store.compare_and_swap_pointer(
        report_id,
        expected=expected_revision,
        replacement=candidate.revision_id,
    )
    return "PROMOTED" if ok else "RELOAD_AND_RECHECK"
```

This Python-style pseudocode expresses a contract, not a complete transaction implementation. The compare-and-swap operation must be atomic in the underlying store. A separate read and unrestricted write does not provide the same protection.

The expected old revision prevents a lost update. Suppose a process prepared S2 while S1 was current, but another valid promotion advanced the report to S3. S2 must not silently overwrite S3. Reload the current state and reassess the candidate rather than bypassing the failed precondition.

Approval and validation also need to be tied to immutable candidate content. Otherwise a candidate could change after checks pass. The scope identifier should resolve to the intended report definition, not merely a convenient display name.

## Four production checks that matter here

1. **Candidate eligibility.** Check scope, currency, scenario definition, result references, and the evidence supporting reuse of unaffected trades.
2. **Concurrent promotion.** Competing candidates must respect an explicit expected revision. Last arrival is not an approval policy.
3. **Consistent consumption.** A reader pins one report revision, then reads its manifest and values. Amounts, coverage status, and correction labels must refer to that same revision.
4. **Traceable replacement.** Preserve old and new manifests, their delta, and the correction reason. Verify the consumer's selected revision after promotion.

A crash after candidate persistence but before promotion should leave S1 current. A lost response after successful promotion should not make a retry add another +500 or restore the old selection. The API should distinguish a completed promotion from a failed precondition or an ineligible candidate.

Dashboard evidence should answer “Which report revision am I viewing?” rather than simply displaying the most recently completed task.

## Requirement discovery and interview practice

Ask what “latest” means, whether the correction affects only C, and whether the report is an intraday estimate or a signed-off close. Establish who confirms that A and B remain reusable and what should be displayed when promotion fails.

A useful desk response is: “I will preserve the old calculation, prepare a complete replacement report, and promote it only if the expected current revision still matches. The 500 EUR difference will be labelled as a calculation revision, not market PnL.”

In an interview, explain why retaining history and selecting current results are separate responsibilities. Then describe the race in which another promotion occurs between preparation and publication. That concrete failure mode makes the value of conditional switching clear.

## Key takeaways

Keep calculation evidence immutable. Treat report selection as an explicit, versioned decision. Promote complete eligible candidates conditionally, and let readers pin one revision. Finally, explain revision differences through their documented causes rather than treating every numerical increase as trading performance.

All figures and designs are generic educational examples. They contain no employer or client information and do not constitute investment advice.
