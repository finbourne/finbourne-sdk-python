# BuiltCurvePoint

The values of a built curve at one date.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **var_date** | **datetime** | Optional | The date of the point. |
| **tenor** | **str** | Optional | The tenor from the curve&#39;s base date, when the point was asked for as a tenor. |
| **is_node** | **bool** | Optional | True for one of the curve&#39;s own nodes: the date of one of the inputs it was built from.  False for a point that was asked for. |
| **values** | **Dict[str, float]** | Optional | The values at the point, by name. Which names are present depends on the curve family.  Absent when the point could not be read. |
| **failure** | **str** | Optional | Why the point could not be read, for example a point beyond the last node of a curve whose extrapolation  is None. The other points are unaffected. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.BuiltCurvePoint import BuiltCurvePoint

instance = BuiltCurvePoint(
    var_date=datetime.now(),  # optional — The date of the point.
    tenor="...",  # optional — The tenor from the curve&#39;s base date, when the point was asked for as a tenor.
    is_node=True,  # optional — True for one of the curve&#39;s own nodes: the date of one of the inputs it was built from.  False for a point that was asked for.
    values=,  # optional — The values at the point, by name. Which names are present depends on the curve family.  Absent when the point could not be read.
    failure="..."  # optional — Why the point could not be read, for example a point beyond the last node of a curve whose extrapolation  is None. The other points are unaffected.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

