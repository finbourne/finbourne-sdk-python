# ComplexBond

LUSID representation of a Complex Bond.  Including Floating, Fixed-to-float, Sinkable, Callable, Puttable, and Mortgage Backed Securities.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **identifiers** | **Dict[str, Optional[str]]** | Optional | External market codes and identifiers for the bond, e.g. ISIN. |
| **calculation_type** | **str** | Optional | The calculation type applied to the bond coupon amount. This is required for bonds that have a particular type of computing the period coupon, such as simple compounding,  irregular coupons etc.  The default CalculationType is &#x60;Standard&#x60;, which returns a coupon amount equal to Principal * Coupon Rate / Coupon Frequency. Coupon Frequency is 12M / Payment Frequency.  Payment Frequency can be 1M, 3M, 6M, 12M etc. So Coupon Frequency can be 12, 4, 2, 1 respectively.  A &#x60;Standard&#x60; coupon stays Principal * Coupon Rate / Coupon Frequency on every regular (non-stub) period whatever the day count convention, while the accrued interest follows the day count.  So on an Act360 or Act365 bond the accrued interest on the day before a payment can be more or less than the coupon.  Use &#x60;DayCountCoupon&#x60; when each coupon is Principal * Coupon Rate * YearFraction(accrual start date, accrual end date), so that it equals the interest accrued over the period.  On an asset-backed bond &#x60;Standard&#x60; pays Principal * Coupon Rate * YearFraction(accrual start date, accrual end date) on the outstanding face. Use &#x60;StandardRateOverFrequency&#x60; for an asset-backed bond that pays Principal * Coupon Rate / Coupon Frequency on the outstanding face on every regular period; its stubs and accrued interest are as under &#x60;Standard&#x60;, and the accrued interest is not capped at the coupon.    Supported string (enumeration) values are: [Standard, DayCountCoupon, NoCalculationFloater, BrazilFixedCoupon, StandardWithCappedAccruedInterest, StandardRateOverFrequency]. |
| **schedules** | [List[Schedule]](Schedule.md) | Optional | schedules. |
| **original_issue_price** | **float** | Optional | The price the complex bond was issued at. This is to be entered as a percentage of par, for example a value of 98.5 would represent 98.5%. |
| **par_per_unit** | **float** | Optional | Optional value used to scale accrued interest and coupon amounts only (not CleanPV), in addition to  currentNotional and units. If you do not set this field, the value is 1 and no amount changes.  A model that calculates the price from the cash flows, for example Discounting, includes the scaled coupons   in the PV and thus in the CleanPV. The CleanPV exclusion applies to a quoted price. |
| **issue_date** | **datetime** | Optional | The date the bond was issued to the market. This may be after the StartDate (dated date) from which interest accrues, for example for agency mortgage-backed securities. The payment schedule is unchanged, but no coupon entitlement (ex-dividend) date can fall before this date: a buyer settling on the issue date is entitled to the first coupon, and accrued interest includes completed-but-unpaid coupons until their entitlement passes. |
| **underlying** | [LusidInstrument](LusidInstrument.md) | Optional | *No description available.* |
| **rounding_conventions** | [List[RoundingConvention]](RoundingConvention.md) | Optional | Rounding conventions for analytics, if any. |
| **asset_backed** | **bool** | Optional | If this flag is set to true, then the outstanding notional and principal repayments will be calculated based  on pool factors in the quote store. Usually AssetBacked bonds also require a RollConvention setting of   within the FlowConventions any given rates schedule (to ensure payment dates always happen on the same day  of the month) and US Agency MBSs with Pay Delay features also require their rates schedules to include an  ExDividendConfiguration to drive the lag between interest accrual and payment. |
| **asset_pool_identifier** | **str** | Optional | Identifier used to retrieve pool factor information about this bond from the quote store. This is typically  the bond&#39;s ISIN, but can also be ClientInternal. Please ensure you align the MarketDataKeyRule with the  correct Quote (Quote.ClientInternal.* or Quote.Isin.*) |
| **trading_conventions** | [TradingConventions](TradingConventions.md) | Optional | *No description available.* |
| **time_zone_conventions** | [TimeZoneConventions](TimeZoneConventions.md) | Optional | *No description available.* |
| **instrument_type** | **str** | Required | Available values: QuotedSecurity, InterestRateSwap, FxForward, Future, ExoticInstrument, FxOption, CreditDefaultSwap, InterestRateSwaption, Bond, EquityOption, FixedLeg, FloatingLeg, BespokeCashFlowsLeg, Unknown, TermDeposit, ContractForDifference, EquitySwap, CashPerpetual, CapFloor, CashSettled, CdsIndex, Basket, FundingLeg, FxSwap, ForwardRateAgreement, SimpleInstrument, Repo, Equity, ExchangeTradedOption, ReferenceInstrument, ComplexBond, InflationLinkedBond, InflationSwap, SimpleCashFlowLoan, TotalReturnSwap, InflationLeg, FundShareClass, FlexibleLoan, UnsettledCash, Cash, MasteredInstrument, LoanFacility, FlexibleDeposit, FlexibleRepo, ToBeAnnounced, VolatilitySwap, ToBeAnnouncedOption, CommodityForward, BondOption, CdsOption, CommodityCalendarSwap, BondForward, PreferredShare, CapitalInterest, WholeLoanFacility, StripBond. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ComplexBond import ComplexBond

