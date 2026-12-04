# SetHoldingsForNavTypesResponse

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **successes** | [Dict[str, AdjustHolding]](AdjustHolding.md) | Optional | The NAV types for which holdings were successfully set, keyed by NAV type code. |
| **failed** | [Dict[str, ErrorDetail]](ErrorDetail.md) | Optional | The NAV types for which set holdings failed, keyed by NAV type code, with the reason for each failure. |
| **links** | [List[Link]](Link.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.SetHoldingsForNavTypesResponse import SetHoldingsForNavTypesResponse

instance = SetHoldingsForNavTypesResponse(
    successes=AdjustHolding(...),  # optional — The NAV types for which holdings were successfully set, keyed by NAV type code.
    failed=ErrorDetail(...),  # optional — The NAV types for which set holdings failed, keyed by NAV type code, with the reason for each failure.
    links=[]  # optional
)
```


## Related Models

- [AdjustHolding](AdjustHolding.md) — used in `successes`
- [ErrorDetail](ErrorDetail.md) — used in `failed`
- [Link](Link.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

