# AllocationEventNoticeTransfer

The transfer a notice reports, from the leg the partner is on: the other party to the leg, the lines the  interest moves between, the fraction and the terms.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **counterparty_investor_record_id** | **str** | Optional | The investor record on the other side of the leg: the transferor on the transferee&#39;s notice, the transferee on the transferor&#39;s. Absent when the register does not say who holds the source line. |
| **from_line_id** | **str** | Required | The register line the interest moves from. |
| **to_line_id** | **str** | Required | The register line the interest moves to. |
| **fraction** | **float** | Required | The fraction of the source line transferred. |
| **pnl_split** | **str** | Required | How the period&#39;s profit and loss is split around the transfer date: InterimClose or DailyProration. |
| **consideration** | [AllocationEventTransferConsideration](AllocationEventTransferConsideration.md) | Optional | *No description available.* |
| **consent_reference** | **str** | Optional | A reference to the consent obtained for the transfer, when one was. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AllocationEventNoticeTransfer import AllocationEventNoticeTransfer

instance = AllocationEventNoticeTransfer(
    counterparty_investor_record_id="...",  # optional — The investor record on the other side of the leg: the transferor on the transferee&#39;s notice, the transferee on the transferor&#39;s. Absent when the register does not say who holds the source line.
    from_line_id="...",  # required — The register line the interest moves from.
    to_line_id="...",  # required — The register line the interest moves to.
    fraction=0.0,  # required — The fraction of the source line transferred.
    pnl_split="...",  # required — How the period&#39;s profit and loss is split around the transfer date: InterimClose or DailyProration.
    consideration=AllocationEventTransferConsideration(...),  # optional
    consent_reference="..."  # optional — A reference to the consent obtained for the transfer, when one was.
)
```

- [AllocationEventTransferConsideration](AllocationEventTransferConsideration.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

