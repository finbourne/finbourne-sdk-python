# SpreadCurveDependency

For supplying a spread curve in the market data overrides of a valuation request.  A spread curve (complex market data of type SpreadCurveData) is added to a rates curve by a market data  rule that names it by market asset (see `spreadCurves` on MarketDataKeyRule and MarketDataSpecificRule).  When that rule reads the market data overrides, the spread curve it names is the override supplied under  a SpreadCurveDependency with the same market asset.  No instrument declares this dependency.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **market_asset** | **str** | Required | The market asset of the spread curve, as a market data rule names it, for example \&quot;Spread/USD/CORP-A\&quot;. |
| **var_date** | **datetime** | Required | The effectiveDate of the entity that this is a dependency for.  Unless there is an obvious date this should be, like for a historic reset, then this is the valuation date. |
| **dependency_type** | **str** | Required | Available values: OpaqueDependency, CashDependency, DiscountingDependency, EquityCurveDependency, EquityVolDependency, FxDependency, FxForwardsDependency, FxVolDependency, IndexProjectionDependency, IrVolDependency, QuoteDependency, Vendor, CalendarDependency, InflationFixingDependency, SpreadCurveDependency. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.SpreadCurveDependency import SpreadCurveDependency

instance = SpreadCurveDependency(
    market_asset="...",  # required — The market asset of the spread curve, as a market data rule names it, for example \&quot;Spread/USD/CORP-A\&quot;.
    var_date=datetime.now(),  # required — The effectiveDate of the entity that this is a dependency for.  Unless there is an obvious date this should be, like for a historic reset, then this is the valuation date.
    dependency_type="..."  # required — Available values: OpaqueDependency, CashDependency, DiscountingDependency, EquityCurveDependency, EquityVolDependency, FxDependency, FxForwardsDependency, FxVolDependency, IndexProjectionDependency, IrVolDependency, QuoteDependency, Vendor, CalendarDependency, InflationFixingDependency, SpreadCurveDependency.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

