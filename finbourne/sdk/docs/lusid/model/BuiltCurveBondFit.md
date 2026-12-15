# BuiltCurveBondFit

How well a curve fitted to bonds prices one of them.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **index** | **int** | Optional | The position of the bond among the constituents of the curve, from zero. |
| **input** | **str** | Optional | The bond, by its position and its identifiers. |
| **maturity** | **datetime** | Optional | The date of the last cash flow of the bond. |
| **price_residual** | **float** | Optional | The dirty price the curve was fitted to less the dirty price the fitted curve gives the bond, per 100 of face value. |
| **yield_residual** | **float** | Optional | The yield at the price the curve was fitted to less the yield at the price the fitted curve gives the bond,  continuously compounded, as a decimal: 0.0001 is one basis point. |
| **inside_band** | **bool** | Optional | Whether the fitted curve prices the bond inside its band. |
| **outlier** | **bool** | Optional | Whether the bond was flagged as an outlier and left out of the fit. |
| **weight** | **float** | Optional | The weight the bond carried in the fit: 1, or 0 for a bond flagged as an outlier. |
| **outlier_distance** | **float** | Optional | When the curve was fitted with excludeOutliers: how far the yield of the bond is from the curve  fitted without it, in band-widths of the bond. A bond further away than the outlier threshold of the curve is flagged as an outlier.  For a bond with no band, or one narrower than a basis point, the unit is the standard deviation the  distance would have by chance, given the scatter of the bonds about the curve. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.BuiltCurveBondFit import BuiltCurveBondFit

instance = BuiltCurveBondFit(
    index=0,  # optional — The position of the bond among the constituents of the curve, from zero.
    input="...",  # optional — The bond, by its position and its identifiers.
    maturity=datetime.now(),  # optional — The date of the last cash flow of the bond.
    price_residual=0.0,  # optional — The dirty price the curve was fitted to less the dirty price the fitted curve gives the bond, per 100 of face value.
    yield_residual=0.0,  # optional — The yield at the price the curve was fitted to less the yield at the price the fitted curve gives the bond,  continuously compounded, as a decimal: 0.0001 is one basis point.
    inside_band=True,  # optional — Whether the fitted curve prices the bond inside its band.
    outlier=True,  # optional — Whether the bond was flagged as an outlier and left out of the fit.
    weight=0.0,  # optional — The weight the bond carried in the fit: 1, or 0 for a bond flagged as an outlier.
    outlier_distance=0.0  # optional — When the curve was fitted with excludeOutliers: how far the yield of the bond is from the curve  fitted without it, in band-widths of the bond. A bond further away than the outlier threshold of the curve is flagged as an outlier.  For a bond with no band, or one narrower than a basis point, the unit is the standard deviation the  distance would have by chance, given the scatter of the bonds about the curve.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

