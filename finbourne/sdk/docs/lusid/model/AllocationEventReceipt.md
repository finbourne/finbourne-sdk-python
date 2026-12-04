# AllocationEventReceipt

One receipt of cash against a booked capital call, as recorded.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **investor_record_id** | **str** | Optional | The investor record the cash came from. |
| **amount** | **float** | Optional | The cash received, in the event currency after any FX conversion. |
| **receipt_date** | **datetime** | Optional | The date the cash was received. |
| **applied** | **float** | Optional | How much of the receipt was applied to what the investor owed. |
| **refund** | **float** | Optional | How much of the receipt exceeded what the investor owed and became a refund payable. |
| **payment_currency** | **str** | Optional | The ISO 4217 code of the currency the cash arrived in, when it differs from the event currency. |
| **payment_fx_rate** | **float** | Optional | The rate the payment was converted at, as units of event currency per unit of payment currency. Required with a payment currency. |
| **fx_difference** | **float** | Optional | The part of the difference between the payment converted at the notice rate and at the payment rate that the fund did not absorb; positive when the rate moved against the fund. Zero without a notice rate. |
| **bank_charge** | **float** | Optional | Any bank charge deducted from the cash before it arrived, in the event currency. |
| **bank_charge_bearer** | **str** | Optional | Who bears the bank charge: Partner leaves it outstanding on the investor, Fund books it as a fund expense. Defaults to the map&#39;s policy. |
| **shortfall_written_off** | **float** | Optional | Any small shortfall within the map&#39;s tolerance that was written off rather than left outstanding. |
| **posting_id** | **str** | Optional | The identifier of the receipt posting on the investor&#39;s line. |
| **settled_line_id** | **str** | Optional | The register line the receipt settled, as the booking posted it. Written by the booking, not by the caller; absent on a receipt recorded before the line was kept. |
| **reference** | **str** | Optional | The caller&#39;s reference the receipt was recorded under, as sent. Absent on a receipt sent without one. |
| **stands** | **bool** | Optional | Whether the receipt still stands. False once it has been reversed, which only a cure is: it then settles nothing. |
| **is_cure** | **bool** | Optional | Whether the receipt cured a defaulted receivable: part of it settled what a Default moved to the defaulted state. |
| **cured** | **float** | Optional | How much of what the receipt applied cured a defaulted receivable; 0 for any other receipt. |
| **reversed_on** | **datetime** | Optional | The date the receipt&#39;s reversal was posted at, when it has been reversed. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AllocationEventReceipt import AllocationEventReceipt

instance = AllocationEventReceipt(
    investor_record_id="...",  # optional — The investor record the cash came from.
    amount=0.0,  # optional — The cash received, in the event currency after any FX conversion.
    receipt_date=datetime.now(),  # optional — The date the cash was received.
    applied=0.0,  # optional — How much of the receipt was applied to what the investor owed.
    refund=0.0,  # optional — How much of the receipt exceeded what the investor owed and became a refund payable.
    payment_currency="...",  # optional — The ISO 4217 code of the currency the cash arrived in, when it differs from the event currency.
    payment_fx_rate=0.0,  # optional — The rate the payment was converted at, as units of event currency per unit of payment currency. Required with a payment currency.
    fx_difference=0.0,  # optional — The part of the difference between the payment converted at the notice rate and at the payment rate that the fund did not absorb; positive when the rate moved against the fund. Zero without a notice rate.
    bank_charge=0.0,  # optional — Any bank charge deducted from the cash before it arrived, in the event currency.
    bank_charge_bearer="...",  # optional — Who bears the bank charge: Partner leaves it outstanding on the investor, Fund books it as a fund expense. Defaults to the map&#39;s policy.
    shortfall_written_off=0.0,  # optional — Any small shortfall within the map&#39;s tolerance that was written off rather than left outstanding.
    posting_id="...",  # optional — The identifier of the receipt posting on the investor&#39;s line.
    settled_line_id="...",  # optional — The register line the receipt settled, as the booking posted it. Written by the booking, not by the caller; absent on a receipt recorded before the line was kept.
    reference="...",  # optional — The caller&#39;s reference the receipt was recorded under, as sent. Absent on a receipt sent without one.
    stands=True,  # optional — Whether the receipt still stands. False once it has been reversed, which only a cure is: it then settles nothing.
    is_cure=True,  # optional — Whether the receipt cured a defaulted receivable: part of it settled what a Default moved to the defaulted state.
    cured=0.0,  # optional — How much of what the receipt applied cured a defaulted receivable; 0 for any other receipt.
    reversed_on=datetime.now()  # optional — The date the receipt&#39;s reversal was posted at, when it has been reversed.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

