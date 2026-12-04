# WithholdingTaxClaimDeadline

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **relational_dataset_definition_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **fund** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **tax_market** | **str** | Required | The tax market the deadline applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. |
| **effective_at** | **datetime** | Required | The effective datetime of the deadline. The deadline applies to a claim whose pay date is on or after the UTC date of this datetime. |
| **deadline_months** | **int** | Required | A withholding tax reclaim claim expires this whole number of months after its pay date, or after the end of the calendar year of its pay date, as the deadline basis says. It is from 0 to 1200. |
| **deadline_basis** | **str** | Required | The date the months count from: PayDate, the pay date of the claim, or EndOfPayDateYear, the end of the calendar year of the pay date. Available values: PayDate, EndOfPayDateYear. |
| **effective_at_entered** | **str** | Required | The effectiveAt datetime as entered when the DataPoint was created. |
| **data_point_version** | [DataPointVersion](DataPointVersion.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.WithholdingTaxClaimDeadline import WithholdingTaxClaimDeadline

instance = WithholdingTaxClaimDeadline(
    relational_dataset_definition_id=ResourceId(...),  # required
    fund=ResourceId(...),  # optional
    tax_market="...",  # required — The tax market the deadline applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed.
    effective_at=datetime.now(),  # required — The effective datetime of the deadline. The deadline applies to a claim whose pay date is on or after the UTC date of this datetime.
    deadline_months=0,  # required — A withholding tax reclaim claim expires this whole number of months after its pay date, or after the end of the calendar year of its pay date, as the deadline basis says. It is from 0 to 1200.
    deadline_basis="...",  # required — The date the months count from: PayDate, the pay date of the claim, or EndOfPayDateYear, the end of the calendar year of the pay date. Available values: PayDate, EndOfPayDateYear.
    effective_at_entered="...",  # required — The effectiveAt datetime as entered when the DataPoint was created.
    data_point_version=DataPointVersion(...)  # optional
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [DataPointVersion](DataPointVersion.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

