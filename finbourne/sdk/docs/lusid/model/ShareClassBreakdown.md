# ShareClassBreakdown

The Valuation Point Data for a Share Class on a specified date.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **back_out** | [Dict[str, ShareClassAmount]](ShareClassAmount.md) | Required | Bucket of detail for the Valuation Point where data points have been &#39;backed out&#39;. |
| **dealing** | [ShareClassDealingBreakdown](ShareClassDealingBreakdown.md) | Required | *No description available.* |
| **pn_l** | [ShareClassPnlBreakdown](ShareClassPnlBreakdown.md) | Required | *No description available.* |
| **gav** | [ShareClassAmount](ShareClassAmount.md) | Required | *No description available.* |
| **fees** | [Dict[str, FeeAccrual]](FeeAccrual.md) | Required | Bucket of detail for any &#39;Fees&#39; that have been charged in the selected period. |
| **nav** | [ShareClassAmount](ShareClassAmount.md) | Required | *No description available.* |
| **unitisation** | [UnitisationData](UnitisationData.md) | Optional | *No description available.* |
| **miscellaneous** | [Dict[str, ShareClassAmount]](ShareClassAmount.md) | Optional | Not used directly by the LUSID engines but serves as a holding area for any custom derived data points that may be useful in, for example, fee calculations). |
| **share_class_to_fund_fx_rate** | **float** | Required | The fx rate from the Share Class currency to the fund currency at this valuation point. |
| **capital_ratio** | **float** | Required | The proportion of the fund&#39;s non-class-specific P&amp;L apportioned to this share class. Sums to 1 across the fund&#39;s share classes. |
| **previous_share_class_breakdown** | [PreviousShareClassBreakdown](PreviousShareClassBreakdown.md) | Required | *No description available.* |
| **series_breakdowns** | [List[SeriesBreakdown]](SeriesBreakdown.md) | Optional | The share class NAV split across the series within the share class, one entry per series. Empty for a share class without series. |
| **nav_in_minor_units** | **float** | Optional | The share class NAV in the minor units of the fund&#39;s currency, for display and reporting. The figures of a fund&#39;s share classes are shared so that they add up to the fund NAV. Prices, the next valuation point&#39;s opening NAV and holding funds are worked out from the NAV, which is not rounded, and never from this figure. Absent on a valuation point stored before this figure was. |
| **closure** | [ShareClassClosure](ShareClassClosure.md) | Optional | *No description available.* |
| **apportioned_closure_residual** | [ShareClassAmount](ShareClassAmount.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ShareClassBreakdown import ShareClassBreakdown

instance = ShareClassBreakdown(
    back_out=ShareClassAmount(...),  # required — Bucket of detail for the Valuation Point where data points have been &#39;backed out&#39;.
    dealing=ShareClassDealingBreakdown(...),  # required
    pn_l=ShareClassPnlBreakdown(...),  # required
    gav=ShareClassAmount(...),  # required
    fees=FeeAccrual(...),  # required — Bucket of detail for any &#39;Fees&#39; that have been charged in the selected period.
    nav=ShareClassAmount(...),  # required
    unitisation=UnitisationData(...),  # optional
    miscellaneous=ShareClassAmount(...),  # optional — Not used directly by the LUSID engines but serves as a holding area for any custom derived data points that may be useful in, for example, fee calculations).
    share_class_to_fund_fx_rate=0.0,  # required — The fx rate from the Share Class currency to the fund currency at this valuation point.
    capital_ratio=0.0,  # required — The proportion of the fund&#39;s non-class-specific P&amp;L apportioned to this share class. Sums to 1 across the fund&#39;s share classes.
    previous_share_class_breakdown=PreviousShareClassBreakdown(...),  # required
    series_breakdowns=[],  # optional — The share class NAV split across the series within the share class, one entry per series. Empty for a share class without series.
    nav_in_minor_units=0.0,  # optional — The share class NAV in the minor units of the fund&#39;s currency, for display and reporting. The figures of a fund&#39;s share classes are shared so that they add up to the fund NAV. Prices, the next valuation point&#39;s opening NAV and holding funds are worked out from the NAV, which is not rounded, and never from this figure. Absent on a valuation point stored before this figure was.
    closure=ShareClassClosure(...),  # optional
    apportioned_closure_residual=ShareClassAmount(...)  # optional
)
```


## Related Models

- [ShareClassAmount](ShareClassAmount.md) — used in `back_out`
- [ShareClassDealingBreakdown](ShareClassDealingBreakdown.md)
- [ShareClassPnlBreakdown](ShareClassPnlBreakdown.md)
- [ShareClassAmount](ShareClassAmount.md)
- [FeeAccrual](FeeAccrual.md) — used in `fees`
- [ShareClassAmount](ShareClassAmount.md)
- [UnitisationData](UnitisationData.md)
- [ShareClassAmount](ShareClassAmount.md) — used in `miscellaneous`
- [PreviousShareClassBreakdown](PreviousShareClassBreakdown.md)
- [SeriesBreakdown](SeriesBreakdown.md) — used in `series_breakdowns`
- [ShareClassClosure](ShareClassClosure.md)
- [ShareClassAmount](ShareClassAmount.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

