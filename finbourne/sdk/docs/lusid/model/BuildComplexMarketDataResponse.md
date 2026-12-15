# BuildComplexMarketDataResponse

A curve as built, read at its own nodes and at any further points asked for, with diagnostics on how well  the build reproduces its inputs. The values are those a valuation uses.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **curve_type** | **str** | Optional | The type of the built curve. |
| **curve_family** | **str** | Optional | The family the curve belongs to, which decides the values returned at each point.  Rates: DiscountFactor, ZeroRate, ForwardRate.  Inflation: IndexLevel, ZeroCouponInflationRate, AnnualForwardInflationRate.  FxForward: ForwardFxRate, ForwardPoints.  Credit: SurvivalProbability, HazardRate.  Equity: ForwardPrice.                Available values are: [Rates, Inflation, FxForward, Credit, Equity]. |
| **base_date** | **datetime** | Optional | The base date of the curve. Tenors are measured from it. |
| **interpolation** | **str** | Optional | The interpolation in force between the curve&#39;s nodes. |
| **front_extrapolation** | **str** | Optional | The extrapolation in force before the curve&#39;s first node. |
| **back_extrapolation** | **str** | Optional | The extrapolation in force after the curve&#39;s last node. |
| **points** | [List[BuiltCurvePoint]](BuiltCurvePoint.md) | Optional | The curve&#39;s own nodes in date order, followed by the points asked for in the order they were asked for. |
| **input_diagnostics** | [List[BuiltCurveInputDiagnostic]](BuiltCurveInputDiagnostic.md) | Optional | For a curve built from instruments: for each input instrument, the quote given and the value the built  curve gives it. Empty for a curve stored as values. |
| **diagnostics_note** | **str** | Optional | Says why there are no input diagnostics, when there are none. |
| **fit_diagnostics** | [BuiltCurveFitDiagnostics](BuiltCurveFitDiagnostics.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.BuildComplexMarketDataResponse import BuildComplexMarketDataResponse

instance = BuildComplexMarketDataResponse(
    curve_type="...",  # optional — The type of the built curve.
    curve_family="...",  # optional — The family the curve belongs to, which decides the values returned at each point.  Rates: DiscountFactor, ZeroRate, ForwardRate.  Inflation: IndexLevel, ZeroCouponInflationRate, AnnualForwardInflationRate.  FxForward: ForwardFxRate, ForwardPoints.  Credit: SurvivalProbability, HazardRate.  Equity: ForwardPrice.                Available values are: [Rates, Inflation, FxForward, Credit, Equity].
    base_date=datetime.now(),  # optional — The base date of the curve. Tenors are measured from it.
    interpolation="...",  # optional — The interpolation in force between the curve&#39;s nodes.
    front_extrapolation="...",  # optional — The extrapolation in force before the curve&#39;s first node.
    back_extrapolation="...",  # optional — The extrapolation in force after the curve&#39;s last node.
    points=[],  # optional — The curve&#39;s own nodes in date order, followed by the points asked for in the order they were asked for.
    input_diagnostics=[],  # optional — For a curve built from instruments: for each input instrument, the quote given and the value the built  curve gives it. Empty for a curve stored as values.
    diagnostics_note="...",  # optional — Says why there are no input diagnostics, when there are none.
    fit_diagnostics=BuiltCurveFitDiagnostics(...)  # optional
)
```

- [BuiltCurvePoint](BuiltCurvePoint.md) — used in `points`
- [BuiltCurveInputDiagnostic](BuiltCurveInputDiagnostic.md) — used in `input_diagnostics`
- [BuiltCurveFitDiagnostics](BuiltCurveFitDiagnostics.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

