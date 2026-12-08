# PricingMethodologyAudit

The working behind a share class's dealing price: the net cashflow it was decided on, the spread applied and  what the methodology alone proposed, with how any Market swing triggers were evaluated.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **net_cashflow** | **float** | Required | The fund&#39;s net dealing cashflow for the valuation point, in the fund currency. An inflow is positive and an outflow negative. |
| **net_cashflow_pct_of_nav** | **float** | Optional | The net cashflow as a percentage of the previous valuation point&#39;s NAV. Absent when there is no previous NAV to measure it against. |
| **spreads_applied** | [SwingSpreadApplied](SwingSpreadApplied.md) | Optional | *No description available.* |
| **engine_proposal** | [PricingMethodologyEngineProposal](PricingMethodologyEngineProposal.md) | Required | *No description available.* |
| **override** | [PricingMethodologyOverride](PricingMethodologyOverride.md) | Optional | *No description available.* |
| **inflow_trigger** | [SwingTriggerEvaluation](SwingTriggerEvaluation.md) | Optional | *No description available.* |
| **outflow_trigger** | [SwingTriggerEvaluation](SwingTriggerEvaluation.md) | Optional | *No description available.* |
| **dealing_flows** | [DealingFlowSummary](DealingFlowSummary.md) | Optional | *No description available.* |
| **estimate_valuation** | [EstimateValuation](EstimateValuation.md) | Optional | *No description available.* |
| **approval_status** | **str** | Optional | Where a manually approved swing decision stands. Pending until a manager approves or overrides the engine&#39;s proposal, or when the proposal has changed since the decision was taken; Approved when the decision equals the proposal; Overridden when it differs. Under an Instructed swing policy, Pending until an instruction is recorded and Instructed once it is. Absent when the swing policy approves automatically. |
| **dealing_lines_not_valued** | [List[DealingLineNotValued]](DealingLineNotValued.md) | Optional | The dealing lines read for the swing decision that could not be valued into the share class currency: an amount in a currency that is neither the fund&#39;s nor any share class&#39;s, or a weight-only line. While any are present and no pricingMethodologyOverride has been submitted, no swing decision is taken, the dealing price is absent and the valuation point cannot be finalised; under an override the override&#39;s price stands and the lines remain listed here. Under an Instructed swing policy the lines are listed for information and withhold nothing, as no decision is taken from the net cashflow they are missing from. Absent when every line was valued or the methodology does not swing. |
| **completeness** | [DealingBookCompleteness](DealingBookCompleteness.md) | Optional | *No description available.* |
| **dilution_of_nav** | [DilutionOfNavMeasurement](DilutionOfNavMeasurement.md) | Optional | *No description available.* |
| **decision_basis** | **str** | Optional | Instructed when the fund&#39;s swing policy is instructed, so the engine made no proposal and the dealing price moves only on a manager&#39;s instruction. Absent when the engine decides by the fund&#39;s rules. |
| **side_holdings_not_priced** | [List[SideHoldingNotPriced]](SideHoldingNotPriced.md) | Optional | The holdings the bid or offer side could not price, for each side the NAV type&#39;s recipe has its own market rules for. One unpriced holding leaves that side&#39;s price absent for every share class, so each entry names the holding, its units, the side, the recipe rules it was looked for in and the market data that was missing. A short position, which leaves both sides unpublished, is listed too. Absent when every holding was priced on both sides. |
| **side_holdings_read_at_mid** | [List[SideHoldingReadAtMid]](SideHoldingReadAtMid.md) | Optional | The holdings whose own price the bid or offer side read at mid or derived from mid, for each side the NAV type&#39;s recipe has its own market rules for: the side&#39;s missing price policy took the mid price, a rule in the side&#39;s market rules itself reads the mid field, or a Spread rule derived the price from mid. Curves, volatility surfaces and yield quotes read at mid are listed in sideMarketDataReadAtMid, not here. Absent when no holding&#39;s price on a side was the mid price or derived from it. |
| **side_market_data_read_at_mid** | [List[SideMarketDataReadAtMid]](SideMarketDataReadAtMid.md) | Optional | The curves, volatility surfaces and yield or rate quotes the bid or offer side read at their mid values, for each side the NAV type&#39;s recipe has its own market rules for. Each is listed once for the side, with how many holdings depend on it, however many those are. A holding that depends on one is valued on that side with mid market data behind its price, so its value there is not wholly a side value. Absent when neither side read any at mid. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PricingMethodologyAudit import PricingMethodologyAudit

