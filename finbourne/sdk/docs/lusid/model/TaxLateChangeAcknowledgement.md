# TaxLateChangeAcknowledgement

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **impact_digest** | **str** | Required | The digest of the late changes that were acknowledged. |
| **acknowledged_at** | **datetime** | Required | The asAt the late changes were acknowledged at. |
| **user_id** | **str** | Required | The user who acknowledged the late changes. |
| **reason** | **str** | Optional | The reason given for the acknowledgement. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxLateChangeAcknowledgement import TaxLateChangeAcknowledgement

instance = TaxLateChangeAcknowledgement(
    impact_digest="...",  # required — The digest of the late changes that were acknowledged.
    acknowledged_at=datetime.now(),  # required — The asAt the late changes were acknowledged at.
    user_id="...",  # required — The user who acknowledged the late changes.
    reason="..."  # optional — The reason given for the acknowledgement.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

