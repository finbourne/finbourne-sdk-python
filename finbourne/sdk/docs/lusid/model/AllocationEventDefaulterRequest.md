# AllocationEventDefaulterRequest

One line that defaulted on the call a Default names, as a request names it.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **commitment_line_id** | **str** | Required | The commitment line that defaulted. It must have been called on the defaulted call, have something outstanding on it, and not be defaulted on it already. |
| **amount** | **float** | Optional | The amount the line defaulted on, in the call currency: above zero and at most what the line still owes on the call. Absent means its whole outstanding. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AllocationEventDefaulterRequest import AllocationEventDefaulterRequest

instance = AllocationEventDefaulterRequest(
    commitment_line_id="...",  # required — The commitment line that defaulted. It must have been called on the defaulted call, have something outstanding on it, and not be defaulted on it already.
    amount=0.0  # optional — The amount the line defaulted on, in the call currency: above zero and at most what the line still owes on the call. Absent means its whole outstanding.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

