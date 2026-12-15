# BuiltCurveReadOptions

Conventions for the zero rate and forward rate read off a rates curve. They do not change the curve.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **compounding** | **str** | Optional | The compounding of the zero rate. Optional and, if omitted, Continuous.                Supported string (enumeration) values are: [Continuous, Annual, SemiAnnual]. |
| **forward_period** | **str** | Optional | The period of the forward rate, as a tenor, for example \&quot;6M\&quot;. Optional and, if omitted, 3M. |
| **day_count** | **str** | Optional | The day count convention that turns dates into times for the zero rate and forward rate, for example  Act365F. Optional and, if omitted, the curve&#39;s own. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.BuiltCurveReadOptions import BuiltCurveReadOptions

instance = BuiltCurveReadOptions(
    compounding="...",  # optional — The compounding of the zero rate. Optional and, if omitted, Continuous.                Supported string (enumeration) values are: [Continuous, Annual, SemiAnnual].
    forward_period="...",  # optional — The period of the forward rate, as a tenor, for example \&quot;6M\&quot;. Optional and, if omitted, 3M.
    day_count="..."  # optional — The day count convention that turns dates into times for the zero rate and forward rate, for example  Act365F. Optional and, if omitted, the curve&#39;s own.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

