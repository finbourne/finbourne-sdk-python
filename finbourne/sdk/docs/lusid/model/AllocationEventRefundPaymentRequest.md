# AllocationEventRefundPaymentRequest

The request used to pay out a refund owed to an investor whose receipt against a booked capital call exceeded  what it owed.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **investor_record_id** | **str** | Required | The investor record the refund is paid to. |
| **amount** | **float** | Required | The amount paid, in the event currency. Must be positive, no finer than the currency&#39;s minor unit, and no more than the refund still payable to the investor record on the event. |
| **paid_date** | **datetime** | Required | The date the cash was paid out. Not before the receipt that created the refund payable, and not in a closed period (a Final or Candidate valuation point ending on or after it). |
| **reference** | **str** | Required | The caller&#39;s reference for the payment, for instance a payment instruction id. Posting the same reference again returns the event unchanged and writes nothing. |
| **commitment_line_id** | **str** | Optional | The commitment line whose refund is paid. Optional when only one of the investor record&#39;s lines has a refund owed on the event; required when several do. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AllocationEventRefundPaymentRequest import AllocationEventRefundPaymentRequest

instance = AllocationEventRefundPaymentRequest(
    investor_record_id="...",  # required — The investor record the refund is paid to.
    amount=0.0,  # required — The amount paid, in the event currency. Must be positive, no finer than the currency&#39;s minor unit, and no more than the refund still payable to the investor record on the event.
    paid_date=datetime.now(),  # required — The date the cash was paid out. Not before the receipt that created the refund payable, and not in a closed period (a Final or Candidate valuation point ending on or after it).
    reference="...",  # required — The caller&#39;s reference for the payment, for instance a payment instruction id. Posting the same reference again returns the event unchanged and writes nothing.
    commitment_line_id="..."  # optional — The commitment line whose refund is paid. Optional when only one of the investor record&#39;s lines has a refund owed on the event; required when several do.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

