# QueryWithholdingTaxClaimCorrectionsRequest

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **portfolio_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **claim_id** | **str** | Required | The id of the claim: the id of the instrument event that booked its dividends, or the id of the dividend transaction when the dividend is not from an event. |
| **effective_at** | **str** | Optional | The effective datetime or cut label at which to read the claim. The corrections are those of the instructions that are dated up to this datetime. Defaults to the current LUSID system datetime if not specified. |
| **include_year_end** | **bool** | Optional | Whether each correction says if it is since the last year-end of the portfolio&#39;s fund, and whether a booking that is late for that year-end is listed. It reads the year-end of the fund, so set it only when the answer is used. Defaults to false. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.QueryWithholdingTaxClaimCorrectionsRequest import QueryWithholdingTaxClaimCorrectionsRequest

instance = QueryWithholdingTaxClaimCorrectionsRequest(
    portfolio_id=ResourceId(...),  # required
    claim_id="...",  # required — The id of the claim: the id of the instrument event that booked its dividends, or the id of the dividend transaction when the dividend is not from an event.
    effective_at="...",  # optional — The effective datetime or cut label at which to read the claim. The corrections are those of the instructions that are dated up to this datetime. Defaults to the current LUSID system datetime if not specified.
    include_year_end=True  # optional — Whether each correction says if it is since the last year-end of the portfolio&#39;s fund, and whether a booking that is late for that year-end is listed. It reads the year-end of the fund, so set it only when the answer is used. Defaults to false.
)
```


## Related Models

- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

