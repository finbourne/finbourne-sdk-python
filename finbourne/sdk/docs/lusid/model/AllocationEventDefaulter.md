# AllocationEventDefaulter

One line that defaulted on the call a Default names: what the request asked for and what moved to the defaulted state.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **commitment_line_id** | **str** | Optional | The commitment line that defaulted. It must have been called on the defaulted call, have something outstanding on it, and not be defaulted on it already. |
| **amount** | **float** | Optional | The amount the line defaulted on, in the call currency: above zero and at most what the line still owes on the call. Absent means its whole outstanding. |
| **investor_record_id** | **str** | Optional | The investor record that holds the line, as the call shared it. |
| **defaulted_amount** | **float** | Optional | What moved to the defaulted state on the call&#39;s receivables: still owed by the investor, but no longer counted as capital the fund expects. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AllocationEventDefaulter import AllocationEventDefaulter

instance = AllocationEventDefaulter(
    commitment_line_id="...",  # optional — The commitment line that defaulted. It must have been called on the defaulted call, have something outstanding on it, and not be defaulted on it already.
    amount=0.0,  # optional — The amount the line defaulted on, in the call currency: above zero and at most what the line still owes on the call. Absent means its whole outstanding.
    investor_record_id="...",  # optional — The investor record that holds the line, as the call shared it.
    defaulted_amount=0.0  # optional — What moved to the defaulted state on the call&#39;s receivables: still owed by the investor, but no longer counted as capital the fund expects.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

