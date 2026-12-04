# CollateralSubstitution

A swap of collateral already posted for cheaper free collateral under one margin item: what to take back and what  to post in its place, with the daily cost before and after. Delivery never covers less than the recall. An item  the pass found no swap for is listed with the reason. Amounts are in the agreement's base currency.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **run_id** | **str** | Required | The run whose allocation pass made the substitution. Filterable. |
| **outcome** | **str** | Required | What the pass found: Swapped, NoPostedCollateral, NoFreeInventory, NoCheaperCollateral or BelowMinimum. Filterable. |
| **inventory_source** | **str** | Required | Where the holdings were read from: RunStore for the proposal the run made. |
| **as_at** | **datetime** | Required | The asAt the holdings and terms were read at. |
| **agreement_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **item** | **str** | Optional | The margin item the collateral is posted against. Filterable. |
| **counterparty** | [CounterpartyIdentifier](CounterpartyIdentifier.md) | Optional | *No description available.* |
| **business_date** | **datetime** | Optional | The business date of the item&#39;s call, which a transaction for a line trades on. |
| **margin_account** | **str** | Optional | The code of the custodian account the item names for collateral we post, which a recall moves assets out of and a delivery moves them into. Null when the item names none. |
| **base_currency** | **str** | Required | The agreement&#39;s base currency, which every amount is in. |
| **substituted_value** | **float** | Required | The collateral value taken back, which the delivery replaces. Filterable. |
| **carry_before_per_day** | **float** | Required | What the collateral posted under the item costs the fund a day before the swap, in the base currency. Filterable. |
| **carry_after_per_day** | **float** | Required | What the collateral posted under the item costs a day after the swap, in the base currency. Filterable. |
| **saving_per_day** | **float** | Required | What the swap saves a day: the carry before less the carry after. Zero when there is no swap. Filterable. |
| **recall** | [List[CollateralAllocationLine]](CollateralAllocationLine.md) | Required | The posted assets to take back from the margin account, dearest first. |
| **deliver** | [List[CollateralAllocationLine]](CollateralAllocationLine.md) | Required | The free assets to post in their place, cheapest first. Together they cover at least the value recalled. |
| **posted_excluded** | [List[CollateralAllocationLine]](CollateralAllocationLine.md) | Required | Posted assets the swap could not consider, each with the constraint it failed. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.CollateralSubstitution import CollateralSubstitution

instance = CollateralSubstitution(
    run_id="...",  # required — The run whose allocation pass made the substitution. Filterable.
    outcome="...",  # required — What the pass found: Swapped, NoPostedCollateral, NoFreeInventory, NoCheaperCollateral or BelowMinimum. Filterable.
    inventory_source="...",  # required — Where the holdings were read from: RunStore for the proposal the run made.
    as_at=datetime.now(),  # required — The asAt the holdings and terms were read at.
    agreement_id=ResourceId(...),  # optional
    item="...",  # optional — The margin item the collateral is posted against. Filterable.
    counterparty=CounterpartyIdentifier(...),  # optional
    business_date=datetime.now(),  # optional — The business date of the item&#39;s call, which a transaction for a line trades on.
    margin_account="...",  # optional — The code of the custodian account the item names for collateral we post, which a recall moves assets out of and a delivery moves them into. Null when the item names none.
    base_currency="...",  # required — The agreement&#39;s base currency, which every amount is in.
    substituted_value=0.0,  # required — The collateral value taken back, which the delivery replaces. Filterable.
    carry_before_per_day=0.0,  # required — What the collateral posted under the item costs the fund a day before the swap, in the base currency. Filterable.
    carry_after_per_day=0.0,  # required — What the collateral posted under the item costs a day after the swap, in the base currency. Filterable.
    saving_per_day=0.0,  # required — What the swap saves a day: the carry before less the carry after. Zero when there is no swap. Filterable.
    recall=[],  # required — The posted assets to take back from the margin account, dearest first.
    deliver=[],  # required — The free assets to post in their place, cheapest first. Together they cover at least the value recalled.
    posted_excluded=[]  # required — Posted assets the swap could not consider, each with the constraint it failed.
)
```

- [ResourceId](ResourceId.md)
- [CounterpartyIdentifier](CounterpartyIdentifier.md)
- [CollateralAllocationLine](CollateralAllocationLine.md) — used in `recall`
- [CollateralAllocationLine](CollateralAllocationLine.md) — used in `deliver`
- [CollateralAllocationLine](CollateralAllocationLine.md) — used in `posted_excluded`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

