# ComplianceV3PortfolioAssignmentResponse

The V3 compliance rules attached to a portfolio.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **portfolio_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **rule_ids** | [List[ResourceId]](ResourceId.md) | Optional | *No description available.* |
| **as_at** | **datetime** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ComplianceV3PortfolioAssignmentResponse import ComplianceV3PortfolioAssignmentResponse

instance = ComplianceV3PortfolioAssignmentResponse(
    portfolio_id=ResourceId(...),  # optional
    rule_ids=[],  # optional
    as_at=datetime.now()  # optional
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

