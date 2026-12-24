# WithholdingTaxClaimInstructionCorrection

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **instruction_id** | **str** | Required | The id of the settlement instruction. |
| **kind** | **str** | Required | What the instruction is after the write: Receipt for cash, WriteOff for a write-off, or HeldConfirmation for a confirmation of held cash as windfall. For a deletion: what it was before. Available values: Receipt, WriteOff, HeldConfirmation. |
| **type** | **str** | Required | What the write changed: AmountChanged, DateChanged, Cancelled, Reactivated when a cancelled instruction was made active again, Deleted when the instruction was deleted or a write put it on another transaction or another claim, Rebooked when it was booked on the claim again after that, KindChanged when it became a receipt, a write-off or a confirmation of held cash, or BookedAfterYearEnd when the write booked the instruction after the last year-end of the portfolio&#39;s fund reported the claim, for a date up to that year-end. A BookedAfterYearEnd correction is listed only when the year-end is asked for. Available values: AmountChanged, DateChanged, Cancelled, Reactivated, Deleted, Rebooked, KindChanged, BookedAfterYearEnd. |
| **modified_as_at** | **datetime** | Required | The asAt datetime at which the write was entered. |
| **amount_before** | **float** | Optional | For AmountChanged and Deleted: the amount that the instruction stated before the write, in the claim currency. Null when it stated none, and for any other type. |
| **amount_after** | **float** | Optional | For AmountChanged, Rebooked and BookedAfterYearEnd: the amount that the instruction states after the write, in the claim currency. Null when it states none, and for any other type. |
| **date_before** | **datetime** | Optional | For DateChanged and Deleted: the actual settlement datetime of the instruction before the write. Null for any other type. |
| **date_after** | **datetime** | Optional | For DateChanged, Rebooked and BookedAfterYearEnd: the actual settlement datetime of the instruction after the write. Null for any other type. |
| **kind_before** | **str** | Optional | For KindChanged: what the instruction was before the write. Kind then gives what it is after. Null for any other type. Available values: Receipt, WriteOff, HeldConfirmation. |
| **since_year_end** | **bool** | Optional | True when the write changed the closed year after the last year-end of the portfolio&#39;s fund reported it: the write was entered after that year-end reported the instruction, and the instruction is active and dated up to the year-end before or after the write. False when it did not. The year-end is the fund&#39;s last accepted valuation point with clear-down that ends on or before the effective datetime. Null when the request does not set includeYearEnd, when the year-end could not be read, or when the portfolio has no fund year-end: for example the portfolio is not in exactly one fund, the caller may not read the fund, or the fund has no such valuation point. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.WithholdingTaxClaimInstructionCorrection import WithholdingTaxClaimInstructionCorrection

instance = WithholdingTaxClaimInstructionCorrection(
    instruction_id="...",  # required — The id of the settlement instruction.
    kind="...",  # required — What the instruction is after the write: Receipt for cash, WriteOff for a write-off, or HeldConfirmation for a confirmation of held cash as windfall. For a deletion: what it was before. Available values: Receipt, WriteOff, HeldConfirmation.
    type="...",  # required — What the write changed: AmountChanged, DateChanged, Cancelled, Reactivated when a cancelled instruction was made active again, Deleted when the instruction was deleted or a write put it on another transaction or another claim, Rebooked when it was booked on the claim again after that, KindChanged when it became a receipt, a write-off or a confirmation of held cash, or BookedAfterYearEnd when the write booked the instruction after the last year-end of the portfolio&#39;s fund reported the claim, for a date up to that year-end. A BookedAfterYearEnd correction is listed only when the year-end is asked for. Available values: AmountChanged, DateChanged, Cancelled, Reactivated, Deleted, Rebooked, KindChanged, BookedAfterYearEnd.
    modified_as_at=datetime.now(),  # required — The asAt datetime at which the write was entered.
    amount_before=0.0,  # optional — For AmountChanged and Deleted: the amount that the instruction stated before the write, in the claim currency. Null when it stated none, and for any other type.
    amount_after=0.0,  # optional — For AmountChanged, Rebooked and BookedAfterYearEnd: the amount that the instruction states after the write, in the claim currency. Null when it states none, and for any other type.
    date_before=datetime.now(),  # optional — For DateChanged and Deleted: the actual settlement datetime of the instruction before the write. Null for any other type.
    date_after=datetime.now(),  # optional — For DateChanged, Rebooked and BookedAfterYearEnd: the actual settlement datetime of the instruction after the write. Null for any other type.
    kind_before="...",  # optional — For KindChanged: what the instruction was before the write. Kind then gives what it is after. Null for any other type. Available values: Receipt, WriteOff, HeldConfirmation.
    since_year_end=True  # optional — True when the write changed the closed year after the last year-end of the portfolio&#39;s fund reported it: the write was entered after that year-end reported the instruction, and the instruction is active and dated up to the year-end before or after the write. False when it did not. The year-end is the fund&#39;s last accepted valuation point with clear-down that ends on or before the effective datetime. Null when the request does not set includeYearEnd, when the year-end could not be read, or when the portfolio has no fund year-end: for example the portfolio is not in exactly one fund, the caller may not read the fund, or the fund has no such valuation point.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

