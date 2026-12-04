# ComplianceRunV3Info

A saved V3 compliance run: what it was asked to evaluate, where it is in its lifecycle, and the outcome of each  portfolio whose result has been saved.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **run_type** | **str** | Optional | Available values: Standard, Test. |
| **schedule** | **str** | Optional | Available values: PreTrade, PostTrade. |
| **portfolio_ids** | [List[ResourceId]](ResourceId.md) | Optional | *No description available.* |
| **rule_ids** | [List[ResourceId]](ResourceId.md) | Optional | *No description available.* |
| **rule_group_ids** | [List[ResourceId]](ResourceId.md) | Optional | *No description available.* |
| **evaluation_effective_at** | **datetime** | Optional | *No description available.* |
| **evaluation_as_at** | **datetime** | Optional | *No description available.* |
| **default_recipe_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **instigated_at** | **datetime** | Optional | *No description available.* |
| **instigated_by** | **str** | Optional | *No description available.* |
| **completed_at** | **datetime** | Optional | *No description available.* |
| **status** | **str** | Optional | Available values: Pending, Running, Completed, Errored, Incomplete. |
| **status_reason** | **str** | Optional | *No description available.* |
| **portfolio_outcomes** | [List[ComplianceRunV3PortfolioOutcome]](ComplianceRunV3PortfolioOutcome.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ComplianceRunV3Info import ComplianceRunV3Info

instance = ComplianceRunV3Info(
    id=ResourceId(...),  # optional
    run_type="...",  # optional — Available values: Standard, Test.
    schedule="...",  # optional — Available values: PreTrade, PostTrade.
    portfolio_ids=[],  # optional
    rule_ids=[],  # optional
    rule_group_ids=[],  # optional
    evaluation_effective_at=datetime.now(),  # optional
    evaluation_as_at=datetime.now(),  # optional
    default_recipe_id=ResourceId(...),  # optional
    instigated_at=datetime.now(),  # optional
    instigated_by="...",  # optional
    completed_at=datetime.now(),  # optional
    status="...",  # optional — Available values: Pending, Running, Completed, Errored, Incomplete.
    status_reason="...",  # optional
    portfolio_outcomes=[]  # optional
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [ComplianceRunV3PortfolioOutcome](ComplianceRunV3PortfolioOutcome.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

