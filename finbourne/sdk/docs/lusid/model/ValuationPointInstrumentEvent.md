# ValuationPointInstrumentEvent

An instrument event used by a Valuation Point, including its origin
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **instrument_event** | [InstrumentEventHolder](InstrumentEventHolder.md) | Optional | *No description available.* |
| **valuation_point_origin** | **str** | Optional | Whether the event was in the Valuation Point when it was struck (Original), was added by a NAV activity adjustment (Added), or both (OriginalAndAdded). Available values: None, Original, Added, OriginalAndAdded. |
| **added_origin_valuation_point_code** | **str** | Optional | The code of the Valuation Point whose NAV activity adjustment added the event. Only given for an added event. |
| **added_origin_valuation_point_variant_code** | **str** | Optional | The variant of the Valuation Point whose NAV activity adjustment added the event. Only given for an added event, and not when that Valuation Point is Final. |
| **valuation_point_origin_source** | **str** | Optional | The source of the NAV activity adjustment that added the event, which is the source to send when deleting that adjustment. Only given for an added event. Available values: Undefined, Manual, Auto. |
| **as_at** | **datetime** | Optional | For an added event, the asAt of the NAV activity adjustment that added it, which is the asAt to send when upserting or deleting that adjustment. For an original event, the asAt of the version of the event that the Valuation Point uses. |
| **supports_nav_activity_adjustment** | **bool** | Optional | Whether a Valuation Point applies a NAV activity adjustment that names the event. It is false for an event the Fund&#39;s portfolios only inherit from a parent corporate action source: such an adjustment is accepted and the Valuation Point does not use it. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ValuationPointInstrumentEvent import ValuationPointInstrumentEvent

instance = ValuationPointInstrumentEvent(
    instrument_event=InstrumentEventHolder(...),  # optional
    valuation_point_origin="...",  # optional — Whether the event was in the Valuation Point when it was struck (Original), was added by a NAV activity adjustment (Added), or both (OriginalAndAdded). Available values: None, Original, Added, OriginalAndAdded.
    added_origin_valuation_point_code="...",  # optional — The code of the Valuation Point whose NAV activity adjustment added the event. Only given for an added event.
    added_origin_valuation_point_variant_code="...",  # optional — The variant of the Valuation Point whose NAV activity adjustment added the event. Only given for an added event, and not when that Valuation Point is Final.
    valuation_point_origin_source="...",  # optional — The source of the NAV activity adjustment that added the event, which is the source to send when deleting that adjustment. Only given for an added event. Available values: Undefined, Manual, Auto.
    as_at=datetime.now(),  # optional — For an added event, the asAt of the NAV activity adjustment that added it, which is the asAt to send when upserting or deleting that adjustment. For an original event, the asAt of the version of the event that the Valuation Point uses.
    supports_nav_activity_adjustment=True  # optional — Whether a Valuation Point applies a NAV activity adjustment that names the event. It is false for an event the Fund&#39;s portfolios only inherit from a parent corporate action source: such an adjustment is accepted and the Valuation Point does not use it.
)
```


## Related Models

- [InstrumentEventHolder](InstrumentEventHolder.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

