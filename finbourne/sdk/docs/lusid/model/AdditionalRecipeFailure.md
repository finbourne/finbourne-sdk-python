# AdditionalRecipeFailure

Why an additional recipe failed while running, with the values the error response of a separate  valuation under that recipe carries.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **name** | **str** | Optional | The name of the failure, for example &#39;MarketResolverFailure&#39;. |
| **code** | **int** | Optional | The LUSID error code of the failure. |
| **http_status** | **int** | Optional | The HTTP status a separate valuation under this recipe returns for the failure. |
| **title** | **str** | Optional | A short description of the failure. |
| **detail** | **str** | Optional | A longer description of the failure. |
| **error_details** | **List[Dict[str, str]]** | Optional | The items of the failure, each with an &#39;id&#39; and a &#39;detail&#39;. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AdditionalRecipeFailure import AdditionalRecipeFailure

instance = AdditionalRecipeFailure(
    name="...",  # optional — The name of the failure, for example &#39;MarketResolverFailure&#39;.
    code=0,  # optional — The LUSID error code of the failure.
    http_status=0,  # optional — The HTTP status a separate valuation under this recipe returns for the failure.
    title="...",  # optional — A short description of the failure.
    detail="...",  # optional — A longer description of the failure.
    error_details=  # optional — The items of the failure, each with an &#39;id&#39; and a &#39;detail&#39;.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

