# ComplianceRunV3PortfolioRuleResult

One rule's result within a saved portfolio result.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **rule_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **error_reason** | **str** | Optional | *No description available.* |
| **successful_group_count** | **int** | Optional | *No description available.* |
| **description** | **str** | Optional | *No description available.* |
| **group_results** | [List[ComplianceRunV3PortfolioGroupResult]](ComplianceRunV3PortfolioGroupResult.md) | Optional | *No description available.* |
| **attached_directly** | **bool** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ComplianceRunV3PortfolioRuleResult import ComplianceRunV3PortfolioRuleResult

instance = ComplianceRunV3PortfolioRuleResult(
    rule_id=ResourceId(...),  # optional
    error_reason="...",  # optional
    successful_group_count=0,  # optional
    description="...",  # optional
    group_results=[],  # optional
    attached_directly=True  # optional
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [ComplianceRunV3PortfolioGroupResult](ComplianceRunV3PortfolioGroupResult.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

