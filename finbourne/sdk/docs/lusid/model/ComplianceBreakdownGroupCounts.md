# ComplianceBreakdownGroupCounts

The number of a rule's breakdown groups measured on a portfolio, by status.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **passed** | **int** | Required | *No description available.* |
| **warning** | **int** | Required | *No description available.* |
| **failed** | **int** | Required | *No description available.* |
| **missing_data** | **int** | Required | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ComplianceBreakdownGroupCounts import ComplianceBreakdownGroupCounts

instance = ComplianceBreakdownGroupCounts(
    passed=0,  # required
    warning=0,  # required
    failed=0,  # required
    missing_data=0  # required
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

