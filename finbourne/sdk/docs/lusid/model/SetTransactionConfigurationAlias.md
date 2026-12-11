# SetTransactionConfigurationAlias

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **type** | **str** | Required | *No description available.* |
| **description** | **str** | Required | *No description available.* |
| **transaction_class** | **str** | Required | *No description available.* |
| **transaction_role** | **str** | Required | Available values: None, LongLonger, LongShorter, ShortShorter, Shorter, ShortLonger, Longer, AllRoles. |
| **is_default** | **bool** | Optional | *No description available.* |
| **name** | **str** | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.SetTransactionConfigurationAlias import SetTransactionConfigurationAlias

instance = SetTransactionConfigurationAlias(
    type="...",  # required
    description="...",  # required
    transaction_class="...",  # required
    transaction_role="...",  # required — Available values: None, LongLonger, LongShorter, ShortShorter, Shorter, ShortLonger, Longer, AllRoles.
    is_default=True,  # optional
    name="..."  # optional
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

