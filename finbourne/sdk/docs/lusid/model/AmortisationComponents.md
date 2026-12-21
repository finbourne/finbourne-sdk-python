# AmortisationComponents

An amount of amortisation and the components it falls under: premium, original issue discount, market discount and  acquisition premium. The components add up to the total.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **total** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **premium** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **original_issue_discount** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **market_discount** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **acquisition_premium** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AmortisationComponents import AmortisationComponents

instance = AmortisationComponents(
    total=CurrencyAndAmount(...),  # optional
    premium=CurrencyAndAmount(...),  # optional
    original_issue_discount=CurrencyAndAmount(...),  # optional
    market_discount=CurrencyAndAmount(...),  # optional
    acquisition_premium=CurrencyAndAmount(...)  # optional
)
```


## Related Models

- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

