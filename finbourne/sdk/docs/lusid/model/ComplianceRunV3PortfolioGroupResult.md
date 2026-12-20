# ComplianceRunV3PortfolioGroupResult

One group of a rule that did not succeed within a saved portfolio result.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **group_key** | **str** | Optional | *No description available.* |
| **outcome** | **str** | Optional | Available values: Success, Warning, Failure, MissingData, Errored. |
| **description** | **str** | Optional | *No description available.* |
| **order_ids** | [List[ResourceId]](ResourceId.md) | Optional | *No description available.* |
| **missing_data** | [List[ComplianceRunV3MissingDataItem]](ComplianceRunV3MissingDataItem.md) | Optional | *No description available.* |
| **missing_data_count** | **int** | Optional | *No description available.* |
| **breached_limit_levels** | **List[str]** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ComplianceRunV3PortfolioGroupResult import ComplianceRunV3PortfolioGroupResult

instance = ComplianceRunV3PortfolioGroupResult(
    group_key="...",  # optional
    outcome="...",  # optional — Available values: Success, Warning, Failure, MissingData, Errored.
    description="...",  # optional
    order_ids=[],  # optional
    missing_data=[],  # optional
    missing_data_count=0,  # optional
    breached_limit_levels=  # optional
)
```

- [ResourceId](ResourceId.md)
- [ComplianceRunV3MissingDataItem](ComplianceRunV3MissingDataItem.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

