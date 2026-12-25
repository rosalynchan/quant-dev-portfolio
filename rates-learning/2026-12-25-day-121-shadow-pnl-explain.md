# Shadow PnL Explain: Compare Attributions Without Creating PnL

## Abstract

A candidate risk engine can reduce unexplained PnL without changing the economic result being explained. This article develops a paired shadow comparison in which official and candidate opening DV01 explain the same frozen-time market revaluation. The central distinction is between a changed attribution and changed PnL. A worked swap example, a compact implementation, and four focused controls show how to preserve that distinction in desk tools. All inputs are synthetic and public-safe; this is an engineering illustration, not investment advice.

## The desk question

“The new DV01 reduced unexplained by ten euros. Did PnL improve?”

Before answering, identify what stayed fixed. If the valuation target, market move, trade population, and risk conventions are unchanged, replacing the sensitivity changes the decomposition of the target. It does not create another economic result.

A shadow output is an alternative calculation for comparison, not an additional position or ledger entry. Permission to inspect it does not authorize its use in an official hedge feed or PnL report. The useful developer response combines that consumption boundary with a precise numerical explanation.

## Keep the target narrower than daily PnL

Consider a synthetic EUR swap repriced from market snapshot M0 to M1. Hold valuation time, trade economics, fixings, and cash-flow state constant. This is a market-only revaluation, not a complete daily PnL calculation. It deliberately excludes time passage, payments, trading activity, and FX translation.

Use a specified benchmark valuation engine for both endpoint PVs. Keep that engine and the resulting revaluation fixed while comparing two opening-risk calculations. Changing the candidate valuation target at the same time would answer a different question.

Both sensitivities must refer to M0. A candidate closing sensitivity at M1 is not a clean substitute for an official opening sensitivity. Otherwise, changes in market state are mixed with changes in calculation version.

Here, signed quote DV01 means the first-order PV response, in EUR per basis point, to an upward move in the defined quotes. We assume a parallel quote move so that one sensitivity is sufficient. A curve twist would require an appropriately matched bucketed calculation.

## The paired comparison identity

Let $P$ be the fixed observed market revaluation. Let $D_o$ and $D_s$ be official and shadow opening DV01, and let $\Delta q$ be the common quote move in basis points. Define first-order explanations and residuals:

$$
E_o=D_o\Delta q,\quad E_s=D_s\Delta q,\qquad
R_o=P-E_o,\quad R_s=P-E_s.
$$

The residual is what remains after the selected explanation, not automatically gamma. It may contain curvature, omitted factors, numerical noise, or data problems.

Because both columns explain the same target:

$$
(E_s-E_o)+(R_s-R_o)=0.
$$

An increase in explanation is offset by an equal decrease in residual. This is an accounting identity for the comparison, not independent evidence of model accuracy. A candidate can accidentally absorb another effect and look better on one observation.

## Worked example

The benchmark PV is 100,000 EUR at M0 and 97,950 EUR at M1. The frozen-time market revaluation is therefore -2,050 EUR. Quotes rise in parallel by 2 bp.

Official opening DV01 is -1,000 EUR/bp. Shadow opening DV01 is -1,005 EUR/bp.

| Quantity | Official attribution | Shadow attribution |
|---|---:|---:|
| Fixed revaluation, EUR | -2,050 | -2,050 |
| First-order explanation, EUR | -2,000 | -2,010 |
| Residual, EUR | -50 | -40 |
| Explanation plus residual, EUR | -2,050 | -2,050 |

Shadow minus official explanation is -10 EUR. Shadow minus official residual is +10 EUR. Absolute residual falls from 50 to 40 EUR, but the observed revaluation remains a loss of 2,050 EUR.

The accurate statement is: “For this fixed target and +2 bp move, candidate opening risk makes the linear explanation ten euros more negative, with an offsetting ten-euro residual change.”

Do not combine the shadow explanation with the official residual: -2,010 plus -50 equals -2,060 and no longer reconciles. Do not sum the two complete columns either. That would count the same economic change twice.

The unit chain matters: EUR/bp multiplied by bp produces EUR. Passing 0.0002 to a function expecting 2 bp introduces a factor-of-ten-thousand error. A formatted dashboard cannot repair that input-contract problem.

## A compact engineering design

The flow is a fixed target and shock, two matched opening-risk inputs, two attribution branches, and a comparison output. Shadow rows are not appended to an official ledger.


```python
def paired_explain(target, official, shadow, move_bp):
    assert official.state_id == shadow.state_id == target.start_state_id
    assert official.risk_definition == shadow.risk_definition
    assert official.population_id == shadow.population_id == target.population_id
    p = target.market_revaluation_eur
    eo = official.dv01_eur_per_bp * move_bp
    es = shadow.dv01_eur_per_bp * move_bp
    return {
        "target_id": target.id,
        "official_run": official.id, "shadow_run": shadow.id,
        "official": {"explain": eo, "residual": p - eo},
        "shadow": {"explain": es, "residual": p - es},
        "explain_difference": es - eo,
        "residual_difference": eo - es,
        "purpose": "SHADOW_COMPARE",
    }
```

This Python-style pseudocode shows the core calculation, not a complete production service. A state identity must resolve to opening market, valuation time, trade versions, and fixings. The risk definition includes quote coordinates, sign, units, and recalibration conventions. The target binds endpoint markets and benchmark valuation version.

Retain the target identifier and both run identifiers. A residual difference alone is insufficient for reconstruction. Purpose labels must be supported by actual consumer permissions or routing; naming a row “shadow” does not enforce isolation.

## Four focused controls

1. **Pairing:** reject mismatched opening states or populations. Missing risk is not zero risk.
2. **Reconciliation:** each column must sum to the same target, and explanation and residual differences must cancel within an appropriate monetary floating-point tolerance.
3. **Consumption isolation:** candidate attribution goes to comparison consumers, not automatically into official PnL aggregation.
4. **Presentation:** show the common target once and label the columns as alternatives. Do not provide a combined-column total.

Reconciliation is a necessary arithmetic check, not a financial correctness certificate. Both branches could use the wrong shock and still reconcile because residuals are calculated by subtraction. Test the worked example's expected explanations and a zero-shock case as well.

Useful operational signals are pairing rejections and attempts to route shadow output into official consumption. These are more directly actionable here than another generic dashboard of service metrics.

## Requirement discovery and interview practice

Ask what “actual” means: complete daily PnL or frozen-time market revaluation? Does the candidate change only risk, or also the target PVs? Are sensitivities opening or closing? Is the output for research comparison or formal reporting?

A concise desk exchange is:

> Trader: “So the smaller residual means better risk?”  
> Developer: “It fits this fixed observation more closely. That does not establish general accuracy, and official PnL is unchanged.”

In an interview, explain why a smaller one-day residual can be accidental, why closing risk breaks this particular comparison, and why changing the valuation target requires a separate analysis.

## Key takeaways

Shadow PnL explain is an alternative attribution of one fixed economic change. Matched opening state and shock make the comparison interpretable. Residual redistribution is not additional earnings, and reconciliation does not prove model accuracy. Keep candidate evidence visible without allowing it to become an extra PnL contribution.
