# CloseComplianceBreachesV3Response

The outcome of closing several compliance breaches: those closed, including any already closed, and those that  could not be closed with the reason.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **values** | [List[ComplianceBreachV3Response]](ComplianceBreachV3Response.md) | Required | *No description available.* |
| **failed** | [Dict[str, ErrorDetail]](ErrorDetail.md) | Required | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.CloseComplianceBreachesV3Response import CloseComplianceBreachesV3Response

instance = CloseComplianceBreachesV3Response(
    values=[],  # required
    failed=ErrorDetail(...)  # required
)
```


## Related Models

- [ComplianceBreachV3Response](ComplianceBreachV3Response.md)
- [ErrorDetail](ErrorDetail.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

