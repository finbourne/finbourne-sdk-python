# SetExternalDealingEstimatesCompletenessResponse

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **fund_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **dealing_point** | **datetime** | Optional | The dealing point the declaration is for: the exact date and time of the valuation point that reads the estimates. It can be declared before that valuation point exists. |
| **complete** | **bool** | Optional | Whether the external dealing estimates at the dealing point are complete. False reopens a point that was complete. |
| **source_system** | **str** | Optional | The one sending system whose set is declared, as if it had sent its set with that completeness. Leave it out to declare the whole dealing point, whatever systems loaded it: every share class is then complete, or not, and one with no estimates is complete with no flow. |
| **share_class_completeness** | **Dict[str, bool]** | Optional | Whether the external dealing estimates of each share class of the fund are complete at the dealing point once the declaration is applied, keyed by the share class&#39;s LUSID instrument id. |
| **links** | [List[Link]](Link.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.SetExternalDealingEstimatesCompletenessResponse import SetExternalDealingEstimatesCompletenessResponse

instance = SetExternalDealingEstimatesCompletenessResponse(
    fund_id=ResourceId(...),  # optional
    dealing_point=datetime.now(),  # optional — The dealing point the declaration is for: the exact date and time of the valuation point that reads the estimates. It can be declared before that valuation point exists.
    complete=True,  # optional — Whether the external dealing estimates at the dealing point are complete. False reopens a point that was complete.
    source_system="...",  # optional — The one sending system whose set is declared, as if it had sent its set with that completeness. Leave it out to declare the whole dealing point, whatever systems loaded it: every share class is then complete, or not, and one with no estimates is complete with no flow.
    share_class_completeness=,  # optional — Whether the external dealing estimates of each share class of the fund are complete at the dealing point once the declaration is applied, keyed by the share class&#39;s LUSID instrument id.
    links=[]  # optional
)
```


## Related Models

- [ResourceId](ResourceId.md)
- [Link](Link.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

