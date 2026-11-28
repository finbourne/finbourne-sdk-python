# UpsertComplianceRuleGroupV3Request

A request to create or update a standalone V3 compliance rule group.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **name** | **str** | Optional | *No description available.* |
| **description** | **str** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.UpsertComplianceRuleGroupV3Request import UpsertComplianceRuleGroupV3Request

instance = UpsertComplianceRuleGroupV3Request(
    id=ResourceId(...),  # required
    name="...",  # optional
    description="..."  # optional
)
```


## Related Models

- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