instance = PricingMethodologyAudit(
    net_cashflow=0.0,  # required — The fund&#39;s net dealing cashflow for the valuation point, in the fund currency. An inflow is positive and an outflow negative.
    net_cashflow_pct_of_nav=0.0,  # optional — The net cashflow as a percentage of the previous valuation point&#39;s NAV. Absent when there is no previous NAV to measure it against.
    spreads_applied=SwingSpreadApplied(...),  # optional
    engine_proposal=PricingMethodologyEngineProposal(...),  # required
    override=PricingMethodologyOverride(...),  # optional
    inflow_trigger=SwingTriggerEvaluation(...),  # optional
    outflow_trigger=SwingTriggerEvaluation(...),  # optional
    dealing_flows=DealingFlowSummary(...),  # optional
    estimate_valuation=EstimateValuation(...),  # optional
    approval_status="...",  # optional — Where a manually approved swing decision stands. Pending until a manager approves or overrides the engine&#39;s proposal, or when the proposal has changed since the decision was taken; Approved when the decision equals the proposal; Overridden when it differs. Under an Instructed swing policy, Pending until an instruction is recorded and Instructed once it is. Absent when the swing policy approves automatically.
    dealing_lines_not_valued=[],  # optional — The dealing lines read for the swing decision that could not be valued into the share class currency: an amount in a currency that is neither the fund&#39;s nor any share class&#39;s, or a weight-only line. While any are present and no pricingMethodologyOverride has been submitted, no swing decision is taken, the dealing price is absent and the valuation point cannot be finalised; under an override the override&#39;s price stands and the lines remain listed here. Under an Instructed swing policy the lines are listed for information and withhold nothing, as no decision is taken from the net cashflow they are missing from. Absent when every line was valued or the methodology does not swing.
    completeness=DealingBookCompleteness(...),  # optional
    dilution_of_nav=DilutionOfNavMeasurement(...),  # optional
    decision_basis="...",  # optional — Instructed when the fund&#39;s swing policy is instructed, so the engine made no proposal and the dealing price moves only on a manager&#39;s instruction. Absent when the engine decides by the fund&#39;s rules.
    side_holdings_not_priced=[],  # optional — The holdings the bid or offer side could not price, for each side the NAV type&#39;s recipe has its own market rules for. One unpriced holding leaves that side&#39;s price absent for every share class, so each entry names the holding, its units, the side, the recipe rules it was looked for in and the market data that was missing. A short position, which leaves both sides unpublished, is listed too. Absent when every holding was priced on both sides.
    side_holdings_read_at_mid=[],  # optional — The holdings whose own price the bid or offer side read at mid or derived from mid, for each side the NAV type&#39;s recipe has its own market rules for: the side&#39;s missing price policy took the mid price, a rule in the side&#39;s market rules itself reads the mid field, or a Spread rule derived the price from mid. Curves, volatility surfaces and yield quotes read at mid are listed in sideMarketDataReadAtMid, not here. Absent when no holding&#39;s price on a side was the mid price or derived from it.
    side_market_data_read_at_mid=[]  # optional — The curves, volatility surfaces and yield or rate quotes the bid or offer side read at their mid values, for each side the NAV type&#39;s recipe has its own market rules for. Each is listed once for the side, with how many holdings depend on it, however many those are. A holding that depends on one is valued on that side with mid market data behind its price, so its value there is not wholly a side value. Absent when neither side read any at mid.
)
```

- [SwingSpreadApplied](SwingSpreadApplied.md)
- [PricingMethodologyEngineProposal](PricingMethodologyEngineProposal.md)
- [PricingMethodologyOverride](PricingMethodologyOverride.md)
- [SwingTriggerEvaluation](SwingTriggerEvaluation.md)
- [SwingTriggerEvaluation](SwingTriggerEvaluation.md)
- [DealingFlowSummary](DealingFlowSummary.md)
- [EstimateValuation](EstimateValuation.md)
- [DealingLineNotValued](DealingLineNotValued.md) — used in `dealing_lines_not_valued`
- [DealingBookCompleteness](DealingBookCompleteness.md)
- [DilutionOfNavMeasurement](DilutionOfNavMeasurement.md)
- [SideHoldingNotPriced](SideHoldingNotPriced.md) — used in `side_holdings_not_priced`
- [SideHoldingReadAtMid](SideHoldingReadAtMid.md) — used in `side_holdings_read_at_mid`
- [SideMarketDataReadAtMid](SideMarketDataReadAtMid.md) — used in `side_market_data_read_at_mid`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

