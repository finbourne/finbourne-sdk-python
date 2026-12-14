# RotateAttachingKeyRequest

Request body for replacing the Attaching Key on a cell that is already Attached to a parent admin domain. The parent admin domain is unchanged.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **pat** | **str** | Required | The new Attaching Key issued by the parent admin portal. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.identity.models.RotateAttachingKeyRequest import RotateAttachingKeyRequest

instance = RotateAttachingKeyRequest(
    pat="..."  # required — The new Attaching Key issued by the parent admin portal.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

