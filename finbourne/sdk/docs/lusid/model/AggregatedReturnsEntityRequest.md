# AggregatedReturnsEntityRequest

The request body for the aggregated-returns endpoint: the entity to report returns for, the returns id  under which upserted returns are stored and the Returns entity that configures a calculation, the  effective window, the metrics to report and the period grid granularity. Supports a `Portfolio` or a  `PortfolioGroup` entity, the period `Return` and `IndicativeAmount` metrics and a `Daily` grid.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **entity** | [AggregatedReturnsEntityId](AggregatedReturnsEntityId.md) | Required | *No description available.* |
| **returns_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **metrics** | [List[ReturnsMetric]](ReturnsMetric.md) | Required | *No description available.* |
| **period** | **str** | Optional | Available values: Daily, Monthly. |
| **from_effective_at** | **str** | Optional | *No description available.* |
| **to_effective_at** | **str** | Optional | *No description available.* |
| **as_at** | **datetime** | Optional | *No description available.* |
| **currency** | **str** | Optional | *No description available.* |
| **output_frequency** | **str** | Optional | Available values: Daily, Weekly, Monthly, Quarterly, HalfYearly, Yearly. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AggregatedReturnsEntityRequest import AggregatedReturnsEntityRequest

instance = AggregatedReturnsEntityRequest(
    entity=AggregatedReturnsEntityId(...),  # required
    returns_id=ResourceId(...),  # required
    metrics=[],  # required
    period="...",  # optional — Available values: Daily, Monthly.
    from_effective_at="...",  # optional
    to_effective_at="...",  # optional
    as_at=datetime.now(),  # optional
    currency="...",  # optional
    output_frequency="..."  # optional — Available values: Daily, Weekly, Monthly, Quarterly, HalfYearly, Yearly.
)
```


## Related Models

- [AggregatedReturnsEntityId](AggregatedReturnsEntityId.md)
- [ResourceId](ResourceId.md)
- [ReturnsMetric](ReturnsMetric.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

