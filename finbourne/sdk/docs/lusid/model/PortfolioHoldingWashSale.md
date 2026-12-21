# PortfolioHoldingWashSale

What a holding of a portfolio elected into the UsWashSales loss deferral regime carries for tax beside its  book figures: the disallowed losses sitting in its shares, its tax cost, and the date the holding period of  those shares runs from. The holding's own cost and purchase date are not changed. All amounts are in the  portfolio currency.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **adjustment** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **tax_cost** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **adjusted_units** | **float** | Optional | *No description available.* |
| **adjusted_holding_start_date** | **datetime** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PortfolioHoldingWashSale import PortfolioHoldingWashSale

instance = PortfolioHoldingWashSale(
    adjustment=CurrencyAndAmount(...),  # optional
    tax_cost=CurrencyAndAmount(...),  # optional
    adjusted_units=0.0,  # optional
    adjusted_holding_start_date=datetime.now()  # optional
)
```


## Related Models

- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

