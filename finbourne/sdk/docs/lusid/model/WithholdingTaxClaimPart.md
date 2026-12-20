# WithholdingTaxClaimPart

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **dividend_transaction_id** | **str** | Required | The id of the dividend transaction that booked the part. |
| **sub_holding_keys** | [Dict[str, PerpetualProperty]](PerpetualProperty.md) | Optional | The sub-holding keys of the part. |
| **claim_amount** | **float** | Required | The amount of tax to reclaim on the part, in the claim currency. |
| **base_amount_at_creation** | **float** | Optional | The amount of the part in the base currency, at the exchange rate of the dividend&#39;s trade date. Null when the dividend recorded no rate. |
| **base_outstanding_at_creation** | **float** | Optional | The amount that the part still owes in the base currency, at the exchange rate of the dividend&#39;s trade date. Null when the dividend recorded no rate. |
| **status** | **str** | Required | The status of the part. Available values: Open, PartiallyReceived, FullyReceived, WrittenOff. |
| **received** | **float** | Required | The amount received in cash on the part, in the claim currency. |
| **written_off** | **float** | Required | The amount written off on the part, in the claim currency. |
| **outstanding** | **float** | Required | The amount that the part still owes, in the claim currency. |
| **instruction_ids** | **List[str]** | Required | The ids of the settlement instructions that settled or wrote off the part, in settlement date order. |
| **corrected_up_by** | **float** | Optional | The amount by which a correction raised the part after a write-off or a receipt that states the claim amount at booking, in the claim currency. The booking with the latest settlement date decides, so a later booking that records the corrected claim clears it. A later booking on the whole claim clears it too. Null when no such booking shows a rise that the part still owes. A booking that covers several parts of the claim shows on the claim, not on a part. |
| **held** | **float** | Optional | The cash that the part holds beyond its amount, in the claim currency, with the sign of the claim amount. Zero when it holds none. |
| **overreceived_by** | **float** | Optional | The part of the held cash that a correction caused, in the claim currency, with the sign of the claim amount: the amount by which the part is now below the claim amount at booking that a receipt states, up to the held cash. It has no value when no correction caused held cash. A booking that covers several parts of the claim shows on the claim, not on a part. |
| **windfall** | **float** | Optional | The held cash of the part that confirmations took as windfall, in the claim currency, with the sign of the claim amount. Zero when none is confirmed. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.WithholdingTaxClaimPart import WithholdingTaxClaimPart

instance = WithholdingTaxClaimPart(
    dividend_transaction_id="...",  # required — The id of the dividend transaction that booked the part.
    sub_holding_keys=PerpetualProperty(...),  # optional — The sub-holding keys of the part.
    claim_amount=0.0,  # required — The amount of tax to reclaim on the part, in the claim currency.
    base_amount_at_creation=0.0,  # optional — The amount of the part in the base currency, at the exchange rate of the dividend&#39;s trade date. Null when the dividend recorded no rate.
    base_outstanding_at_creation=0.0,  # optional — The amount that the part still owes in the base currency, at the exchange rate of the dividend&#39;s trade date. Null when the dividend recorded no rate.
    status="...",  # required — The status of the part. Available values: Open, PartiallyReceived, FullyReceived, WrittenOff.
    received=0.0,  # required — The amount received in cash on the part, in the claim currency.
    written_off=0.0,  # required — The amount written off on the part, in the claim currency.
    outstanding=0.0,  # required — The amount that the part still owes, in the claim currency.
    instruction_ids=,  # required — The ids of the settlement instructions that settled or wrote off the part, in settlement date order.
    corrected_up_by=0.0,  # optional — The amount by which a correction raised the part after a write-off or a receipt that states the claim amount at booking, in the claim currency. The booking with the latest settlement date decides, so a later booking that records the corrected claim clears it. A later booking on the whole claim clears it too. Null when no such booking shows a rise that the part still owes. A booking that covers several parts of the claim shows on the claim, not on a part.
    held=0.0,  # optional — The cash that the part holds beyond its amount, in the claim currency, with the sign of the claim amount. Zero when it holds none.
    overreceived_by=0.0,  # optional — The part of the held cash that a correction caused, in the claim currency, with the sign of the claim amount: the amount by which the part is now below the claim amount at booking that a receipt states, up to the held cash. It has no value when no correction caused held cash. A booking that covers several parts of the claim shows on the claim, not on a part.
    windfall=0.0  # optional — The held cash of the part that confirmations took as windfall, in the claim currency, with the sign of the claim amount. Zero when none is confirmed.
)
```

- [PerpetualProperty](PerpetualProperty.md) — used in `sub_holding_keys`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

