# BondCurveData

A curve defined by a list of bonds, each with its price stated on the curve. LUSID fits one smooth curve to  them: by default a spline on the instantaneous forward rate with a penalty on its curvature.  A bond is named by its identifiers, and its definition is then read from the instrument master when the  curve is built, or it is given as a full definition. Prices, and bids and asks where they are known, are  always stated on the curve and never read from the quote store.  The fitted curve can be used wherever a discount or projection curve is used. It is always fitted to the  quote of each bond, whatever the pricing basis of the valuation.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **base_date** | **datetime** | Required | The date the curve is for. Discount factors read from the curve are from this date. |
| **settlement_date** | **datetime** | Optional | The date the prices settle on. Optional: the base date when omitted. It must not be before the base date.  It is where the fitted curve starts: its discount factor is 1 there, each quote is turned into a dirty price  on it (a clean price has the accrued interest of this date added), and each bond&#39;s cash flows after it are  discounted to it. The days from the base date to the settlement date are covered by carrying the fitted  curve back over them, so a value on the base date is the value on the settlement date carried back. |
| **dom_ccy** | **str** | Required | The currency of the bonds and of the curve. |
| **instrument_scopes** | **List[str]** | Optional | The instrument scopes in which a bond named by identifiers is looked up, as on a portfolio. The scopes  are searched in order and the default scope is searched last. When omitted or empty, only the default  scope is searched. |
| **constituents** | [List[BondCurveConstituent]](BondCurveConstituent.md) | Required | The bonds the curve is fitted to. If any of them cannot be resolved or priced, the curve fails as a whole:  no bond is left out to let the rest of the curve build. |
| **lineage** | **str** | Optional | Description of the complex market data&#39;s lineage e.g. &#39;FundAccountant_GreenQuality&#39;. |
| **market_data_options** | [MarketDataOptions](MarketDataOptions.md) | Optional | *No description available.* |
| **version** | [Version](Version.md) | Optional | *No description available.* |
| **market_data_type** | **str** | Required | Available values: DiscountFactorCurveData, EquityVolSurfaceData, FxVolSurfaceData, IrVolCubeData, OpaqueMarketData, YieldCurveData, FxForwardCurveData, FxForwardPipsCurveData, FxForwardTenorCurveData, FxForwardTenorPipsCurveData, FxForwardCurveByQuoteReference, CreditSpreadCurveData, EquityCurveByPricesData, ConstantVolatilitySurface, InflationCurveData, SpreadCurveData, BondCurveData. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.BondCurveData import BondCurveData

instance = BondCurveData(
    base_date=datetime.now(),  # required — The date the curve is for. Discount factors read from the curve are from this date.
    settlement_date=datetime.now(),  # optional — The date the prices settle on. Optional: the base date when omitted. It must not be before the base date.  It is where the fitted curve starts: its discount factor is 1 there, each quote is turned into a dirty price  on it (a clean price has the accrued interest of this date added), and each bond&#39;s cash flows after it are  discounted to it. The days from the base date to the settlement date are covered by carrying the fitted  curve back over them, so a value on the base date is the value on the settlement date carried back.
    dom_ccy="...",  # required — The currency of the bonds and of the curve.
    instrument_scopes=,  # optional — The instrument scopes in which a bond named by identifiers is looked up, as on a portfolio. The scopes  are searched in order and the default scope is searched last. When omitted or empty, only the default  scope is searched.
    constituents=[],  # required — The bonds the curve is fitted to. If any of them cannot be resolved or priced, the curve fails as a whole:  no bond is left out to let the rest of the curve build.
    lineage="...",  # optional — Description of the complex market data&#39;s lineage e.g. &#39;FundAccountant_GreenQuality&#39;.
    market_data_options=MarketDataOptions(...),  # optional
    version=Version(...),  # optional
    market_data_type="..."  # required — Available values: DiscountFactorCurveData, EquityVolSurfaceData, FxVolSurfaceData, IrVolCubeData, OpaqueMarketData, YieldCurveData, FxForwardCurveData, FxForwardPipsCurveData, FxForwardTenorCurveData, FxForwardTenorPipsCurveData, FxForwardCurveByQuoteReference, CreditSpreadCurveData, EquityCurveByPricesData, ConstantVolatilitySurface, InflationCurveData, SpreadCurveData, BondCurveData.
)
```

- [BondCurveConstituent](BondCurveConstituent.md) — used in `constituents`
- [MarketDataOptions](MarketDataOptions.md)
- [Version](Version.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

