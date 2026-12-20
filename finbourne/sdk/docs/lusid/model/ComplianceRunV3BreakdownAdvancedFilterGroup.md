# ComplianceRunV3BreakdownAdvancedFilterGroup

One group of a V3 compliance rule's advanced filter, its figure, and whether its items were kept.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **group** | **Dict[str, Optional[str]]** | Optional | *No description available.* |
| **value** | **float** | Optional | *No description available.* |
| **limits** | [List[ComplianceRunV3BreakdownLimit]](ComplianceRunV3BreakdownLimit.md) | Optional | *No description available.* |
| **kept** | **bool** | Optional | *No description available.* |
| **description** | **str** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ComplianceRunV3BreakdownAdvancedFilterGroup import ComplianceRunV3BreakdownAdvancedFilterGroup

instance = ComplianceRunV3BreakdownAdvancedFilterGroup(
    group=,  # optional
    value=0.0,  # optional
    limits=[],  # optional
    kept=True,  # optional
    description="..."  # optional
)
```

- [ComplianceRunV3BreakdownLimit](ComplianceRunV3BreakdownLimit.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

