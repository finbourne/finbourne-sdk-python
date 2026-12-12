# WithholdingTaxClaimFutureBooking

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **instruction_id** | **str** | Required | The id of the settlement instruction that is the booking. |
| **kind** | **str** | Required | What the booking is: Receipt for cash, WriteOff for a write-off, or HeldConfirmation for a confirmation of held cash as windfall. Available values: Receipt, WriteOff, HeldConfirmation. |
| **amount** | **float** | Optional | The booked amount in the claim currency, with the sign of the instruction. Null when a receipt in another currency states no amount in the claim currency. |
| **var_date** | **datetime** | Required | The actual settlement datetime of the booking. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.WithholdingTaxClaimFutureBooking import WithholdingTaxClaimFutureBooking

instance = WithholdingTaxClaimFutureBooking(
    instruction_id="...",  # required — The id of the settlement instruction that is the booking.
    kind="...",  # required — What the booking is: Receipt for cash, WriteOff for a write-off, or HeldConfirmation for a confirmation of held cash as windfall. Available values: Receipt, WriteOff, HeldConfirmation.
    amount=0.0,  # optional — The booked amount in the claim currency, with the sign of the instruction. Null when a receipt in another currency states no amount in the claim currency.
    var_date=datetime.now()  # required — The actual settlement datetime of the booking.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

