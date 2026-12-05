# ExpressionError

A problem with an expression, with where in the expression it arose.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **name** | **str** | Optional | The name of the error, as a LUSID error response for the same failure would give it. |
| **code** | **int** | Optional | The LUSID error code, as a LUSID error response for the same failure would give it. |
| **title** | **str** | Optional | A short description of the problem. |
| **detail** | **str** | Optional | A full description of the problem. |
| **error_details** | **List[Dict[str, str]]** | Optional | Any additional information about the problem. A problem with a particular request field gives the field under &#39;field&#39; and the message under &#39;message&#39;. |
| **start** | **int** | Optional | The zero-based offset, in UTF-16 code units, of the start of the part of the expression the problem arose in. Null when the problem has no location in the expression, for example when the whole expression resolves to the wrong value type. |
| **length** | **int** | Optional | The length, in UTF-16 code units, of the part of the expression the problem arose in. Zero where the expression ends before something it needs. Null exactly when start is null. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ExpressionError import ExpressionError

instance = ExpressionError(
    name="...",  # optional — The name of the error, as a LUSID error response for the same failure would give it.
    code=0,  # optional — The LUSID error code, as a LUSID error response for the same failure would give it.
    title="...",  # optional — A short description of the problem.
    detail="...",  # optional — A full description of the problem.
    error_details=,  # optional — Any additional information about the problem. A problem with a particular request field gives the field under &#39;field&#39; and the message under &#39;message&#39;.
    start=0,  # optional — The zero-based offset, in UTF-16 code units, of the start of the part of the expression the problem arose in. Null when the problem has no location in the expression, for example when the whole expression resolves to the wrong value type.
    length=0  # optional — The length, in UTF-16 code units, of the part of the expression the problem arose in. Zero where the expression ends before something it needs. Null exactly when start is null.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

