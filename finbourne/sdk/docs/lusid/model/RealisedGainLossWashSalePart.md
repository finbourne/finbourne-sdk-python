# RealisedGainLossWashSalePart

The shares of a realised-gain/loss leg that carried one wash sale adjustment and one holding period. A leg has  one part unless the tax lot it closed held shares that replaced an earlier loss beside shares that did not.  All amounts are in the portfolio currency.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **units** | **float** | Optional | *No description available.* |
| **proceeds** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **book_cost** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **adjustment_released** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **released_wash_sale_id** | **str** | Optional | *No description available.* |
| **tax_cost** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **disallowed_loss** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **allowed_loss** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **tax_gain_loss** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **adjusted_holding_start_date** | **datetime** | Optional | *No description available.* |
| **term** | **str** | Optional | Available values: Short, Long. |
| **status** | **str** | Optional | Available values: Final, Provisional. |
| **replacements** | [List[RealisedGainLossWashSaleReplacement]](RealisedGainLossWashSaleReplacement.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RealisedGainLossWashSalePart import RealisedGainLossWashSalePart

instance = RealisedGainLossWashSalePart(
    units=0.0,  # optional
    proceeds=CurrencyAndAmount(...),  # optional
    book_cost=CurrencyAndAmount(...),  # optional
    adjustment_released=CurrencyAndAmount(...),  # optional
    released_wash_sale_id="...",  # optional
    tax_cost=CurrencyAndAmount(...),  # optional
    disallowed_loss=CurrencyAndAmount(...),  # optional
    allowed_loss=CurrencyAndAmount(...),  # optional
    tax_gain_loss=CurrencyAndAmount(...),  # optional
    adjusted_holding_start_date=datetime.now(),  # optional
    term="...",  # optional — Available values: Short, Long.
    status="...",  # optional — Available values: Final, Provisional.
    replacements=[]  # optional
)
```

- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [RealisedGainLossWashSaleReplacement](RealisedGainLossWashSaleReplacement.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

