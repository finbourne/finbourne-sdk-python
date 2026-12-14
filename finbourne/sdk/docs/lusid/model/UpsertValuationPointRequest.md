# UpsertValuationPointRequest

A definition for the period you wish to close
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **diary_entry_code** | **str** | Required | Unique code for the Valuation Point. |
| **diary_entry_variant** | **str** | Optional | Optional variant code. Only required when it is necessary to choose between scenarios with multiple estimates. |
| **name** | **str** | Optional | Identifiable Name assigned to the Valuation Point. |
| **effective_at** | **datetime** | Required | The effective time of the diary entry. |
| **query_as_at** | **datetime** | Optional | The query time of the diary entry. Defaults to latest. |
| **properties** | [Dict[str, ModelProperty]](ModelProperty.md) | Optional | A set of properties for the diary entry. |
| **apply_clear_down** | **bool** | Optional | Defaults to false. Set to true if you want that the closed period to have the clear down applied. |
| **holdings_as_at_override** | **datetime** | Optional | The optional AsAt Override to use for building holdings in the Valuation Point. Defaults to QueryAsAt. |
| **valuations_as_at_override** | **datetime** | Optional | The optional AsAt Override to use for performing valuations in the Valuation Point. Defaults to QueryAsAt. |
| **update_inclusion_date_nav_adjustments** | **bool** | Optional | Defaults to false. Set to true if you have the required licence and want the InclusionDate property values to be used to determine whether items should be automatically included in the post close activities. |
| **apply_deemed_disposals** | [List[DeemedDisposalSelection]](DeemedDisposalSelection.md) | Optional | Defaults to none. The deemed disposal definitions, each given by scope and code, that this valuation point applies when it is struck, in the order they run. Each definition must exist and may be named once. Each may carry a mode, &#39;Recalculate&#39; or &#39;Fixed&#39;; one given without a mode is &#39;Recalculate&#39;. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.UpsertValuationPointRequest import UpsertValuationPointRequest

instance = UpsertValuationPointRequest(
    diary_entry_code="...",  # required — Unique code for the Valuation Point.
    diary_entry_variant="...",  # optional — Optional variant code. Only required when it is necessary to choose between scenarios with multiple estimates.
    name="...",  # optional — Identifiable Name assigned to the Valuation Point.
    effective_at=datetime.now(),  # required — The effective time of the diary entry.
    query_as_at=datetime.now(),  # optional — The query time of the diary entry. Defaults to latest.
    properties=ModelProperty(...),  # optional — A set of properties for the diary entry.
    apply_clear_down=True,  # optional — Defaults to false. Set to true if you want that the closed period to have the clear down applied.
    holdings_as_at_override=datetime.now(),  # optional — The optional AsAt Override to use for building holdings in the Valuation Point. Defaults to QueryAsAt.
    valuations_as_at_override=datetime.now(),  # optional — The optional AsAt Override to use for performing valuations in the Valuation Point. Defaults to QueryAsAt.
    update_inclusion_date_nav_adjustments=True,  # optional — Defaults to false. Set to true if you have the required licence and want the InclusionDate property values to be used to determine whether items should be automatically included in the post close activities.
    apply_deemed_disposals=[]  # optional — Defaults to none. The deemed disposal definitions, each given by scope and code, that this valuation point applies when it is struck, in the order they run. Each definition must exist and may be named once. Each may carry a mode, &#39;Recalculate&#39; or &#39;Fixed&#39;; one given without a mode is &#39;Recalculate&#39;.
)
```

- [ModelProperty](ModelProperty.md) — used in `properties`
- [DeemedDisposalSelection](DeemedDisposalSelection.md) — used in `apply_deemed_disposals`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

