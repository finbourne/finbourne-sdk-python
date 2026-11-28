# ComplianceRulePortfolioResult

A rule's result for one portfolio it was assigned to.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **portfolio** | [ComplianceRuleResultPortfolioDetail](ComplianceRuleResultPortfolioDetail.md) | Required | *No description available.* |
| **status** | **str** | Required | *No description available.* |
| **group_counts** | [ComplianceBreakdownGroupCounts](ComplianceBreakdownGroupCounts.md) | Required | *No description available.* |
| **group_ids** | **List[int]** | Required | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ComplianceRulePortfolioResult import ComplianceRulePortfolioResult

instance = ComplianceRulePortfolioResult(
    portfolio=ComplianceRuleResultPortfolioDetail(...),  # required
    status="...",  # required
    group_counts=ComplianceBreakdownGroupCounts(...),  # required
    group_ids=  # required
)
```


## Related Models

- [ComplianceRuleResultPortfolioDetail](ComplianceRuleResultPortfolioDetail.md)
- [ComplianceBreakdownGroupCounts](ComplianceBreakdownGroupCounts.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

