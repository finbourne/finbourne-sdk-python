# AllocationEventNoticePartnerLine

One register line a notice's partner was allocated on: the line, the fund whose register holds it, the line's  commitment at the event date and the partner's share landing on it.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **commitment_line_id** | **str** | Required | The identifier of the register line. |
| **fund_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **commitment** | **float** | Required | The line&#39;s committed capital at the event date. |
| **amount** | **float** | Required | The partner&#39;s share of the event landing on the line, signed as the net amount due is. On a transfer, the committed capital moving on the line. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AllocationEventNoticePartnerLine import AllocationEventNoticePartnerLine

instance = AllocationEventNoticePartnerLine(
    commitment_line_id="...",  # required — The identifier of the register line.
    fund_id=ResourceId(...),  # required
    commitment=0.0,  # required — The line&#39;s committed capital at the event date.
    amount=0.0  # required — The partner&#39;s share of the event landing on the line, signed as the net amount due is. On a transfer, the committed capital moving on the line.
)
```

- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

