# DetachParentCellRequest

Request body for detaching the cell from its parent. The first call with `Confirm=false` moves the cell to `Detaching`; the second call with `Confirm=true` performs the detach.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **confirm** | **bool** | Optional | False to mark the cell as &#x60;Detaching&#x60;; true to execute the detach. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.identity.models.DetachParentCellRequest import DetachParentCellRequest

instance = DetachParentCellRequest(
    confirm=True  # optional — False to mark the cell as &#x60;Detaching&#x60;; true to execute the detach.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

