# FeeCalculationDetails

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **holdings** | [List[FeeHoldingContribution]](FeeHoldingContribution.md) | Required | The holdings the calculation base selected, with what each contributed to it. Empty when nothing matched. |
| **warnings** | **List[str]** | Required | Warnings raised while resolving the calculation base, such as a filter that matched no holdings or an instrument with no notional exposure, each of which resolved to zero rather than failing. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.FeeCalculationDetails import FeeCalculationDetails

instance = FeeCalculationDetails(
    holdings=[],  # required — The holdings the calculation base selected, with what each contributed to it. Empty when nothing matched.
    warnings=  # required — Warnings raised while resolving the calculation base, such as a filter that matched no holdings or an instrument with no notional exposure, each of which resolved to zero rather than failing.
)
```


## Related Models

- [FeeHoldingContribution](FeeHoldingContribution.md) — used in `holdings`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

