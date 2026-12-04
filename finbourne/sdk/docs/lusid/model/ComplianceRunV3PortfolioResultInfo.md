# ComplianceRunV3PortfolioResultInfo

A saved V3 compliance run's result for one portfolio: the portfolio's outcome and the result of each rule  evaluated. It carries the run's type, schedule and evaluation datetimes so results can be searched without the run.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **run_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **portfolio_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **run_type** | **str** | Optional | Available values: Standard, Test. |
| **schedule** | **str** | Optional | Available values: PreTrade, PostTrade. |
| **evaluation_effective_at** | **datetime** | Optional | *No description available.* |
| **evaluation_as_at** | **datetime** | Optional | *No description available.* |
| **instigated_at** | **datetime** | Optional | *No description available.* |
| **outcome** | **str** | Optional | Available values: Success, Warning, Failure, MissingData, Errored. |
| **error_reason** | **str** | Optional | *No description available.* |
| **rule_results** | [List[ComplianceRunV3PortfolioRuleResult]](ComplianceRunV3PortfolioRuleResult.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ComplianceRunV3PortfolioResultInfo import ComplianceRunV3PortfolioResultInfo

instance = ComplianceRunV3PortfolioResultInfo(
    id=ResourceId(...),  # optional
    run_id=ResourceId(...),  # optional
    portfolio_id=ResourceId(...),  # optional
    run_type="...",  # optional — Available values: Standard, Test.
    schedule="...",  # optional — Available values: PreTrade, PostTrade.
    evaluation_effective_at=datetime.now(),  # optional
    evaluation_as_at=datetime.now(),  # optional
    instigated_at=datetime.now(),  # optional
    outcome="...",  # optional — Available values: Success, Warning, Failure, MissingData, Errored.
    error_reason="...",  # optional
    rule_results=[]  # optional
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [ComplianceRunV3PortfolioRuleResult](ComplianceRunV3PortfolioRuleResult.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

