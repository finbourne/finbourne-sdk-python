# QueryWithholdingTaxClaimsRequest

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **portfolio_entity_ids** | [List[PortfolioEntityId]](PortfolioEntityId.md) | Required | The portfolios and portfolio groups to list claims for. The request is refused if the caller may not read one of them, or one of their sub-holding keys. |
| **trade_date_from** | **str** | Optional | The earliest dividend trade date to list closed claims for, as a datetime or cut label. A claim that still owes money or holds cash at the effective datetime is listed even when its trade date is earlier. Defaults to the claims of every dividend up to tradeDateTo. |
| **trade_date_to** | **str** | Optional | The latest dividend trade date to list claims for, as a datetime or cut label. Defaults to the effective datetime, and a later date also lists up to the effective datetime. A claim is listed by the earliest trade date of its dividends, so a listed claim also shows its dividends that trade after this date. |
| **effective_at** | **str** | Optional | The effective datetime or cut label of the list. Each claim shows what was received and written off up to this datetime, and its age at this datetime. Defaults to the current LUSID system datetime. |
| **include_year_end** | **bool** | Optional | Whether each claim gets its yearEnd block: the claim as the last year-end of the portfolio&#39;s fund reported it. The block makes the list read each portfolio that has a fund year-end two more times, so ask for it only when it is shown. Defaults to false. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.QueryWithholdingTaxClaimsRequest import QueryWithholdingTaxClaimsRequest

instance = QueryWithholdingTaxClaimsRequest(
    portfolio_entity_ids=[],  # required — The portfolios and portfolio groups to list claims for. The request is refused if the caller may not read one of them, or one of their sub-holding keys.
    trade_date_from="...",  # optional — The earliest dividend trade date to list closed claims for, as a datetime or cut label. A claim that still owes money or holds cash at the effective datetime is listed even when its trade date is earlier. Defaults to the claims of every dividend up to tradeDateTo.
    trade_date_to="...",  # optional — The latest dividend trade date to list claims for, as a datetime or cut label. Defaults to the effective datetime, and a later date also lists up to the effective datetime. A claim is listed by the earliest trade date of its dividends, so a listed claim also shows its dividends that trade after this date.
    effective_at="...",  # optional — The effective datetime or cut label of the list. Each claim shows what was received and written off up to this datetime, and its age at this datetime. Defaults to the current LUSID system datetime.
    include_year_end=True  # optional — Whether each claim gets its yearEnd block: the claim as the last year-end of the portfolio&#39;s fund reported it. The block makes the list read each portfolio that has a fund year-end two more times, so ask for it only when it is shown. Defaults to false.
)
```


## Related Models

- [PortfolioEntityId](PortfolioEntityId.md) — used in `portfolio_entity_ids`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

