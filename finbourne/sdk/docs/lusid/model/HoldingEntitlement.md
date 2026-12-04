# HoldingEntitlement

What one holding receives under a corporate action, in the client's own figures.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **holding_entitlement_id** | **str** | Optional | The unique identifier of the entitlement within the portfolio. It is included in the identifiers of the transactions the entitlement produces and must not contain &#39;-&#39; |
| **portfolio_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **holding_id** | **int** | Optional | The id of the holding the entitlement is for, as the holdings endpoints report it |
| **instrument_scope** | **str** | Optional | The scope of the holding&#39;s instrument |
| **instrument_id** | **str** | Optional | The LUSID instrument identifier of the holding&#39;s instrument |
| **ex_date** | **datetime** | Optional | The date the entitlement is booked at. Must be in UTC |
| **payment_date** | **datetime** | Optional | The date the entitlement&#39;s transactions settle. Must be in UTC and not before the ex date |
| **announcement_date** | **datetime** | Optional | The date the corporate action was announced. Optional; must be in UTC and not after the ex date |
| **record_date** | **datetime** | Optional | The date on which holders are recorded as entitled. Optional; must be in UTC and not after the payment date |
| **description** | **str** | Optional | A description of the entitlement |
| **parent_units_retained** | **float** | Optional | The units of the parent holding that the holder keeps. The remainder of the holding leaves the parent. Cannot be given with ParentUnitsDelivered |
| **parent_units_delivered** | **float** | Optional | The units of the parent holding that leave it. The alternative to ParentUnitsRetained. Where neither is given, no units leave the parent |
| **parent_cost_adjustment** | **float** | Optional | A signed adjustment to the parent holding&#39;s cost, apportioned across its tax lots. Used where cost moves with no child position and no cash |
| **parent_lot_selection** | **str** | Optional | How the parent&#39;s units leave its tax lots when they are realised. ProRata takes units from every lot in proportion to its units. PortfolioSalesRule takes them by the portfolio&#39;s accounting method. A departure at book value is always pro rata. Where PortfolioSalesRule is given with a leg that realises at an amount and a relief of the parent&#39;s cost, through a carried cost fraction or a parent cost adjustment, no transactions are booked for a holding whose lots carry their cost at different rates to the portfolio currency. The default is ProRata |
| **child_lot_treatment** | **str** | Optional | The tax lots of a position that carries the parent&#39;s cost, from a CarryCost or ReceiveAndSell leg. RetainLots gives one lot for each parent lot, with that lot&#39;s purchase date. NewLot gives one lot with the ex date as its purchase date. The default is RetainLots. A ParentLotSelection of PortfolioSalesRule requires NewLot |
| **capital_adjustment_spread** | **str** | Optional | How a return of capital and income reclassified as capital are spread across the parent&#39;s tax lots. ByCost spreads by each lot&#39;s cost, and ByUnits by each lot&#39;s units. The default is ByCost |
| **transaction_properties** | [Dict[str, PerpetualProperty]](PerpetualProperty.md) | Optional | The transaction properties to set on every transaction the entitlement books, at most 100. Each must be in the Transaction domain. A value given here replaces the value the transaction template gives for the same property, and a leg&#39;s value replaces it on the transactions of that leg. A property that is a sub-holding key of the portfolio cannot be given |
| **legs** | [List[EntitlementLeg]](EntitlementLeg.md) | Optional | The child positions and cash movements the corporate action produces for this holding, at most 100. May be empty where the entitlement only adjusts the parent&#39;s cost |
| **version** | [Version](Version.md) | Optional | *No description available.* |
| **href** | **str** | Optional | The uri for this version of this entitlement |
| **links** | [List[Link]](Link.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.HoldingEntitlement import HoldingEntitlement

instance = HoldingEntitlement(
    holding_entitlement_id="...",  # optional — The unique identifier of the entitlement within the portfolio. It is included in the identifiers of the transactions the entitlement produces and must not contain &#39;-&#39;
    portfolio_id=ResourceId(...),  # optional
    holding_id=0,  # optional — The id of the holding the entitlement is for, as the holdings endpoints report it
    instrument_scope="...",  # optional — The scope of the holding&#39;s instrument
    instrument_id="...",  # optional — The LUSID instrument identifier of the holding&#39;s instrument
    ex_date=datetime.now(),  # optional — The date the entitlement is booked at. Must be in UTC
    payment_date=datetime.now(),  # optional — The date the entitlement&#39;s transactions settle. Must be in UTC and not before the ex date
    announcement_date=datetime.now(),  # optional — The date the corporate action was announced. Optional; must be in UTC and not after the ex date
    record_date=datetime.now(),  # optional — The date on which holders are recorded as entitled. Optional; must be in UTC and not after the payment date
    description="...",  # optional — A description of the entitlement
    parent_units_retained=0.0,  # optional — The units of the parent holding that the holder keeps. The remainder of the holding leaves the parent. Cannot be given with ParentUnitsDelivered
    parent_units_delivered=0.0,  # optional — The units of the parent holding that leave it. The alternative to ParentUnitsRetained. Where neither is given, no units leave the parent
    parent_cost_adjustment=0.0,  # optional — A signed adjustment to the parent holding&#39;s cost, apportioned across its tax lots. Used where cost moves with no child position and no cash
    parent_lot_selection="...",  # optional — How the parent&#39;s units leave its tax lots when they are realised. ProRata takes units from every lot in proportion to its units. PortfolioSalesRule takes them by the portfolio&#39;s accounting method. A departure at book value is always pro rata. Where PortfolioSalesRule is given with a leg that realises at an amount and a relief of the parent&#39;s cost, through a carried cost fraction or a parent cost adjustment, no transactions are booked for a holding whose lots carry their cost at different rates to the portfolio currency. The default is ProRata
    child_lot_treatment="...",  # optional — The tax lots of a position that carries the parent&#39;s cost, from a CarryCost or ReceiveAndSell leg. RetainLots gives one lot for each parent lot, with that lot&#39;s purchase date. NewLot gives one lot with the ex date as its purchase date. The default is RetainLots. A ParentLotSelection of PortfolioSalesRule requires NewLot
    capital_adjustment_spread="...",  # optional — How a return of capital and income reclassified as capital are spread across the parent&#39;s tax lots. ByCost spreads by each lot&#39;s cost, and ByUnits by each lot&#39;s units. The default is ByCost
    transaction_properties=PerpetualProperty(...),  # optional — The transaction properties to set on every transaction the entitlement books, at most 100. Each must be in the Transaction domain. A value given here replaces the value the transaction template gives for the same property, and a leg&#39;s value replaces it on the transactions of that leg. A property that is a sub-holding key of the portfolio cannot be given
    legs=[],  # optional — The child positions and cash movements the corporate action produces for this holding, at most 100. May be empty where the entitlement only adjusts the parent&#39;s cost
    version=Version(...),  # optional
    href="...",  # optional — The uri for this version of this entitlement
    links=[]  # optional
)
```

- [ResourceId](ResourceId.md)
- [PerpetualProperty](PerpetualProperty.md) — used in `transaction_properties`
- [EntitlementLeg](EntitlementLeg.md) — used in `legs`
- [Version](Version.md)
- [Link](Link.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

