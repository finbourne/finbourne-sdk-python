# FlexibleLoanPricerOptions

Model options for instruments of type flexibleDeposit and flexibleLoan when used on a standalone basis.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **set_clean_pvto_zero** | **bool** | Required | If set to true the CleanPV will be set to zero in valuations and PV will effectively just be the Accrual. |
| **use_price_quote_for_clean_pv** | **bool** | Optional | If set to true the valuation reads the instrument&#39;s quote (no default price is assumed: a missing quote fails the valuation). A Price quote is the recommended route: CleanPV is Holding/Balance * priceQuote / quoteScaleFactor, and PV is the accrued interest plus CleanPV. A DirtyPrice quote is also accepted, for a holding that has no clean price: PV is Holding/Balance * priceQuote / quoteScaleFactor and CleanPV is that PV minus Valuation/Accrued. Valuation/Accrued is always the figure LUSID calculates (or a holding-level override) and is never taken from the quote. |
| **exclude_income_from_pv** | **bool** | Optional | Read by a TotalReturnSwap whose asset leg has a ResetSchedule and whose underlying pays interest or coupons. If set to true the swap&#39;s PV leaves out the underlying&#39;s interest and coupon payments and adds the interest accrued on them to the valuation date instead, so CleanPV is the price return and PV is CleanPV + Accrued. |
| **funding_leg_accrued_only** | **bool** | Optional | Read by a TotalReturnSwap. If set to true the funding leg&#39;s PV is the interest it has accrued to the valuation date, in place of the coupons it has still to earn, so the swap carries no funding interest not yet earned: PV is the asset leg&#39;s PV plus the funding accrued, and CleanPV is PV less Accrued. A coupon already earned but not yet paid and a notional exchange keep the value they have with the option off. Under a funding notional reset the accrued is the re-struck one; an end-of-day valuation on a reset day whose reset is not yet stored re-strikes on the spot in its place, so the figure moves once that reset is stored. Supported by the price-return pricer (asset leg with a ResetSchedule) and by BondLookupPricer and FlexibleLoanPricer; refused for a swap without a ResetSchedule under ConstantTimeValueOfMoney or Discounting. |
| **apply_underlying_price_scale_factor** | **bool** | Optional | Read by a TotalReturnSwap whose asset leg has a ResetSchedule and whose asset is a FlexibleLoan. If set to true every price the swap reads for the loan (the spot, the stored resets, the cash flows and the events) that has no scale factor of its own on the quote is divided by the loan&#39;s TradingConventions PriceScaleFactor, whatever the UseInstrumentScaleFactorAsDefault pricing option. The swap&#39;s InitialPrice is then in the scaled units. |
| **model_options_type** | **str** | Required | Available values: Invalid, OpaqueModelOptions, EmptyModelOptions, IndexModelOptions, FxForwardModelOptions, FundingLegModelOptions, EquityModelOptions, CdsModelOptions, FlexibleLoanPricerOptions, HullWhiteModelOptions, BondLookupModelOptions, BondForwardModelOptions, SimpleModelOptions, StripBondModelOptions. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.FlexibleLoanPricerOptions import FlexibleLoanPricerOptions

instance = FlexibleLoanPricerOptions(
    set_clean_pvto_zero=True,  # required — If set to true the CleanPV will be set to zero in valuations and PV will effectively just be the Accrual.
    use_price_quote_for_clean_pv=True,  # optional — If set to true the valuation reads the instrument&#39;s quote (no default price is assumed: a missing quote fails the valuation). A Price quote is the recommended route: CleanPV is Holding/Balance * priceQuote / quoteScaleFactor, and PV is the accrued interest plus CleanPV. A DirtyPrice quote is also accepted, for a holding that has no clean price: PV is Holding/Balance * priceQuote / quoteScaleFactor and CleanPV is that PV minus Valuation/Accrued. Valuation/Accrued is always the figure LUSID calculates (or a holding-level override) and is never taken from the quote.
    exclude_income_from_pv=True,  # optional — Read by a TotalReturnSwap whose asset leg has a ResetSchedule and whose underlying pays interest or coupons. If set to true the swap&#39;s PV leaves out the underlying&#39;s interest and coupon payments and adds the interest accrued on them to the valuation date instead, so CleanPV is the price return and PV is CleanPV + Accrued.
    funding_leg_accrued_only=True,  # optional — Read by a TotalReturnSwap. If set to true the funding leg&#39;s PV is the interest it has accrued to the valuation date, in place of the coupons it has still to earn, so the swap carries no funding interest not yet earned: PV is the asset leg&#39;s PV plus the funding accrued, and CleanPV is PV less Accrued. A coupon already earned but not yet paid and a notional exchange keep the value they have with the option off. Under a funding notional reset the accrued is the re-struck one; an end-of-day valuation on a reset day whose reset is not yet stored re-strikes on the spot in its place, so the figure moves once that reset is stored. Supported by the price-return pricer (asset leg with a ResetSchedule) and by BondLookupPricer and FlexibleLoanPricer; refused for a swap without a ResetSchedule under ConstantTimeValueOfMoney or Discounting.
    apply_underlying_price_scale_factor=True,  # optional — Read by a TotalReturnSwap whose asset leg has a ResetSchedule and whose asset is a FlexibleLoan. If set to true every price the swap reads for the loan (the spot, the stored resets, the cash flows and the events) that has no scale factor of its own on the quote is divided by the loan&#39;s TradingConventions PriceScaleFactor, whatever the UseInstrumentScaleFactorAsDefault pricing option. The swap&#39;s InitialPrice is then in the scaled units.
    model_options_type="..."  # required — Available values: Invalid, OpaqueModelOptions, EmptyModelOptions, IndexModelOptions, FxForwardModelOptions, FundingLegModelOptions, EquityModelOptions, CdsModelOptions, FlexibleLoanPricerOptions, HullWhiteModelOptions, BondLookupModelOptions, BondForwardModelOptions, SimpleModelOptions, StripBondModelOptions.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

