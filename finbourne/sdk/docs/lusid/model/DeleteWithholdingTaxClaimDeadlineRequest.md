# DeleteWithholdingTaxClaimDeadlineRequest

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **fund** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **tax_market** | **str** | Required | The tax market the deadline applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed. |
| **effective_at** | **str** | Required | The effective datetime or cut label of the deadline. The deadline applies to a claim whose pay date is on or after the UTC date of this datetime. With the fund and the tax market it identifies the deadline: a later effectiveAt for the same fund and tax market supersedes it from that date. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.DeleteWithholdingTaxClaimDeadlineRequest import DeleteWithholdingTaxClaimDeadlineRequest

instance = DeleteWithholdingTaxClaimDeadlineRequest(
    fund=ResourceId(...),  # optional
    tax_market="...",  # required — The tax market the deadline applies to: the country of the instrument that paid the income, not the tax country of the holder. It is compared exactly and case-sensitively, and it is not trimmed.
    effective_at="..."  # required — The effective datetime or cut label of the deadline. The deadline applies to a claim whose pay date is on or after the UTC date of this datetime. With the fund and the tax market it identifies the deadline: a later effectiveAt for the same fund and tax market supersedes it from that date.
)
```


## Related Models

- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

