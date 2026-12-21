# RecognisedLotAmortisation

The amortisation one tax lot recognised on a recognition date, on the units it held, in the holding currency and  in the portfolio currency at its cost rate, with the lot's acquisition date and the cost of those units.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **tax_lot_id** | **str** | Optional | *No description available.* |
| **units** | **float** | Optional | *No description available.* |
| **amortisation** | [AmortisationComponents](AmortisationComponents.md) | Optional | *No description available.* |
| **amortisation_portfolio_ccy** | [AmortisationComponents](AmortisationComponents.md) | Optional | *No description available.* |
| **acquisition_date** | **datetime** | Optional | *No description available.* |
| **cost** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **cost_portfolio_ccy** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RecognisedLotAmortisation import RecognisedLotAmortisation

instance = RecognisedLotAmortisation(
    tax_lot_id="...",  # optional
    units=0.0,  # optional
    amortisation=AmortisationComponents(...),  # optional
    amortisation_portfolio_ccy=AmortisationComponents(...),  # optional
    acquisition_date=datetime.now(),  # optional
    cost=CurrencyAndAmount(...),  # optional
    cost_portfolio_ccy=CurrencyAndAmount(...)  # optional
)
```

- [AmortisationComponents](AmortisationComponents.md)
- [AmortisationComponents](AmortisationComponents.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

