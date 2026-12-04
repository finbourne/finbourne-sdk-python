# SetHoldingsForNavTypesRequest

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **nav_types** | [List[NavTypeHoldingsRequest]](NavTypeHoldingsRequest.md) | Required | The holdings to set, one entry per NAV type. Each entry names its NAV type and contains the target holdings and optional reconciliation and movement overrides for it. A NAV type may appear only once. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.SetHoldingsForNavTypesRequest import SetHoldingsForNavTypesRequest

instance = SetHoldingsForNavTypesRequest(
    nav_types=[]  # required — The holdings to set, one entry per NAV type. Each entry names its NAV type and contains the target holdings and optional reconciliation and movement overrides for it. A NAV type may appear only once.
)
```


## Related Models

- [NavTypeHoldingsRequest](NavTypeHoldingsRequest.md) — used in `nav_types`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

