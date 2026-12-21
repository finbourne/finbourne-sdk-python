# RealisedGainLossWashSale

The US wash sale figures the engine worked for a realised-gain/loss leg of a portfolio elected into the  UsWashSales loss deferral regime: the loss disallowed and the loss that stands, the tax cost and the tax gain  or loss, whether the figures can still change, and the parts of the leg with their holding period and the  shares that replaced them. The leg's own cost and realised figures are the book figures and are not changed.  All amounts are in the portfolio currency.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **disallowed_loss** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **allowed_loss** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **adjustment_released** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **tax_cost** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **tax_gain_loss** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **status** | **str** | Optional | Available values: Final, Provisional. |
| **parts** | [List[RealisedGainLossWashSalePart]](RealisedGainLossWashSalePart.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RealisedGainLossWashSale import RealisedGainLossWashSale

instance = RealisedGainLossWashSale(
    disallowed_loss=CurrencyAndAmount(...),  # optional
    allowed_loss=CurrencyAndAmount(...),  # optional
    adjustment_released=CurrencyAndAmount(...),  # optional
    tax_cost=CurrencyAndAmount(...),  # optional
    tax_gain_loss=CurrencyAndAmount(...),  # optional
    status="...",  # optional — Available values: Final, Provisional.
    parts=[]  # optional
)
```


## Related Models

- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [RealisedGainLossWashSalePart](RealisedGainLossWashSalePart.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

