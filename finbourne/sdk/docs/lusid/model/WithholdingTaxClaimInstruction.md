# WithholdingTaxClaimInstruction

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **instruction_id** | **str** | Required | The id of the settlement instruction. |
| **kind** | **str** | Required | What the instruction is: Receipt for cash, WriteOff for a write-off, or HeldConfirmation for a confirmation of held cash as windfall. Available values: Receipt, WriteOff, HeldConfirmation. |
| **amount** | **float** | Optional | The amount that the instruction states, in the claim currency. For a receipt in another currency that states no amount in the claim currency: the amount that LUSID applied to this claim, or null when LUSID did not apply it. |
| **var_date** | **datetime** | Required | The actual settlement datetime of the instruction. |
| **status** | **str** | Required | What LUSID did with the instruction: Applied, Rejected when LUSID refused it on the claim, Invalid when LUSID could not put it on the claim, or Inactive when it was cancelled. Available values: Applied, Rejected, Invalid, Inactive. |
| **problem_code** | **str** | Optional | Why LUSID did not apply the instruction. Null when the instruction is Applied or Inactive. |
| **reason_code** | **str** | Optional | The reason code of a write-off or of a confirmation of held cash. Null for a receipt. |
| **paid_currency** | **str** | Optional | The currency of the cash paid, for a receipt in another currency than the claim currency. Null otherwise. |
| **paid_amount** | **float** | Optional | The cash paid, in the paid currency, for a receipt in another currency than the claim currency. Null otherwise. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.WithholdingTaxClaimInstruction import WithholdingTaxClaimInstruction

instance = WithholdingTaxClaimInstruction(
    instruction_id="...",  # required — The id of the settlement instruction.
    kind="...",  # required — What the instruction is: Receipt for cash, WriteOff for a write-off, or HeldConfirmation for a confirmation of held cash as windfall. Available values: Receipt, WriteOff, HeldConfirmation.
    amount=0.0,  # optional — The amount that the instruction states, in the claim currency. For a receipt in another currency that states no amount in the claim currency: the amount that LUSID applied to this claim, or null when LUSID did not apply it.
    var_date=datetime.now(),  # required — The actual settlement datetime of the instruction.
    status="...",  # required — What LUSID did with the instruction: Applied, Rejected when LUSID refused it on the claim, Invalid when LUSID could not put it on the claim, or Inactive when it was cancelled. Available values: Applied, Rejected, Invalid, Inactive.
    problem_code="...",  # optional — Why LUSID did not apply the instruction. Null when the instruction is Applied or Inactive.
    reason_code="...",  # optional — The reason code of a write-off or of a confirmation of held cash. Null for a receipt.
    paid_currency="...",  # optional — The currency of the cash paid, for a receipt in another currency than the claim currency. Null otherwise.
    paid_amount=0.0  # optional — The cash paid, in the paid currency, for a receipt in another currency than the claim currency. Null otherwise.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

