# BuiltCurveInputDiagnostic

How well a built curve reproduces one of the instruments it was built from.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **input** | **str** | Optional | The input instrument, by type and maturity. |
| **maturity** | **datetime** | Optional | The maturity of the input instrument. |
| **quote** | **float** | Optional | The quote given for the instrument. |
| **built_value** | **float** | Optional | The value the built curve gives the instrument, on the same terms as the quote. |
| **difference** | **float** | Optional | The built value less the quote. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.BuiltCurveInputDiagnostic import BuiltCurveInputDiagnostic

instance = BuiltCurveInputDiagnostic(
    input="...",  # optional — The input instrument, by type and maturity.
    maturity=datetime.now(),  # optional — The maturity of the input instrument.
    quote=0.0,  # optional — The quote given for the instrument.
    built_value=0.0,  # optional — The value the built curve gives the instrument, on the same terms as the quote.
    difference=0.0  # optional — The built value less the quote.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

