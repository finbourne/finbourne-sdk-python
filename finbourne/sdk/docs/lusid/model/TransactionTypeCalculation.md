# TransactionTypeCalculation

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **type** | **str** | Required | The type of calculation to perform |
| **side** | **str** | Optional | The side to which the calculation is applied. For a PriceComponents calculation, the optional gross side: the residual is that side&#39;s amount less the total of the price components. Omit it when the type has no residual, such as a distribution. |
| **formula** | **str** | Optional | The formula used to derive the total consideration amount when it is not provided on the transaction |
| **transaction_fee_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **transaction_fee_capitalisation** | [TransactionFeeCapitalisation](TransactionFeeCapitalisation.md) | Optional | *No description available.* |
| **units** | **str** | Optional | The units the per-unit price component rates are multiplied by. Only valid on PriceComponents calculations. Available values: Transaction (the transaction&#39;s units, the default) or UnitsInIssue (the share class&#39;s units in issue at the valuation point). Available values: Transaction, UnitsInIssue. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TransactionTypeCalculation import TransactionTypeCalculation

instance = TransactionTypeCalculation(
    type="...",  # required — The type of calculation to perform
    side="...",  # optional — The side to which the calculation is applied. For a PriceComponents calculation, the optional gross side: the residual is that side&#39;s amount less the total of the price components. Omit it when the type has no residual, such as a distribution.
    formula="...",  # optional — The formula used to derive the total consideration amount when it is not provided on the transaction
    transaction_fee_id=ResourceId(...),  # optional
    transaction_fee_capitalisation=TransactionFeeCapitalisation(...),  # optional
    units="..."  # optional — The units the per-unit price component rates are multiplied by. Only valid on PriceComponents calculations. Available values: Transaction (the transaction&#39;s units, the default) or UnitsInIssue (the share class&#39;s units in issue at the valuation point). Available values: Transaction, UnitsInIssue.
)
```

- [ResourceId](ResourceId.md)
- [TransactionFeeCapitalisation](TransactionFeeCapitalisation.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

