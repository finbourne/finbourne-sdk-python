# RealisedGainLossWashSaleReplacement

The shares of one acquisition that replaced shares sold at a loss under the US wash sale rule, and the loss  moved into them.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **wash_sale_id** | **str** | Optional | *No description available.* |
| **transaction_id** | **str** | Optional | *No description available.* |
| **tax_lot_id** | **str** | Optional | *No description available.* |
| **acquisition_date** | **datetime** | Optional | *No description available.* |
| **days_from_disposal** | **int** | Optional | *No description available.* |
| **units** | **float** | Optional | *No description available.* |
| **disallowed_loss** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **adjusted_holding_start_date** | **datetime** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RealisedGainLossWashSaleReplacement import RealisedGainLossWashSaleReplacement

instance = RealisedGainLossWashSaleReplacement(
    wash_sale_id="...",  # optional
    transaction_id="...",  # optional
    tax_lot_id="...",  # optional
    acquisition_date=datetime.now(),  # optional
    days_from_disposal=0,  # optional
    units=0.0,  # optional
    disallowed_loss=CurrencyAndAmount(...),  # optional
    adjusted_holding_start_date=datetime.now()  # optional
)
```

- [CurrencyAndAmount](CurrencyAndAmount.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

