# CreateWithholdingTaxClaimDeadlineDatasetRequest

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **scope** | **str** | Required | The scope of the claim deadline dataset to create. |
| **code** | **str** | Required | The code of the claim deadline dataset to create. Together with the scope this uniquely identifies the relational dataset definition that backs it. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.CreateWithholdingTaxClaimDeadlineDatasetRequest import CreateWithholdingTaxClaimDeadlineDatasetRequest

instance = CreateWithholdingTaxClaimDeadlineDatasetRequest(
    scope="...",  # required — The scope of the claim deadline dataset to create.
    code="..."  # required — The code of the claim deadline dataset to create. Together with the scope this uniquely identifies the relational dataset definition that backs it.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

