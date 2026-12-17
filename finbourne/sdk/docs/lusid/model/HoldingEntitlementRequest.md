# HoldingEntitlementRequest

The request to create or update a holding entitlement.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **holding_entitlement_id** | **str** | Required | The unique identifier of the entitlement within the portfolio. It is included in the identifiers of the transactions the entitlement produces and must not contain &#39;-&#39; |
| **holding_id** | **int** | Optional | The id of the holding the entitlement is for, as the holdings endpoints report it. Give either this or the Currency and SubHoldingKeys of the holding, and not both. LUSID does not check that the portfolio has the holding: an entitlement for an id that names no holding is stored and books nothing |
| **instrument_scope** | **str** | Required | The scope of the holding&#39;s instrument |
| **instrument_id** | **str** | Required | The LUSID instrument identifier of the holding&#39;s instrument |
| **ex_date** | **datetime** | Required | The date the entitlement is booked at. Must be in UTC |
| **payment_date** | **datetime** | Required | The date the entitlement&#39;s transactions settle. Must be in UTC and not before the ex date |
| **announcement_date** | **datetime** | Optional | The date the corporate action was announced. Optional; must be in UTC and not after the ex date |
| **record_date** | **datetime** | Optional | The date on which holders are recorded as entitled. Optional; must be in UTC and not after the payment date |
| **description** | **str** | Optional | A description of the entitlement |
| **parent_units_retained** | **float** | Optional | The units of the parent holding that the holder keeps. The remainder of the holding leaves the parent. Cannot be given with ParentUnitsDelivered |
| **parent_units_delivered** | **float** | Optional | The units of the parent holding that leave it. The alternative to ParentUnitsRetained. Where neither is given, no units leave the parent |
| **parent_cost_adjustment** | **float** | Optional | A signed adjustment to the parent holding&#39;s cost, apportioned across its tax lots. Used where cost moves with no child position and no cash |
| **parent_lot_selection** | **str** | Optional | How the parent&#39;s units leave its tax lots when they are realised. ProRata takes units from every lot in proportion to its units. PortfolioSalesRule takes them by the portfolio&#39;s accounting method. A departure at book value is always pro rata. Where PortfolioSalesRule is given with a leg that realises at an amount and a relief of the parent&#39;s cost, through a carried cost fraction or a parent cost adjustment, no transactions are booked for a holding whose lots carry their cost at different rates to the portfolio currency. The default is ProRata. Available values: ProRata, PortfolioSalesRule. |
| **child_lot_treatment** | **str** | Optional | The tax lots of a position that carries the parent&#39;s cost, from a CarryCost or ReceiveAndSell leg. RetainLots gives one lot for each parent lot, with that lot&#39;s purchase date. NewLot gives one lot with the ex date as its purchase date. The default is RetainLots. A ParentLotSelection of PortfolioSalesRule requires NewLot. Available values: RetainLots, NewLot. |
| **capital_adjustment_spread** | **str** | Optional | How a return of capital and income reclassified as capital are spread across the parent&#39;s tax lots. ByCost spreads by each lot&#39;s cost, and ByUnits by each lot&#39;s units. The default is ByCost. Available values: ByCost, ByUnits. |
| **transaction_properties** | [Dict[str, PerpetualProperty]](PerpetualProperty.md) | Optional | The transaction properties to set on every transaction the entitlement books, at most 100. Each must be in the Transaction domain. A value given here replaces the value the transaction template gives for the same property, and a leg&#39;s value replaces it on the transactions of that leg. A property that is a sub-holding key of the portfolio cannot be given |
| **legs** | [List[EntitlementLegRequest]](EntitlementLegRequest.md) | Optional | The child positions and cash movements the corporate action produces for this holding, at most 100. May be empty where the entitlement only adjusts the parent&#39;s cost |
| **sub_holding_keys** | [Dict[str, PerpetualProperty]](PerpetualProperty.md) | Optional | The value of each sub-holding key of the portfolio for the holding the entitlement is for, identified by a key in the format {domain}/{scope}/{code}, for example &#39;Transaction/strategies/quantsignal&#39;, in the same form as the sub-holding keys of a holding adjustment. A value must be given for every sub-holding key of the portfolio and for no other property; for a portfolio with no sub-holding keys, give none. The value must be a label or a number, written as the transactions of the holding state it. A holding whose transactions leave a sub-holding key unset cannot be named this way. Not allowed with a HoldingId. LUSID does not check that the portfolio has the holding: an entitlement for a holding that does not exist is stored and books nothing |
| **currency** | **str** | Optional | The currency of the holding the entitlement is for, as an upper case ISO 4217 code such as USD. Required where no HoldingId is given, and not allowed with one. Together with the instrument and the SubHoldingKeys it names the holding. LUSID does not check that the portfolio has the holding: an entitlement for a holding that does not exist is stored and books nothing |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.HoldingEntitlementRequest import HoldingEntitlementRequest

