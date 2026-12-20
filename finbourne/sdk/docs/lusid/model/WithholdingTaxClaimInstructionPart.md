# WithholdingTaxClaimInstructionPart

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **dividend_transaction_id** | **str** | Required | The id of the dividend transaction whose reclaim leg the part is. |
| **sub_holding_keys** | [Dict[str, PerpetualProperty]](PerpetualProperty.md) | Optional | The sub-holding key values of the part. |
| **applied_amount** | **float** | Required | The amount of the instruction that LUSID applied to the part, in the claim currency. |
| **held_amount** | **float** | Required | The part of the applied amount that the part of the claim holds beyond its amount, in the claim currency. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.WithholdingTaxClaimInstructionPart import WithholdingTaxClaimInstructionPart

instance = WithholdingTaxClaimInstructionPart(
    dividend_transaction_id="...",  # required — The id of the dividend transaction whose reclaim leg the part is.
    sub_holding_keys=PerpetualProperty(...),  # optional — The sub-holding key values of the part.
    applied_amount=0.0,  # required — The amount of the instruction that LUSID applied to the part, in the claim currency.
    held_amount=0.0  # required — The part of the applied amount that the part of the claim holds beyond its amount, in the claim currency.
)
```

- [PerpetualProperty](PerpetualProperty.md) — used in `sub_holding_keys`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

