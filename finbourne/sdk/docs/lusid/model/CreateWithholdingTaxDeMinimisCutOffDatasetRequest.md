# CreateWithholdingTaxDeMinimisCutOffDatasetRequest

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **scope** | **str** | Required | The scope of the de minimis cut-off dataset to create. |
| **code** | **str** | Required | The code of the de minimis cut-off dataset to create. Together with the scope this uniquely identifies the relational dataset definition that backs it. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.CreateWithholdingTaxDeMinimisCutOffDatasetRequest import CreateWithholdingTaxDeMinimisCutOffDatasetRequest

instance = CreateWithholdingTaxDeMinimisCutOffDatasetRequest(
    scope="...",  # required — The scope of the de minimis cut-off dataset to create.
    code="..."  # required — The code of the de minimis cut-off dataset to create. Together with the scope this uniquely identifies the relational dataset definition that backs it.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

