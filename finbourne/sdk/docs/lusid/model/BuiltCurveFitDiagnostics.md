# BuiltCurveFitDiagnostics

How well a curve fitted to bonds fits them.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **method** | **str** | Optional | The form of the fitted curve: PenalisedSpline or NelsonSiegelSvensson. |
| **smoothing_level** | **float** | Optional | The smoothing level the curve was fitted at. Zero for NelsonSiegelSvensson, which has none. |
| **rms_yield_error** | **float** | Optional | The root-mean-square of the yield residuals of the bonds in the fit, as a decimal: 0.0001 is one basis point.  A bond flagged as an outlier is not counted; its own residual is reported with the bond. |
| **max_yield_error** | **float** | Optional | The largest yield residual of any bond in the fit, ignoring its sign, as a decimal.  A bond flagged as an outlier is not counted; its own residual is reported with the bond. |
| **iterations** | **int** | Optional | The number of solver iterations the fit took. |
| **roughness** | **float** | Optional | The roughness of the fitted forward rates: the integral of the square of their second derivative. |
| **outlier_cap_reached** | **bool** | Optional | True when the curve was fitted with excludeOutliers and the flagging of outliers stopped at its cap of one  bond in five while another bond was still beyond the outlier threshold. That bond is in the fit. |
| **convergence_speed** | **float** | Optional | The Smith-Wilson convergence speed used, when the curve is extrapolated by Smith-Wilson. |
| **bonds** | [List[BuiltCurveBondFit]](BuiltCurveBondFit.md) | Optional | The fit of each bond, in the order of the constituents of the curve. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.BuiltCurveFitDiagnostics import BuiltCurveFitDiagnostics

instance = BuiltCurveFitDiagnostics(
    method="...",  # optional — The form of the fitted curve: PenalisedSpline or NelsonSiegelSvensson.
    smoothing_level=0.0,  # optional — The smoothing level the curve was fitted at. Zero for NelsonSiegelSvensson, which has none.
    rms_yield_error=0.0,  # optional — The root-mean-square of the yield residuals of the bonds in the fit, as a decimal: 0.0001 is one basis point.  A bond flagged as an outlier is not counted; its own residual is reported with the bond.
    max_yield_error=0.0,  # optional — The largest yield residual of any bond in the fit, ignoring its sign, as a decimal.  A bond flagged as an outlier is not counted; its own residual is reported with the bond.
    iterations=0,  # optional — The number of solver iterations the fit took.
    roughness=0.0,  # optional — The roughness of the fitted forward rates: the integral of the square of their second derivative.
    outlier_cap_reached=True,  # optional — True when the curve was fitted with excludeOutliers and the flagging of outliers stopped at its cap of one  bond in five while another bond was still beyond the outlier threshold. That bond is in the fit.
    convergence_speed=0.0,  # optional — The Smith-Wilson convergence speed used, when the curve is extrapolated by Smith-Wilson.
    bonds=[]  # optional — The fit of each bond, in the order of the constituents of the curve.
)
```

- [BuiltCurveBondFit](BuiltCurveBondFit.md) — used in `bonds`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

