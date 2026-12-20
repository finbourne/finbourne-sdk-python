# ComplianceRunV3BreakdownGroup

One group of a V3 compliance rule breakdown, its figures, its limits and its items.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **group_key** | **str** | Optional | *No description available.* |
| **group** | **Dict[str, Optional[str]]** | Optional | *No description available.* |
| **outcome** | **str** | Optional | Available values: Success, Warning, Failure, MissingData, Errored. |
| **description** | **str** | Optional | *No description available.* |
| **value** | **float** | Optional | *No description available.* |
| **numerator** | **float** | Optional | *No description available.* |
| **denominator** | **float** | Optional | *No description available.* |
| **limits** | [List[ComplianceRunV3BreakdownLimit]](ComplianceRunV3BreakdownLimit.md) | Optional | *No description available.* |
| **missing_data** | **List[str]** | Optional | *No description available.* |
| **items** | [List[ComplianceRunV3BreakdownItem]](ComplianceRunV3BreakdownItem.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ComplianceRunV3BreakdownGroup import ComplianceRunV3BreakdownGroup

instance = ComplianceRunV3BreakdownGroup(
    group_key="...",  # optional
    group=,  # optional
    outcome="...",  # optional — Available values: Success, Warning, Failure, MissingData, Errored.
    description="...",  # optional
    value=0.0,  # optional
    numerator=0.0,  # optional
    denominator=0.0,  # optional
    limits=[],  # optional
    missing_data=,  # optional
    items=[]  # optional
)
```

- [ComplianceRunV3BreakdownLimit](ComplianceRunV3BreakdownLimit.md)
- [ComplianceRunV3BreakdownItem](ComplianceRunV3BreakdownItem.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