instance = HoldingEntitlementRequest(
    holding_entitlement_id="...",  # required — The unique identifier of the entitlement within the portfolio. It is included in the identifiers of the transactions the entitlement produces and must not contain &#39;-&#39;
    holding_id=0,  # optional — The id of the holding the entitlement is for, as the holdings endpoints report it. Give either this or the Currency and SubHoldingKeys of the holding, and not both. LUSID does not check that the portfolio has the holding: an entitlement for an id that names no holding is stored and books nothing
    instrument_scope="...",  # required — The scope of the holding&#39;s instrument
    instrument_id="...",  # required — The LUSID instrument identifier of the holding&#39;s instrument
    ex_date=datetime.now(),  # required — The date the entitlement is booked at. Must be in UTC
    payment_date=datetime.now(),  # required — The date the entitlement&#39;s transactions settle. Must be in UTC and not before the ex date
    announcement_date=datetime.now(),  # optional — The date the corporate action was announced. Optional; must be in UTC and not after the ex date
    record_date=datetime.now(),  # optional — The date on which holders are recorded as entitled. Optional; must be in UTC and not after the payment date
    description="...",  # optional — A description of the entitlement
    parent_units_retained=0.0,  # optional — The units of the parent holding that the holder keeps. The remainder of the holding leaves the parent. Cannot be given with ParentUnitsDelivered
    parent_units_delivered=0.0,  # optional — The units of the parent holding that leave it. The alternative to ParentUnitsRetained. Where neither is given, no units leave the parent
    parent_cost_adjustment=0.0,  # optional — A signed adjustment to the parent holding&#39;s cost, apportioned across its tax lots. Used where cost moves with no child position and no cash
    parent_lot_selection="...",  # optional — How the parent&#39;s units leave its tax lots when they are realised. ProRata takes units from every lot in proportion to its units. PortfolioSalesRule takes them by the portfolio&#39;s accounting method. A departure at book value is always pro rata. Where PortfolioSalesRule is given with a leg that realises at an amount and a relief of the parent&#39;s cost, through a carried cost fraction or a parent cost adjustment, no transactions are booked for a holding whose lots carry their cost at different rates to the portfolio currency. The default is ProRata. Available values: ProRata, PortfolioSalesRule.
    child_lot_treatment="...",  # optional — The tax lots of a position that carries the parent&#39;s cost, from a CarryCost or ReceiveAndSell leg. RetainLots gives one lot for each parent lot, with that lot&#39;s purchase date. NewLot gives one lot with the ex date as its purchase date. The default is RetainLots. A ParentLotSelection of PortfolioSalesRule requires NewLot. Available values: RetainLots, NewLot.
    capital_adjustment_spread="...",  # optional — How a return of capital and income reclassified as capital are spread across the parent&#39;s tax lots. ByCost spreads by each lot&#39;s cost, and ByUnits by each lot&#39;s units. The default is ByCost. Available values: ByCost, ByUnits.
    transaction_properties=PerpetualProperty(...),  # optional — The transaction properties to set on every transaction the entitlement books, at most 100. Each must be in the Transaction domain. A value given here replaces the value the transaction template gives for the same property, and a leg&#39;s value replaces it on the transactions of that leg. A property that is a sub-holding key of the portfolio cannot be given
    legs=[],  # optional — The child positions and cash movements the corporate action produces for this holding, at most 100. May be empty where the entitlement only adjusts the parent&#39;s cost
    sub_holding_keys=PerpetualProperty(...),  # optional — The value of each sub-holding key of the portfolio for the holding the entitlement is for, identified by a key in the format {domain}/{scope}/{code}, for example &#39;Transaction/strategies/quantsignal&#39;, in the same form as the sub-holding keys of a holding adjustment. A value must be given for every sub-holding key of the portfolio and for no other property; for a portfolio with no sub-holding keys, give none. The value must be a label or a number, written as the transactions of the holding state it. A holding whose transactions leave a sub-holding key unset cannot be named this way. Not allowed with a HoldingId. LUSID does not check that the portfolio has the holding: an entitlement for a holding that does not exist is stored and books nothing
    currency="..."  # optional — The currency of the holding the entitlement is for, as an upper case ISO 4217 code such as USD. Required where no HoldingId is given, and not allowed with one. Together with the instrument and the SubHoldingKeys it names the holding. LUSID does not check that the portfolio has the holding: an entitlement for a holding that does not exist is stored and books nothing
)
```

- [PerpetualProperty](PerpetualProperty.md) — used in `transaction_properties`
- [EntitlementLegRequest](EntitlementLegRequest.md) — used in `legs`
- [PerpetualProperty](PerpetualProperty.md) — used in `sub_holding_keys`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

