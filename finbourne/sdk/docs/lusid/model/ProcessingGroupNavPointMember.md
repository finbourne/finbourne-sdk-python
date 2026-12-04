# ProcessingGroupNavPointMember

A member due at a NAV point: a fund and the code of one of its NAV types.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **fund_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **nav_type_code** | **str** | Optional | The code of the fund&#39;s NAV type the member runs, always a concrete code. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ProcessingGroupNavPointMember import ProcessingGroupNavPointMember

instance = ProcessingGroupNavPointMember(
    fund_id=ResourceId(...),  # optional
    nav_type_code="..."  # optional — The code of the fund&#39;s NAV type the member runs, always a concrete code.
)
```


## Related Models

- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

