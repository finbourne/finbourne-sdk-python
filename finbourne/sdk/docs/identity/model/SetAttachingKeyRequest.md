# SetAttachingKeyRequest

Request body for setting the Attaching Key on a child cell. Together the values identify the parent admin domain, this cell as the parent knows it, and the key used to authenticate the attachment.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **pat** | **str** | Required | The Attaching Key issued by the parent admin portal when the cell was registered there. |
| **parent_domain_name** | **str** | Required | The parent admin domain that issued the Attaching Key. Once set, the parent admin domain cannot be changed by later calls. |
| **parent_assigned_cell_id** | **int** | Optional | The identifier the parent admin portal assigned to this cell, shown alongside the Attaching Key. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.identity.models.SetAttachingKeyRequest import SetAttachingKeyRequest

instance = SetAttachingKeyRequest(
    pat="...",  # required — The Attaching Key issued by the parent admin portal when the cell was registered there.
    parent_domain_name="...",  # required — The parent admin domain that issued the Attaching Key. Once set, the parent admin domain cannot be changed by later calls.
    parent_assigned_cell_id=0  # optional — The identifier the parent admin portal assigned to this cell, shown alongside the Attaching Key.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

