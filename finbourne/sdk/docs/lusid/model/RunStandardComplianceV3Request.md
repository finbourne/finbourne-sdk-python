# RunStandardComplianceV3Request

A request for a Standard run: each of the given portfolios evaluated on its own against the V3 compliance rules  attached to it, valuing holdings with the supplied recipe, and each portfolio's result saved. A PreTrade run also  includes each portfolio's live order flow.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **portfolio_ids** | [List[ResourceId]](ResourceId.md) | Required | *No description available.* |
| **recipe_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **evaluation_effective_at** | **datetime** | Optional | *No description available.* |
| **evaluation_as_at** | **datetime** | Optional | *No description available.* |
| **schedule** | **str** | Required | Available values: PreTrade, PostTrade. |
| **run_scope** | **str** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RunStandardComplianceV3Request import RunStandardComplianceV3Request

instance = RunStandardComplianceV3Request(
    portfolio_ids=[],  # required
    recipe_id=ResourceId(...),  # required
    evaluation_effective_at=datetime.now(),  # optional
    evaluation_as_at=datetime.now(),  # optional
    schedule="...",  # required — Available values: PreTrade, PostTrade.
    run_scope="..."  # optional
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

