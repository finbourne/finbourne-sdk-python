# UpsertWithholdingTaxClaimDeadlineRequest

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **fund** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **tax_market** | **str** | Required | The tax market the deadline applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. |
| **effective_at** | **str** | Required | The effective datetime or cut label of the deadline. The deadline applies to a claim whose pay date is on or after the UTC date of this datetime. With the fund and the tax market it identifies the deadline: a later effectiveAt for the same fund and tax market supersedes it from that date. |
| **deadline_months** | **int** | Required | A withholding tax reclaim claim expires this whole number of months after its pay date, or after the end of the calendar year of its pay date, as the deadline basis says. It is from 0 to 1200. |
| **deadline_basis** | **str** | Required | The date the months count from: PayDate, the pay date of the claim, or EndOfPayDateYear, the end of the calendar year of the pay date. Available values: PayDate, EndOfPayDateYear. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.UpsertWithholdingTaxClaimDeadlineRequest import UpsertWithholdingTaxClaimDeadlineRequest

instance = UpsertWithholdingTaxClaimDeadlineRequest(
    fund=ResourceId(...),  # optional
    tax_market="...",  # required — The tax market the deadline applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed.
    effective_at="...",  # required — The effective datetime or cut label of the deadline. The deadline applies to a claim whose pay date is on or after the UTC date of this datetime. With the fund and the tax market it identifies the deadline: a later effectiveAt for the same fund and tax market supersedes it from that date.
    deadline_months=0,  # required — A withholding tax reclaim claim expires this whole number of months after its pay date, or after the end of the calendar year of its pay date, as the deadline basis says. It is from 0 to 1200.
    deadline_basis="..."  # required — The date the months count from: PayDate, the pay date of the claim, or EndOfPayDateYear, the end of the calendar year of the pay date. Available values: PayDate, EndOfPayDateYear.
)
```


## Related Models

- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

