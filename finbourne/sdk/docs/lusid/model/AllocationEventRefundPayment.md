# AllocationEventRefundPayment

One payment of a refund owed to an investor record on a booked capital call, as recorded.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **investor_record_id** | **str** | Optional | The investor record the refund is paid to. |
| **amount** | **float** | Optional | The amount paid, in the event currency. Must be positive, no finer than the currency&#39;s minor unit, and no more than the refund still payable to the investor record on the event. |
| **paid_date** | **datetime** | Optional | The date the cash was paid out. Not before the receipt that created the refund payable. |
| **reference** | **str** | Optional | The caller&#39;s reference for the payment, for instance a payment instruction id. Posting the same reference again returns the event unchanged and writes nothing. |
| **posting_id** | **str** | Optional | The identifier of the fund-side posting the payment was written under. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AllocationEventRefundPayment import AllocationEventRefundPayment

instance = AllocationEventRefundPayment(
    investor_record_id="...",  # optional — The investor record the refund is paid to.
    amount=0.0,  # optional — The amount paid, in the event currency. Must be positive, no finer than the currency&#39;s minor unit, and no more than the refund still payable to the investor record on the event.
    paid_date=datetime.now(),  # optional — The date the cash was paid out. Not before the receipt that created the refund payable.
    reference="...",  # optional — The caller&#39;s reference for the payment, for instance a payment instruction id. Posting the same reference again returns the event unchanged and writes nothing.
    posting_id="..."  # optional — The identifier of the fund-side posting the payment was written under.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

