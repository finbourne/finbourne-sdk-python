# InflationCurveData

Market data for an inflation curve, represented by a list of zero-coupon inflation swap  instruments and corresponding market quotes.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **build_date** | **datetime** | Required | Build date of the curve - this is the reference date for resolution of the swap constituents. |
| **instruments** | [List[LusidInstrument]](LusidInstrument.md) | Required | The set of instruments that define the curve.  The only supported instrument type is: [InflationSwap].  Each is a zero-coupon swap starting on the build date. Their maturities form a contiguous monthly run (one per CPI month, each maturing on the index&#39;s inflationRollDay), then whole-year pillars in ascending order, any number of years apart (for example 1Y to 10Y, then 12Y, 15Y, 20Y, 30Y); either part may be empty. Between two whole-year pillars the curve has one constant forward inflation rate.  A pillar on a month whose index print is already published is ignored and the print is used instead; no warning is given. When a carry roll moves the build date, monthly pillars keep their CPI month and annual pillars keep their tenor, so the monthly run shortens as it rolls. Quarterly (3M) indices take whole-year pillars only. A solved index that moves more than 25% from one period to the next (a forward rate above about 1,355% a year for a monthly index, 144% for a quarterly one) fails the curve build; published prints are exempt. |
| **quotes** | [List[MarketQuote]](MarketQuote.md) | Required | The market quotes corresponding to the the instruments used to define the curve |
| **seasonal_factors** | **List[float]** | Optional | Optional multiplicative seasonal adjustment factors, one per calendar month starting from January.  If provided there must be exactly 12 factors.  Seasonal factors only shape the months between pillars, so they have no effect on a curve with a pillar for every month; no warning is given. |
| **output_type** | **str** | Optional | What the values of the built curve represent.  Supported string (enumeration) values are: [Level, Ratio].  Defaults to \&quot;Level\&quot; if not provided. |
| **lineage** | **str** | Optional | Description of the complex market data&#39;s lineage e.g. &#39;FundAccountant_GreenQuality&#39;. |
| **market_data_options** | [MarketDataOptions](MarketDataOptions.md) | Optional | *No description available.* |
| **version** | [Version](Version.md) | Optional | *No description available.* |
| **market_data_type** | **str** | Required | Available values: DiscountFactorCurveData, EquityVolSurfaceData, FxVolSurfaceData, IrVolCubeData, OpaqueMarketData, YieldCurveData, FxForwardCurveData, FxForwardPipsCurveData, FxForwardTenorCurveData, FxForwardTenorPipsCurveData, FxForwardCurveByQuoteReference, CreditSpreadCurveData, EquityCurveByPricesData, ConstantVolatilitySurface, InflationCurveData, SpreadCurveData, BondCurveData. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.InflationCurveData import InflationCurveData

instance = InflationCurveData(
    build_date=datetime.now(),  # required — Build date of the curve - this is the reference date for resolution of the swap constituents.
    instruments=[],  # required — The set of instruments that define the curve.  The only supported instrument type is: [InflationSwap].  Each is a zero-coupon swap starting on the build date. Their maturities form a contiguous monthly run (one per CPI month, each maturing on the index&#39;s inflationRollDay), then whole-year pillars in ascending order, any number of years apart (for example 1Y to 10Y, then 12Y, 15Y, 20Y, 30Y); either part may be empty. Between two whole-year pillars the curve has one constant forward inflation rate.  A pillar on a month whose index print is already published is ignored and the print is used instead; no warning is given. When a carry roll moves the build date, monthly pillars keep their CPI month and annual pillars keep their tenor, so the monthly run shortens as it rolls. Quarterly (3M) indices take whole-year pillars only. A solved index that moves more than 25% from one period to the next (a forward rate above about 1,355% a year for a monthly index, 144% for a quarterly one) fails the curve build; published prints are exempt.
    quotes=[],  # required — The market quotes corresponding to the the instruments used to define the curve
    seasonal_factors=,  # optional — Optional multiplicative seasonal adjustment factors, one per calendar month starting from January.  If provided there must be exactly 12 factors.  Seasonal factors only shape the months between pillars, so they have no effect on a curve with a pillar for every month; no warning is given.
    output_type="...",  # optional — What the values of the built curve represent.  Supported string (enumeration) values are: [Level, Ratio].  Defaults to \&quot;Level\&quot; if not provided.
    lineage="...",  # optional — Description of the complex market data&#39;s lineage e.g. &#39;FundAccountant_GreenQuality&#39;.
    market_data_options=MarketDataOptions(...),  # optional
    version=Version(...),  # optional
    market_data_type="..."  # required — Available values: DiscountFactorCurveData, EquityVolSurfaceData, FxVolSurfaceData, IrVolCubeData, OpaqueMarketData, YieldCurveData, FxForwardCurveData, FxForwardPipsCurveData, FxForwardTenorCurveData, FxForwardTenorPipsCurveData, FxForwardCurveByQuoteReference, CreditSpreadCurveData, EquityCurveByPricesData, ConstantVolatilitySurface, InflationCurveData, SpreadCurveData, BondCurveData.
)
```

- [LusidInstrument](LusidInstrument.md) — used in `instruments`
- [MarketQuote](MarketQuote.md) — used in `quotes`
- [MarketDataOptions](MarketDataOptions.md)
- [Version](Version.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

