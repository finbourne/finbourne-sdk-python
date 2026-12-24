# UpsertInstrumentPropertyRequest

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **identifier_type** | **str** | Required | The unique identifier type to search for the instrument, for example &#39;Figi&#39;. |
| **identifier** | **str** | Required | A value of that type to identify the instrument to upsert properties for, for example &#39;BBG000BLNNV0&#39;. |
| **properties** | [List[ModelProperty]](ModelProperty.md) | Optional | A set of instrument properties and associated values to store for the instrument. Each property must be from the &#39;Instrument&#39; domain. |
| **properties_pattern** | **str** | Optional | How the properties are applied. &#39;IndividualProperties&#39; (the default) upserts each property on its own. &#39;TimeSeriesReplace&#39; treats the properties as the points of one time-variant property&#39;s time series: each point needs an effectiveFrom and no effectiveUntil, holds until the next point, and a point with no value leaves a gap. The points replace the property&#39;s timeline from the first point onwards, and the key must not appear in any other item for the same instrument. Available values: IndividualProperties, TimeSeriesReplace. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.UpsertInstrumentPropertyRequest import UpsertInstrumentPropertyRequest

instance = UpsertInstrumentPropertyRequest(
    identifier_type="...",  # required — The unique identifier type to search for the instrument, for example &#39;Figi&#39;.
    identifier="...",  # required — A value of that type to identify the instrument to upsert properties for, for example &#39;BBG000BLNNV0&#39;.
    properties=[],  # optional — A set of instrument properties and associated values to store for the instrument. Each property must be from the &#39;Instrument&#39; domain.
    properties_pattern="..."  # optional — How the properties are applied. &#39;IndividualProperties&#39; (the default) upserts each property on its own. &#39;TimeSeriesReplace&#39; treats the properties as the points of one time-variant property&#39;s time series: each point needs an effectiveFrom and no effectiveUntil, holds until the next point, and a point with no value leaves a gap. The points replace the property&#39;s timeline from the first point onwards, and the key must not appear in any other item for the same instrument. Available values: IndividualProperties, TimeSeriesReplace.
)
```

- [ModelProperty](ModelProperty.md) — used in `properties`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

