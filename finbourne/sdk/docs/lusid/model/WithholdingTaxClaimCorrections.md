# WithholdingTaxClaimCorrections

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **claim_id** | **str** | Required | The id of the claim: the id of the instrument event that booked its dividends, or the id of the dividend transaction when the dividend is not from an event. The claims of one event that differ in custodian account, currency, pay date or direction have the same id. |
| **lusid_instrument_id** | **str** | Required | The LUSID instrument id of the instrument that paid the dividend. |
| **custodian_account_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **currency** | **str** | Required | The currency of the claim. |
| **pay_date** | **datetime** | Required | The datetime at which the claim falls due: the contractual settlement date of its reclaim legs. |
| **claim_amount** | **float** | Required | The amount of tax to reclaim, in the claim currency: the total of the parts. |
| **corrections** | [List[WithholdingTaxClaimInstructionCorrection]](WithholdingTaxClaimInstructionCorrection.md) | Required | The changes that later writes made to the receipts, write-offs and confirmations of held cash of the claim, in the order they were entered. One write can give more than one correction. A deleted instruction stays here, with the type Deleted. When the request sets includeYearEnd, a booking that is late for the last year-end of the portfolio&#39;s fund is here too, with the type BookedAfterYearEnd. Empty when the claim has none. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.WithholdingTaxClaimCorrections import WithholdingTaxClaimCorrections

instance = WithholdingTaxClaimCorrections(
    claim_id="...",  # required — The id of the claim: the id of the instrument event that booked its dividends, or the id of the dividend transaction when the dividend is not from an event. The claims of one event that differ in custodian account, currency, pay date or direction have the same id.
    lusid_instrument_id="...",  # required — The LUSID instrument id of the instrument that paid the dividend.
    custodian_account_id=ResourceId(...),  # optional
    currency="...",  # required — The currency of the claim.
    pay_date=datetime.now(),  # required — The datetime at which the claim falls due: the contractual settlement date of its reclaim legs.
    claim_amount=0.0,  # required — The amount of tax to reclaim, in the claim currency: the total of the parts.
    corrections=[]  # required — The changes that later writes made to the receipts, write-offs and confirmations of held cash of the claim, in the order they were entered. One write can give more than one correction. A deleted instruction stays here, with the type Deleted. When the request sets includeYearEnd, a booking that is late for the last year-end of the portfolio&#39;s fund is here too, with the type BookedAfterYearEnd. Empty when the claim has none.
)
```

- [ResourceId](ResourceId.md)
- [WithholdingTaxClaimInstructionCorrection](WithholdingTaxClaimInstructionCorrection.md) — used in `corrections`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

