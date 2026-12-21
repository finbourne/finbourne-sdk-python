# AmortisationTakeOnTrueUp

The true-up a reference amortised cost for a tax lot, such as another system's at take-on, makes on its date:  LUSID's amortised cost for the lot less the reference.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **tax_lot_id** | **str** | Optional | *No description available.* |
| **take_on_date** | **datetime** | Optional | *No description available.* |
| **units** | **float** | Optional | *No description available.* |
| **amortised_cost** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **reference_amortised_cost** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **true_up** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **true_up_portfolio_ccy** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AmortisationTakeOnTrueUp import AmortisationTakeOnTrueUp

instance = AmortisationTakeOnTrueUp(
    tax_lot_id="...",  # optional
    take_on_date=datetime.now(),  # optional
    units=0.0,  # optional
    amortised_cost=CurrencyAndAmount(...),  # optional
    reference_amortised_cost=CurrencyAndAmount(...),  # optional
    true_up=CurrencyAndAmount(...),  # optional
    true_up_portfolio_ccy=CurrencyAndAmount(...)  # optional
)
```

- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

