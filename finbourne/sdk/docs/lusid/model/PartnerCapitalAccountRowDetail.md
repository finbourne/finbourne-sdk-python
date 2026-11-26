# PartnerCapitalAccountRowDetail

One labelled part of a capital account row's total: the kind of amount, the allocation event it arose on and its  quarter-, year- and inception-to-date amounts, each already included in the row's own column.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **kind** | **str** | Required | The kind of amount the entry labels: WithholdingTax for tax withheld from a distribution on the partner&#39;s behalf; on the CallCredit row, CallCreditGranted for a credit an equalisation kept for the partner and CallCreditApplied, negative, for the part of it a call drew on. |
| **allocation_event_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **event_date** | **datetime** | Required | The effective date of the allocation event the amount arose on. |
| **qtd** | **float** | Required | The part of the row&#39;s quarter-to-date amount the entry labels; zero when the event falls outside the quarter. |
| **ytd** | **float** | Required | The part of the row&#39;s year-to-date amount the entry labels; zero when the event falls outside the year. |
| **itd** | **float** | Required | The part of the row&#39;s inception-to-date amount the entry labels. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PartnerCapitalAccountRowDetail import PartnerCapitalAccountRowDetail

instance = PartnerCapitalAccountRowDetail(
    kind="...",  # required — The kind of amount the entry labels: WithholdingTax for tax withheld from a distribution on the partner&#39;s behalf; on the CallCredit row, CallCreditGranted for a credit an equalisation kept for the partner and CallCreditApplied, negative, for the part of it a call drew on.
    allocation_event_id=ResourceId(...),  # required
    event_date=datetime.now(),  # required — The effective date of the allocation event the amount arose on.
    qtd=0.0,  # required — The part of the row&#39;s quarter-to-date amount the entry labels; zero when the event falls outside the quarter.
    ytd=0.0,  # required — The part of the row&#39;s year-to-date amount the entry labels; zero when the event falls outside the year.
    itd=0.0  # required — The part of the row&#39;s inception-to-date amount the entry labels.
)
```

- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

