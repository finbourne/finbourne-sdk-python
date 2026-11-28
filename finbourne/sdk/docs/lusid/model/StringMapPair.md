# StringMapPair

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **source_value** | **str** | Required | The value to map from. Must be unique within the list (case-sensitive). May be an empty string. |
| **target_value** | **str** | Required | The value the sourceValue maps to. May be an empty string. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.StringMapPair import StringMapPair

instance = StringMapPair(
    source_value="...",  # required — The value to map from. Must be unique within the list (case-sensitive). May be an empty string.
    target_value="..."  # required — The value the sourceValue maps to. May be an empty string.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

