# TaxClient

A client of the tax area: a life company, which is a Fund that holds member Funds in a fund structure and is  inside the UK chargeable gains regime.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **display_name** | **str** | Required | The name of the client, which is that of the company&#39;s own Fund. |
| **member_funds** | [List[ResourceId]](ResourceId.md) | Required | The member Funds the company holds that the caller can read, ordered by scope and code. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxClient import TaxClient

instance = TaxClient(
    id=ResourceId(...),  # required
    display_name="...",  # required — The name of the client, which is that of the company&#39;s own Fund.
    member_funds=[]  # required — The member Funds the company holds that the caller can read, ordered by scope and code.
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md) — used in `member_funds`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

