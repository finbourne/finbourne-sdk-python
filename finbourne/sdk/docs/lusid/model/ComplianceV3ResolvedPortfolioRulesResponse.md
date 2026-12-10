# ComplianceV3ResolvedPortfolioRulesResponse

The V3 compliance rules that apply to a portfolio, each with its definition and how it came to apply.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **portfolio_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **as_at** | **datetime** | Optional | *No description available.* |
| **rules** | [List[ComplianceV3ResolvedPortfolioRule]](ComplianceV3ResolvedPortfolioRule.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ComplianceV3ResolvedPortfolioRulesResponse import ComplianceV3ResolvedPortfolioRulesResponse

instance = ComplianceV3ResolvedPortfolioRulesResponse(
    portfolio_id=ResourceId(...),  # optional
    as_at=datetime.now(),  # optional
    rules=[]  # optional
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [ComplianceV3ResolvedPortfolioRule](ComplianceV3ResolvedPortfolioRule.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

