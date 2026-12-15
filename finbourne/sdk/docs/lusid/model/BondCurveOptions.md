# BondCurveOptions

Options for how the curve of a BondCurveData is fitted to its bonds and extrapolated past the last of them.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **method** | **str** | Optional | The form of the fitted curve.  PenalisedSpline: a spline on the instantaneous forward rate with a penalty on its curvature. Needs at least 4 bonds.  NelsonSiegelSvensson: the six-parameter Nelson-Siegel-Svensson forward curve. Needs at least 6 bonds.                Supported string (enumeration) values are: [PenalisedSpline, NelsonSiegelSvensson]. Default value: PenalisedSpline. |
| **fit_tolerance** | **float** | Optional | The fit tolerance, in basis points of yield, given to every bond that has no band of its own.  LUSID returns the smoothest curve that prices every bond inside its band. When omitted, and  &#x60;strictWithinBand&#x60; is false, the smoothing level is chosen by generalised cross-validation.  With cross-validation, a change to one bond can move the whole curve. Set a fit tolerance for a  steadier curve: a change to one bond then moves the curve far less. |
| **exclude_outliers** | **bool** | Optional | When true, each bond is judged against the curve fitted without it. A bond whose yield is more than  &#x60;outlierThreshold&#x60; of its band-widths from that curve is flagged as an outlier in the fit diagnostics and  left out of the fit. The bond furthest out is flagged first and the others are judged again without it,  until none is beyond the threshold or one bond in five has been flagged.  A band-width is the full width of the bond&#39;s band: twice the fit tolerance, or its bid to ask width.  For a bond with no band, the unit is the standard deviation that distance would have by chance, given the  scatter of the bonds about the curve. A flagged bond does not fail &#x60;strictWithinBand&#x60;.  This is for a bond whose stated price is stale or wrong. A curve with this option set may have at most  100 constituents. Default value: false. |
| **outlier_threshold** | **float** | Optional | How many band-widths from the curve fitted without it a bond&#39;s yield must be for the bond to be flagged  as an outlier. Used only when &#x60;excludeOutliers&#x60; is true. Must be above 0. Default value: 5. |
| **strict_within_band** | **bool** | Optional | When true, the curve is the smoothest that prices every bond inside its band. When there is no such curve  the build fails and names the bonds that cannot be fitted. Default value: false. |
| **back_extrapolation_type** | **str** | Optional | What happens past the last bond.  Flat: the forward rate is held flat.  SmithWilson: the fitted curve is used up to the last liquid point, and past it the forward rate converges to  the ultimate forward rate. Requires &#x60;smithWilson&#x60;.                Supported string (enumeration) values are: [Flat, SmithWilson]. Default value: Flat. |
| **smith_wilson** | [SmithWilsonOptions](SmithWilsonOptions.md) | Optional | *No description available.* |
| **market_data_options_type** | **str** | Required | Available values: CurveOptions, VolCubeOptions, BondCurveOptions. Available values: CurveOptions, VolCubeOptions, BondCurveOptions. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.BondCurveOptions import BondCurveOptions

instance = BondCurveOptions(
    method="...",  # optional — The form of the fitted curve.  PenalisedSpline: a spline on the instantaneous forward rate with a penalty on its curvature. Needs at least 4 bonds.  NelsonSiegelSvensson: the six-parameter Nelson-Siegel-Svensson forward curve. Needs at least 6 bonds.                Supported string (enumeration) values are: [PenalisedSpline, NelsonSiegelSvensson]. Default value: PenalisedSpline.
    fit_tolerance=0.0,  # optional — The fit tolerance, in basis points of yield, given to every bond that has no band of its own.  LUSID returns the smoothest curve that prices every bond inside its band. When omitted, and  &#x60;strictWithinBand&#x60; is false, the smoothing level is chosen by generalised cross-validation.  With cross-validation, a change to one bond can move the whole curve. Set a fit tolerance for a  steadier curve: a change to one bond then moves the curve far less.
    exclude_outliers=True,  # optional — When true, each bond is judged against the curve fitted without it. A bond whose yield is more than  &#x60;outlierThreshold&#x60; of its band-widths from that curve is flagged as an outlier in the fit diagnostics and  left out of the fit. The bond furthest out is flagged first and the others are judged again without it,  until none is beyond the threshold or one bond in five has been flagged.  A band-width is the full width of the bond&#39;s band: twice the fit tolerance, or its bid to ask width.  For a bond with no band, the unit is the standard deviation that distance would have by chance, given the  scatter of the bonds about the curve. A flagged bond does not fail &#x60;strictWithinBand&#x60;.  This is for a bond whose stated price is stale or wrong. A curve with this option set may have at most  100 constituents. Default value: false.
    outlier_threshold=0.0,  # optional — How many band-widths from the curve fitted without it a bond&#39;s yield must be for the bond to be flagged  as an outlier. Used only when &#x60;excludeOutliers&#x60; is true. Must be above 0. Default value: 5.
    strict_within_band=True,  # optional — When true, the curve is the smoothest that prices every bond inside its band. When there is no such curve  the build fails and names the bonds that cannot be fitted. Default value: false.
    back_extrapolation_type="...",  # optional — What happens past the last bond.  Flat: the forward rate is held flat.  SmithWilson: the fitted curve is used up to the last liquid point, and past it the forward rate converges to  the ultimate forward rate. Requires &#x60;smithWilson&#x60;.                Supported string (enumeration) values are: [Flat, SmithWilson]. Default value: Flat.
    smith_wilson=SmithWilsonOptions(...),  # optional
    market_data_options_type="..."  # required — Available values: CurveOptions, VolCubeOptions, BondCurveOptions. Available values: CurveOptions, VolCubeOptions, BondCurveOptions.
)
```

- [SmithWilsonOptions](SmithWilsonOptions.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

