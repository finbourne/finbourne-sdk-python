# ComplianceRunV3BreakdownLimit

One threshold on one side of a V3 compliance rule's check, and whether a value is within it.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **level** | **str** | Optional | Available values: HardFailure, SoftFailure, HardWarning, SoftWarning. |
| **side** | **str** | Optional | Available values: Upper, Lower. |
| **value** | **float** | Optional | *No description available.* |
| **inclusive** | **bool** | Optional | *No description available.* |
| **source** | **str** | Optional | *No description available.* |
| **within_limit** | **bool** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ComplianceRunV3BreakdownLimit import ComplianceRunV3BreakdownLimit

instance = ComplianceRunV3BreakdownLimit(
    level="...",  # optional — Available values: HardFailure, SoftFailure, HardWarning, SoftWarning.
    side="...",  # optional — Available values: Upper, Lower.
    value=0.0,  # optional
    inclusive=True,  # optional
    source="...",  # optional
    within_limit=True  # optional
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

