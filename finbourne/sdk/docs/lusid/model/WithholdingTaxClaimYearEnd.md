# WithholdingTaxClaimYearEnd

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **effective_at** | **datetime** | Required | The effective datetime at which the year-end ends. |
| **as_at** | **datetime** | Required | The asAt datetime at which the year-end read its transactions. A booking that was entered after it is not in the amounts of the year-end, unless the fund added it to the year-end as a post-close activity. |
| **claim_amount** | **float** | Optional | The amount of tax to reclaim that the year-end reported for the dividends of the claim, in the claim currency. The amounts of the year-end are found by the dividends of the claim, so they do not depend on the claim id. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. |
| **status** | **str** | Optional | The status of the claim at the year-end, from the amounts that the year-end reported. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. Available values: Open, PartiallyReceived, FullyReceived, WrittenOff. |
| **received** | **float** | Optional | The amount received in cash on the claim at the year-end, in the claim currency. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. |
| **written_off** | **float** | Optional | The amount written off on the claim at the year-end, in the claim currency. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. |
| **outstanding** | **float** | Optional | The amount that the claim still owed at the year-end, in the claim currency. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. |
| **held** | **float** | Optional | The cash that the claim held beyond its amount at the year-end, in the claim currency, with the sign of the claim amount. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. |
| **windfall** | **float** | Optional | The held cash of the claim that confirmations had taken as windfall at the year-end, in the claim currency, with the sign of the claim amount. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. |
| **corrected_since** | **bool** | Required | Whether the claim was corrected since the year-end: true when the claim at the year-end datetime, read at the asAt of the list, differs from what the year-end reported in claim amount, received, written off, held or windfall. A dividend that the year-end reported in the claim and that is in no claim now also counts. A booking that is dated after the year-end is in neither, so it is not a correction. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.WithholdingTaxClaimYearEnd import WithholdingTaxClaimYearEnd

instance = WithholdingTaxClaimYearEnd(
    effective_at=datetime.now(),  # required — The effective datetime at which the year-end ends.
    as_at=datetime.now(),  # required — The asAt datetime at which the year-end read its transactions. A booking that was entered after it is not in the amounts of the year-end, unless the fund added it to the year-end as a post-close activity.
    claim_amount=0.0,  # optional — The amount of tax to reclaim that the year-end reported for the dividends of the claim, in the claim currency. The amounts of the year-end are found by the dividends of the claim, so they do not depend on the claim id. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency.
    status="...",  # optional — The status of the claim at the year-end, from the amounts that the year-end reported. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency. Available values: Open, PartiallyReceived, FullyReceived, WrittenOff.
    received=0.0,  # optional — The amount received in cash on the claim at the year-end, in the claim currency. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency.
    written_off=0.0,  # optional — The amount written off on the claim at the year-end, in the claim currency. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency.
    outstanding=0.0,  # optional — The amount that the claim still owed at the year-end, in the claim currency. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency.
    held=0.0,  # optional — The cash that the claim held beyond its amount at the year-end, in the claim currency, with the sign of the claim amount. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency.
    windfall=0.0,  # optional — The held cash of the claim that confirmations had taken as windfall at the year-end, in the claim currency, with the sign of the claim amount. Null when the year-end reported no dividend of the claim, or reported the dividends in another currency.
    corrected_since=True  # required — Whether the claim was corrected since the year-end: true when the claim at the year-end datetime, read at the asAt of the list, differs from what the year-end reported in claim amount, received, written off, held or windfall. A dividend that the year-end reported in the claim and that is in no claim now also counts. A booking that is dated after the year-end is in neither, so it is not a correction.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

