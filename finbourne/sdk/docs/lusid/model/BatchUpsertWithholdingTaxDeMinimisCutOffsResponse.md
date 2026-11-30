# BatchUpsertWithholdingTaxDeMinimisCutOffsResponse

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **values** | [Dict[str, WithholdingTaxDeMinimisCutOff]](WithholdingTaxDeMinimisCutOff.md) | Required | A list of data points that were successfully upserted. |
| **failed** | [Dict[str, ErrorDetail]](ErrorDetail.md) | Optional | A list of data points that failed to be upserted, along with the associated error message. |
| **href** | **str** | Optional | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. |
| **links** | [List[Link]](Link.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.BatchUpsertWithholdingTaxDeMinimisCutOffsResponse import BatchUpsertWithholdingTaxDeMinimisCutOffsResponse

instance = BatchUpsertWithholdingTaxDeMinimisCutOffsResponse(
    values=WithholdingTaxDeMinimisCutOff(...),  # required — A list of data points that were successfully upserted.
    failed=ErrorDetail(...),  # optional — A list of data points that failed to be upserted, along with the associated error message.
    href="...",  # optional — The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime.
    links=[]  # optional
)
```


## Related Models

- [WithholdingTaxDeMinimisCutOff](WithholdingTaxDeMinimisCutOff.md) — used in `values`
- [ErrorDetail](ErrorDetail.md) — used in `failed`
- [Link](Link.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

