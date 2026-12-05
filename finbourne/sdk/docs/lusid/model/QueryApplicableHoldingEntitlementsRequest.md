# QueryApplicableHoldingEntitlementsRequest

The window of ex dates to report on the holding entitlements of a portfolio, and the optional timeline to build them under.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **window_start** | **datetime** | Required | The start of the window of ex dates. Entitlements with an ex date before it are not reported. |
| **window_end** | **datetime** | Required | The end of the window of ex dates. Entitlements with an ex date after it are not reported. Must not be before the start of the window. |
| **recipe_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **timeline_scope** | **str** | Optional | The scope of the timeline to be used when building the holding entitlements. |
| **timeline_code** | **str** | Optional | The code of the timeline to be used when building the holding entitlements. This can optionally include a colon, followed by the Closed Period Id to use at the head of the timeline, for a timeline with unconfirmed periods. |
| **closed_period_id** | **str** | Optional | The id of the closed period, on the given timeline, to be used when building the holding entitlements. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.QueryApplicableHoldingEntitlementsRequest import QueryApplicableHoldingEntitlementsRequest

instance = QueryApplicableHoldingEntitlementsRequest(
    window_start=datetime.now(),  # required — The start of the window of ex dates. Entitlements with an ex date before it are not reported.
    window_end=datetime.now(),  # required — The end of the window of ex dates. Entitlements with an ex date after it are not reported. Must not be before the start of the window.
    recipe_id=ResourceId(...),  # required
    timeline_scope="...",  # optional — The scope of the timeline to be used when building the holding entitlements.
    timeline_code="...",  # optional — The code of the timeline to be used when building the holding entitlements. This can optionally include a colon, followed by the Closed Period Id to use at the head of the timeline, for a timeline with unconfirmed periods.
    closed_period_id="..."  # optional — The id of the closed period, on the given timeline, to be used when building the holding entitlements.
)
```

- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

