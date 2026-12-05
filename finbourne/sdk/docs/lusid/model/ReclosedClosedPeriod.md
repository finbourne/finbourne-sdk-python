# ReclosedClosedPeriod

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **closed_period_id** | **str** | Optional | The unique Id of the Closed Period. The ClosedPeriodId, together with the Timeline Scope and Code, uniquely identifies a Closed Period |
| **cause** | **str** | Optional | Why the Closed Period is versioned. The available values are: Reclosed, CloseAsAtsRaised, PredecessorReclosed. |
| **before** | [ClosedPeriodCutOffs](ClosedPeriodCutOffs.md) | Optional | *No description available.* |
| **after** | [ClosedPeriodCutOffs](ClosedPeriodCutOffs.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ReclosedClosedPeriod import ReclosedClosedPeriod

instance = ReclosedClosedPeriod(
    closed_period_id="...",  # optional — The unique Id of the Closed Period. The ClosedPeriodId, together with the Timeline Scope and Code, uniquely identifies a Closed Period
    cause="...",  # optional — Why the Closed Period is versioned. The available values are: Reclosed, CloseAsAtsRaised, PredecessorReclosed.
    before=ClosedPeriodCutOffs(...),  # optional
    after=ClosedPeriodCutOffs(...)  # optional
)
```

- [ClosedPeriodCutOffs](ClosedPeriodCutOffs.md)
- [ClosedPeriodCutOffs](ClosedPeriodCutOffs.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

