# BuildComplexMarketDataRequest

Names a curve to build and read. The curve is named in one of two ways, and exactly one must be given:  by its stored identity (`marketDataId`), or by a recipe and a market data key (`recipeId` and `marketDataKey`).
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **effective_at** | **str** | Required | The effective datetime or cut label on which to build the curve. |
| **market_data_id** | [ComplexMarketDataId](ComplexMarketDataId.md) | Optional | *No description available.* |
| **recipe_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **market_data_key** | **str** | Optional | The market data key a pricer would ask for, in full and without wildcards, for example \&quot;Rates.USD.USDOIS\&quot;.  Requires &#x60;recipeId&#x60;. |
| **market_data_overrides** | [MarketDataOverrides](MarketDataOverrides.md) | Optional | *No description available.* |
| **dates** | **List[datetime]** | Optional | Further dates at which to read the curve, beyond its own nodes, which are always returned.  Dates and tenors together may number at most 200. |
| **tenors** | **List[str]** | Optional | Further points at which to read the curve, as tenors from the curve&#39;s base date, for example \&quot;5Y\&quot;.  For more information on tenors, see [Specifying tenors in LUSID](https://support.lusid.com/docs/specifying-tenors-in-lusid)  Dates and tenors together may number at most 200. |
| **options** | [BuiltCurveReadOptions](BuiltCurveReadOptions.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.BuildComplexMarketDataRequest import BuildComplexMarketDataRequest

instance = BuildComplexMarketDataRequest(
    effective_at="...",  # required — The effective datetime or cut label on which to build the curve.
    market_data_id=ComplexMarketDataId(...),  # optional
    recipe_id=ResourceId(...),  # optional
    market_data_key="...",  # optional — The market data key a pricer would ask for, in full and without wildcards, for example \&quot;Rates.USD.USDOIS\&quot;.  Requires &#x60;recipeId&#x60;.
    market_data_overrides=MarketDataOverrides(...),  # optional
    dates=,  # optional — Further dates at which to read the curve, beyond its own nodes, which are always returned.  Dates and tenors together may number at most 200.
    tenors=,  # optional — Further points at which to read the curve, as tenors from the curve&#39;s base date, for example \&quot;5Y\&quot;.  For more information on tenors, see [Specifying tenors in LUSID](https://support.lusid.com/docs/specifying-tenors-in-lusid)  Dates and tenors together may number at most 200.
    options=BuiltCurveReadOptions(...)  # optional
)
```

- [ComplexMarketDataId](ComplexMarketDataId.md)
- [ResourceId](ResourceId.md)
- [MarketDataOverrides](MarketDataOverrides.md)
- [BuiltCurveReadOptions](BuiltCurveReadOptions.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

