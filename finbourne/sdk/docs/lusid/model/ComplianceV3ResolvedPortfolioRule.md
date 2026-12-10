# ComplianceV3ResolvedPortfolioRule

A V3 compliance rule that applies to a portfolio, and how it came to apply.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **rule** | [ComplianceRuleV3Response](ComplianceRuleV3Response.md) | Optional | *No description available.* |
| **source** | **str** | Optional | Available values: Direct. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ComplianceV3ResolvedPortfolioRule import ComplianceV3ResolvedPortfolioRule

instance = ComplianceV3ResolvedPortfolioRule(
    rule=ComplianceRuleV3Response(...),  # optional
    source="..."  # optional — Available values: Direct.
)
```


## Related Models

- [ComplianceRuleV3Response](ComplianceRuleV3Response.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

