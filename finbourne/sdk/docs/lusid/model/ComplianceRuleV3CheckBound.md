# ComplianceRuleV3CheckBound

A single bound of a check: at most one failure limit (hard or soft) and at most one warning limit (hard or soft),  and at least one limit. Breaching a failure limit fails the group and breaching only a warning limit warns it.  Hard and soft do not change the outcome: they tag the breach.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **hard_failure** | [ComplianceRuleV3CheckLimit](ComplianceRuleV3CheckLimit.md) | Optional | *No description available.* |
| **soft_failure** | [ComplianceRuleV3CheckLimit](ComplianceRuleV3CheckLimit.md) | Optional | *No description available.* |
| **hard_warning** | [ComplianceRuleV3CheckLimit](ComplianceRuleV3CheckLimit.md) | Optional | *No description available.* |
| **soft_warning** | [ComplianceRuleV3CheckLimit](ComplianceRuleV3CheckLimit.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ComplianceRuleV3CheckBound import ComplianceRuleV3CheckBound

instance = ComplianceRuleV3CheckBound(
    hard_failure=ComplianceRuleV3CheckLimit(...),  # optional
    soft_failure=ComplianceRuleV3CheckLimit(...),  # optional
    hard_warning=ComplianceRuleV3CheckLimit(...),  # optional
    soft_warning=ComplianceRuleV3CheckLimit(...)  # optional
)
```


## Related Models

- [ComplianceRuleV3CheckLimit](ComplianceRuleV3CheckLimit.md)
- [ComplianceRuleV3CheckLimit](ComplianceRuleV3CheckLimit.md)
- [ComplianceRuleV3CheckLimit](ComplianceRuleV3CheckLimit.md)
- [ComplianceRuleV3CheckLimit](ComplianceRuleV3CheckLimit.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

