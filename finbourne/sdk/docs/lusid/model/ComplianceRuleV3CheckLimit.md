# ComplianceRuleV3CheckLimit

A limit the measured value must not pass: its value, whether a value landing exactly on it satisfies it, and an  optional property to read the value from.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **value** | **float** | Required | *No description available.* |
| **inclusive** | **bool** | Required | *No description available.* |
| **var_property** | **str** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ComplianceRuleV3CheckLimit import ComplianceRuleV3CheckLimit

instance = ComplianceRuleV3CheckLimit(
    value=0.0,  # required
    inclusive=True,  # required
    var_property="..."  # optional
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

