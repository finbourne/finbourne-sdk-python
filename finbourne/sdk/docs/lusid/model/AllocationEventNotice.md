# AllocationEventNotice

A capital call or distribution notice for one partner on an allocation event: the lines allocated to the  partner, the net amount due, the partner's unfunded commitment rolled through the event, cumulative balances  for the partner and the general partner, and a DRAFT watermark while the event is not yet booked.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **fund** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **event** | [AllocationEventNoticeEvent](AllocationEventNoticeEvent.md) | Required | *No description available.* |
| **partner** | [AllocationEventNoticePartner](AllocationEventNoticePartner.md) | Required | *No description available.* |
| **currency** | **str** | Required | The currency the notice amounts are expressed in. |
| **lines** | [List[AllocationEventNoticeLine]](AllocationEventNoticeLine.md) | Required | The notice lines, one per component of the partner&#39;s allocation. Tax withheld from a distribution on the partner&#39;s behalf is its own line, under the Distribution: Withholding Tax transaction type, as part of what is distributed. |
| **net_amount_due** | **float** | Required | The net amount due, positive when the partner pays the fund and negative when the fund pays the partner. On a distribution it is what the partner is paid: the lines less any tax withheld on the partner&#39;s behalf. |
| **tax_withheld** | **float** | Required | Tax withheld from the distribution on the partner&#39;s behalf: distributed to the partner but paid to the tax authority rather than to them, so it is not in the net amount due. Zero when nothing was withheld. |
| **unfunded_reconciliation** | [AllocationEventNoticeUnfundedReconciliation](AllocationEventNoticeUnfundedReconciliation.md) | Required | *No description available.* |
| **cumulative** | [AllocationEventNoticeCumulative](AllocationEventNoticeCumulative.md) | Required | *No description available.* |
| **gp_column** | [AllocationEventNoticeCumulative](AllocationEventNoticeCumulative.md) | Optional | *No description available.* |
| **wire** | [AllocationEventNoticeWire](AllocationEventNoticeWire.md) | Optional | *No description available.* |
| **payment_hold** | [AllocationPaymentHold](AllocationPaymentHold.md) | Optional | *No description available.* |
| **transfer** | [AllocationEventNoticeTransfer](AllocationEventNoticeTransfer.md) | Optional | *No description available.* |
| **watermark** | **str** | Optional | DRAFT until the allocation event is booked, otherwise null. |
| **call_credit_applied** | **float** | Optional | The call credit an earlier equalisation kept for the partner that this call draws on, as a positive amount. The lines show the partner&#39;s gross share; the net amount due is that share less the credit applied. Zero when no credit was applied. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AllocationEventNotice import AllocationEventNotice

instance = AllocationEventNotice(
    fund=ResourceId(...),  # required
    event=AllocationEventNoticeEvent(...),  # required
    partner=AllocationEventNoticePartner(...),  # required
    currency="...",  # required — The currency the notice amounts are expressed in.
    lines=[],  # required — The notice lines, one per component of the partner&#39;s allocation. Tax withheld from a distribution on the partner&#39;s behalf is its own line, under the Distribution: Withholding Tax transaction type, as part of what is distributed.
    net_amount_due=0.0,  # required — The net amount due, positive when the partner pays the fund and negative when the fund pays the partner. On a distribution it is what the partner is paid: the lines less any tax withheld on the partner&#39;s behalf.
    tax_withheld=0.0,  # required — Tax withheld from the distribution on the partner&#39;s behalf: distributed to the partner but paid to the tax authority rather than to them, so it is not in the net amount due. Zero when nothing was withheld.
    unfunded_reconciliation=AllocationEventNoticeUnfundedReconciliation(...),  # required
    cumulative=AllocationEventNoticeCumulative(...),  # required
    gp_column=AllocationEventNoticeCumulative(...),  # optional
    wire=AllocationEventNoticeWire(...),  # optional
    payment_hold=AllocationPaymentHold(...),  # optional
    transfer=AllocationEventNoticeTransfer(...),  # optional
    watermark="...",  # optional — DRAFT until the allocation event is booked, otherwise null.
    call_credit_applied=0.0  # optional — The call credit an earlier equalisation kept for the partner that this call draws on, as a positive amount. The lines show the partner&#39;s gross share; the net amount due is that share less the credit applied. Zero when no credit was applied.
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [AllocationEventNoticeEvent](AllocationEventNoticeEvent.md)
- [AllocationEventNoticePartner](AllocationEventNoticePartner.md)
- [AllocationEventNoticeLine](AllocationEventNoticeLine.md) — used in `lines`
- [AllocationEventNoticeUnfundedReconciliation](AllocationEventNoticeUnfundedReconciliation.md)
- [AllocationEventNoticeCumulative](AllocationEventNoticeCumulative.md)
- [AllocationEventNoticeCumulative](AllocationEventNoticeCumulative.md)
- [AllocationEventNoticeWire](AllocationEventNoticeWire.md)
- [AllocationPaymentHold](AllocationPaymentHold.md)
- [AllocationEventNoticeTransfer](AllocationEventNoticeTransfer.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

