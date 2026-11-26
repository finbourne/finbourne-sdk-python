# AggregateMatchingRule

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **rule_name** | **str** | Required | The reference name of the rule. |
| **left_formula** | **str** | Required | Derivation formula evaluated against the left side of the reconciliation. |
| **left_operation** | **str** | Required | Group-level operation applied to the left side&#39;s per-item values during reconciliation. Sum adds up decimal values. UniformValue requires all items on the side to carry the same value of any type, and compares it with the other side&#39;s value. UniformValue must be used on both sides or on neither. Available values: Sum, UniformValue. |
| **right_formula** | **str** | Required | Derivation formula evaluated against the right side of the reconciliation. |
| **right_operation** | **str** | Required | Group-level operation applied to the right side&#39;s per-item values during reconciliation. Sum adds up decimal values. UniformValue requires all items on the side to carry the same value of any type, and compares it with the other side&#39;s value. UniformValue must be used on both sides or on neither. Available values: Sum, UniformValue. |
| **is_case_sensitive** | **bool** | Optional | Whether the comparison of a string rule is case sensitive. Optional, defaults to false. Only a rule whose values are strings can declare it. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AggregateMatchingRule import AggregateMatchingRule

instance = AggregateMatchingRule(
    rule_name="...",  # required — The reference name of the rule.
    left_formula="...",  # required — Derivation formula evaluated against the left side of the reconciliation.
    left_operation="...",  # required — Group-level operation applied to the left side&#39;s per-item values during reconciliation. Sum adds up decimal values. UniformValue requires all items on the side to carry the same value of any type, and compares it with the other side&#39;s value. UniformValue must be used on both sides or on neither. Available values: Sum, UniformValue.
    right_formula="...",  # required — Derivation formula evaluated against the right side of the reconciliation.
    right_operation="...",  # required — Group-level operation applied to the right side&#39;s per-item values during reconciliation. Sum adds up decimal values. UniformValue requires all items on the side to carry the same value of any type, and compares it with the other side&#39;s value. UniformValue must be used on both sides or on neither. Available values: Sum, UniformValue.
    is_case_sensitive=True  # optional — Whether the comparison of a string rule is case sensitive. Optional, defaults to false. Only a rule whose values are strings can declare it.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