instance = ComplexBond(
    identifiers=,  # optional — External market codes and identifiers for the bond, e.g. ISIN.
    calculation_type="...",  # optional — The calculation type applied to the bond coupon amount. This is required for bonds that have a particular type of computing the period coupon, such as simple compounding,  irregular coupons etc.  The default CalculationType is &#x60;Standard&#x60;, which returns a coupon amount equal to Principal * Coupon Rate / Coupon Frequency. Coupon Frequency is 12M / Payment Frequency.  Payment Frequency can be 1M, 3M, 6M, 12M etc. So Coupon Frequency can be 12, 4, 2, 1 respectively.  A &#x60;Standard&#x60; coupon stays Principal * Coupon Rate / Coupon Frequency on every regular (non-stub) period whatever the day count convention, while the accrued interest follows the day count.  So on an Act360 or Act365 bond the accrued interest on the day before a payment can be more or less than the coupon.  Use &#x60;DayCountCoupon&#x60; when each coupon is Principal * Coupon Rate * YearFraction(accrual start date, accrual end date), so that it equals the interest accrued over the period.  On an asset-backed bond &#x60;Standard&#x60; pays Principal * Coupon Rate * YearFraction(accrual start date, accrual end date) on the outstanding face. Use &#x60;StandardRateOverFrequency&#x60; for an asset-backed bond that pays Principal * Coupon Rate / Coupon Frequency on the outstanding face on every regular period; its stubs and accrued interest are as under &#x60;Standard&#x60;, and the accrued interest is not capped at the coupon.    Supported string (enumeration) values are: [Standard, DayCountCoupon, NoCalculationFloater, BrazilFixedCoupon, StandardWithCappedAccruedInterest, StandardRateOverFrequency].
    schedules=[],  # optional — schedules.
    original_issue_price=0.0,  # optional — The price the complex bond was issued at. This is to be entered as a percentage of par, for example a value of 98.5 would represent 98.5%.
    par_per_unit=0.0,  # optional — Optional value used to scale accrued interest and coupon amounts only (not CleanPV), in addition to  currentNotional and units. If you do not set this field, the value is 1 and no amount changes.  A model that calculates the price from the cash flows, for example Discounting, includes the scaled coupons   in the PV and thus in the CleanPV. The CleanPV exclusion applies to a quoted price.
    issue_date=datetime.now(),  # optional — The date the bond was issued to the market. This may be after the StartDate (dated date) from which interest accrues, for example for agency mortgage-backed securities. The payment schedule is unchanged, but no coupon entitlement (ex-dividend) date can fall before this date: a buyer settling on the issue date is entitled to the first coupon, and accrued interest includes completed-but-unpaid coupons until their entitlement passes.
    underlying=LusidInstrument(...),  # optional
    rounding_conventions=[],  # optional — Rounding conventions for analytics, if any.
    asset_backed=True,  # optional — If this flag is set to true, then the outstanding notional and principal repayments will be calculated based  on pool factors in the quote store. Usually AssetBacked bonds also require a RollConvention setting of   within the FlowConventions any given rates schedule (to ensure payment dates always happen on the same day  of the month) and US Agency MBSs with Pay Delay features also require their rates schedules to include an  ExDividendConfiguration to drive the lag between interest accrual and payment.
    asset_pool_identifier="...",  # optional — Identifier used to retrieve pool factor information about this bond from the quote store. This is typically  the bond&#39;s ISIN, but can also be ClientInternal. Please ensure you align the MarketDataKeyRule with the  correct Quote (Quote.ClientInternal.* or Quote.Isin.*)
    trading_conventions=TradingConventions(...),  # optional
    time_zone_conventions=TimeZoneConventions(...),  # optional
    instrument_type="..."  # required — Available values: QuotedSecurity, InterestRateSwap, FxForward, Future, ExoticInstrument, FxOption, CreditDefaultSwap, InterestRateSwaption, Bond, EquityOption, FixedLeg, FloatingLeg, BespokeCashFlowsLeg, Unknown, TermDeposit, ContractForDifference, EquitySwap, CashPerpetual, CapFloor, CashSettled, CdsIndex, Basket, FundingLeg, FxSwap, ForwardRateAgreement, SimpleInstrument, Repo, Equity, ExchangeTradedOption, ReferenceInstrument, ComplexBond, InflationLinkedBond, InflationSwap, SimpleCashFlowLoan, TotalReturnSwap, InflationLeg, FundShareClass, FlexibleLoan, UnsettledCash, Cash, MasteredInstrument, LoanFacility, FlexibleDeposit, FlexibleRepo, ToBeAnnounced, VolatilitySwap, ToBeAnnouncedOption, CommodityForward, BondOption, CdsOption, CommodityCalendarSwap, BondForward, PreferredShare, CapitalInterest, WholeLoanFacility, StripBond.
)
```

- [Schedule](Schedule.md) — used in `schedules`
- [LusidInstrument](LusidInstrument.md)
- [RoundingConvention](RoundingConvention.md) — used in `rounding_conventions`
- [TradingConventions](TradingConventions.md)
- [TimeZoneConventions](TimeZoneConventions.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

