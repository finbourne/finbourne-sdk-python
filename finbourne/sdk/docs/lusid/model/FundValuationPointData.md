# FundValuationPointData

The Valuation Point Data for a Fund on a specified date.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **back_out** | [Dict[str, FundAmount]](FundAmount.md) | Required | Bucket of detail for the Valuation Point where data points have been &#39;backed out&#39;. |
| **dealing** | [Dict[str, FundAmount]](FundAmount.md) | Required | Bucket of detail for any &#39;Dealing&#39; that has occurred inside the queried period. |
| **pn_l** | [FundPnlBreakdown](FundPnlBreakdown.md) | Required | *No description available.* |
| **gav** | **float** | Required | The Gross Asset Value of the Fund or Share Class at the Valuation Point. This is effectively a summation of all Trial balance entries linked to accounts of types &#39;Asset&#39; and &#39;Liabilities&#39;. |
| **fees** | [Dict[str, FeeAccrual]](FeeAccrual.md) | Required | Bucket of detail for any &#39;Fees&#39; that have been charged in the selected period. |
| **nav** | **float** | Required | The Net Asset Value of the Fund or Share Class at the Valuation Point. This represents the GAV with any fees applied in the period. |
| **miscellaneous** | [Dict[str, FundAmount]](FundAmount.md) | Optional | Not used directly by the LUSID engines but serves as a holding area for any custom derived data points that may be useful in, for example, fee calculations). |
| **previous_valuation_point_data** | [PreviousFundValuationPointData](PreviousFundValuationPointData.md) | Optional | *No description available.* |
| **partnership_accounting** | [PartnershipAccountingValuationPointData](PartnershipAccountingValuationPointData.md) | Optional | *No description available.* |
| **closure_residual** | **float** | Optional | The residual NAV written off the fund&#39;s zero-unit share classes at this valuation point, in the fund currency: the sum of the classes&#39; written-off closure residuals, apportioned to the remaining classes by capital ratio as fund-level P&amp;L and recorded by system journal entry lines on the NAV type&#39;s share class closure residual account, one under each class&#39;s key and one at fund level. Zero when none was written off. |
| **unapportioned_pnl** | **float** | Optional | The fund-level P&amp;L no share class took, accumulated over valuation points: fund P&amp;L struck while no class had a share of the fund&#39;s capital and none was known to have closed last. Fund P&amp;L struck once every class has closed goes to the share classes last to close, not here. The fund NAV carries it; the class NAVs do not. A share class&#39;s closure residual is never part of it: a residual no class can take stays on its class. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.FundValuationPointData import FundValuationPointData

instance = FundValuationPointData(
    back_out=FundAmount(...),  # required — Bucket of detail for the Valuation Point where data points have been &#39;backed out&#39;.
    dealing=FundAmount(...),  # required — Bucket of detail for any &#39;Dealing&#39; that has occurred inside the queried period.
    pn_l=FundPnlBreakdown(...),  # required
    gav=0.0,  # required — The Gross Asset Value of the Fund or Share Class at the Valuation Point. This is effectively a summation of all Trial balance entries linked to accounts of types &#39;Asset&#39; and &#39;Liabilities&#39;.
    fees=FeeAccrual(...),  # required — Bucket of detail for any &#39;Fees&#39; that have been charged in the selected period.
    nav=0.0,  # required — The Net Asset Value of the Fund or Share Class at the Valuation Point. This represents the GAV with any fees applied in the period.
    miscellaneous=FundAmount(...),  # optional — Not used directly by the LUSID engines but serves as a holding area for any custom derived data points that may be useful in, for example, fee calculations).
    previous_valuation_point_data=PreviousFundValuationPointData(...),  # optional
    partnership_accounting=PartnershipAccountingValuationPointData(...),  # optional
    closure_residual=0.0,  # optional — The residual NAV written off the fund&#39;s zero-unit share classes at this valuation point, in the fund currency: the sum of the classes&#39; written-off closure residuals, apportioned to the remaining classes by capital ratio as fund-level P&amp;L and recorded by system journal entry lines on the NAV type&#39;s share class closure residual account, one under each class&#39;s key and one at fund level. Zero when none was written off.
    unapportioned_pnl=0.0  # optional — The fund-level P&amp;L no share class took, accumulated over valuation points: fund P&amp;L struck while no class had a share of the fund&#39;s capital and none was known to have closed last. Fund P&amp;L struck once every class has closed goes to the share classes last to close, not here. The fund NAV carries it; the class NAVs do not. A share class&#39;s closure residual is never part of it: a residual no class can take stays on its class.
)
```


## Related Models

- [FundAmount](FundAmount.md) — used in `back_out`
- [FundAmount](FundAmount.md) — used in `dealing`
- [FundPnlBreakdown](FundPnlBreakdown.md)
- [FeeAccrual](FeeAccrual.md) — used in `fees`
- [FundAmount](FundAmount.md) — used in `miscellaneous`
- [PreviousFundValuationPointData](PreviousFundValuationPointData.md)
- [PartnershipAccountingValuationPointData](PartnershipAccountingValuationPointData.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

