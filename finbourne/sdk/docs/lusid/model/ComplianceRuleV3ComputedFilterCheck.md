# ComplianceRuleV3ComputedFilterCheck

The limits a computed filter's measure is checked against: an optional upper limit, an optional lower limit, and the  unit both are expressed in.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **unit** | **str** | Required | Available values: Absolute, Percentage. |
| **upper** | [ComplianceRuleV3CheckLimit](ComplianceRuleV3CheckLimit.md) | Optional | *No description available.* |
| **lower** | [ComplianceRuleV3CheckLimit](ComplianceRuleV3CheckLimit.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ComplianceRuleV3ComputedFilterCheck import ComplianceRuleV3ComputedFilterCheck

instance = ComplianceRuleV3ComputedFilterCheck(
    unit="...",  # required — Available values: Absolute, Percentage.
    upper=ComplianceRuleV3CheckLimit(...),  # optional
    lower=ComplianceRuleV3CheckLimit(...)  # optional
)
```

- [ComplianceRuleV3CheckLimit](ComplianceRuleV3CheckLimit.md)
- [ComplianceRuleV3CheckLimit](ComplianceRuleV3CheckLimit.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

