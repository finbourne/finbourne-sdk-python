# RunComplianceV3Request

A request to run one or more V3 compliance rules against one or more individual portfolios, valuing  holdings with the supplied recipe. Each portfolio is evaluated on its own. The pre-trade variant  additionally includes each portfolio's live order flow.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **rule_ids** | [List[ResourceId]](ResourceId.md) | Required | *No description available.* |
| **portfolio_ids** | [List[ResourceId]](ResourceId.md) | Required | *No description available.* |
| **recipe_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **evaluation_effective_at** | **datetime** | Optional | *No description available.* |
| **evaluation_as_at** | **datetime** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RunComplianceV3Request import RunComplianceV3Request

instance = RunComplianceV3Request(
    rule_ids=[],  # required
    portfolio_ids=[],  # required
    recipe_id=ResourceId(...),  # required
    evaluation_effective_at=datetime.now(),  # optional
    evaluation_as_at=datetime.now()  # optional
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

