# AllocationEventRefundPayment

One payment of a refund owed to an investor record on a booked capital call, as recorded.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **investor_record_id** | **str** | Optional | The investor record the refund is paid to. |
| **amount** | **float** | Optional | The amount paid, in the event currency. Must be positive, no finer than the currency&#39;s minor unit, and no more than the refund still payable to the investor record on the event. |
| **paid_date** | **datetime** | Optional | The date the cash was paid out. Not before the receipt that created the refund payable, and not in a closed period (a Final or Candidate valuation point ending on or after it). |
| **reference** | **str** | Optional | The caller&#39;s reference for the payment, for instance a payment instruction id. Posting the same reference again returns the event unchanged and writes nothing. |
| **posting_id** | **str** | Optional | The identifier of the fund-side posting the payment was written under. |
| **stands** | **bool** | Optional | Whether the payment still stands. False once it has been reversed: the refund is then owed again. |
| **commitment_line_id** | **str** | Optional | The commitment line whose refund the payment paid. |
| **reversed_on** | **datetime** | Optional | The date the payment&#39;s reversal was posted at, when it has been reversed. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AllocationEventRefundPayment import AllocationEventRefundPayment

instance = AllocationEventRefundPayment(
    investor_record_id="...",  # optional — The investor record the refund is paid to.
    amount=0.0,  # optional — The amount paid, in the event currency. Must be positive, no finer than the currency&#39;s minor unit, and no more than the refund still payable to the investor record on the event.
    paid_date=datetime.now(),  # optional — The date the cash was paid out. Not before the receipt that created the refund payable, and not in a closed period (a Final or Candidate valuation point ending on or after it).
    reference="...",  # optional — The caller&#39;s reference for the payment, for instance a payment instruction id. Posting the same reference again returns the event unchanged and writes nothing.
    posting_id="...",  # optional — The identifier of the fund-side posting the payment was written under.
    stands=True,  # optional — Whether the payment still stands. False once it has been reversed: the refund is then owed again.
    commitment_line_id="...",  # optional — The commitment line whose refund the payment paid.
    reversed_on=datetime.now()  # optional — The date the payment&#39;s reversal was posted at, when it has been reversed.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

