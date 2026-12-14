# DeemedDisposalSelection

A deemed disposal definition a Valuation Point applies, and how its deemed disposals are kept once the Valuation Point is final.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **scope** | **str** | Required | The scope of the deemed disposal definition. |
| **code** | **str** | Required | The code of the deemed disposal definition. |
| **mode** | **str** | Optional | Defaults to &#39;Recalculate&#39;. How the deemed disposals of this definition are kept once the Valuation Point is final. &#39;Recalculate&#39; works them out again on every read, so a later correction reverses them and trues them up. &#39;Fixed&#39; keeps them as they were booked when the Valuation Point was made final. Available values: Recalculate, Fixed. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.DeemedDisposalSelection import DeemedDisposalSelection

instance = DeemedDisposalSelection(
    scope="...",  # required — The scope of the deemed disposal definition.
    code="...",  # required — The code of the deemed disposal definition.
    mode="..."  # optional — Defaults to &#39;Recalculate&#39;. How the deemed disposals of this definition are kept once the Valuation Point is final. &#39;Recalculate&#39; works them out again on every read, so a later correction reverses them and trues them up. &#39;Fixed&#39; keeps them as they were booked when the Valuation Point was made final. Available values: Recalculate, Fixed.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

