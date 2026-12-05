# ClosedPeriodVersion

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **version_as_at** | **datetime** | Optional | The asAt at which this version was published. Querying with this asAt reads the Timeline as this version left it. |
| **causes** | **List[str]** | Optional | Why this version was written. The available values are: Created, Reclosed, CloseAsAtsRaised, PredecessorReclosed, RecloseReverted, PredecessorReverted, PostCloseActivitiesChanged, Renamed, Confirmed, Unconfirmed, StatusChanged, PropertiesChanged, CloseAsAtsChanged, DeemedDisposalsChanged. All but Renamed, Confirmed, Unconfirmed, StatusChanged and PropertiesChanged change what the Closed Period contains. CloseAsAtsChanged is a change of cut-offs whose cause is not known. |
| **cut_offs** | [ClosedPeriodCutOffs](ClosedPeriodCutOffs.md) | Optional | *No description available.* |
| **status** | **str** | Optional | The status of the Closed Period. |
| **branch_status** | **str** | Optional | The branch status of the closed period, e.g. Confirmed/Unconfirmed. |
| **display_name** | **str** | Optional | The name of the Closed Period. |
| **root_closed_period_id** | **str** | Optional | For a version written by a re-close, the Id of the Closed Period that was re-closed. |
| **reason** | **str** | Optional | For a version written by a re-close, the reason given for it. |
| **user_id** | **str** | Optional | The Id of the user who made the change. |
| **request_id** | **str** | Optional | The Id of the request that made the change. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ClosedPeriodVersion import ClosedPeriodVersion

instance = ClosedPeriodVersion(
    version_as_at=datetime.now(),  # optional — The asAt at which this version was published. Querying with this asAt reads the Timeline as this version left it.
    causes=,  # optional — Why this version was written. The available values are: Created, Reclosed, CloseAsAtsRaised, PredecessorReclosed, RecloseReverted, PredecessorReverted, PostCloseActivitiesChanged, Renamed, Confirmed, Unconfirmed, StatusChanged, PropertiesChanged, CloseAsAtsChanged, DeemedDisposalsChanged. All but Renamed, Confirmed, Unconfirmed, StatusChanged and PropertiesChanged change what the Closed Period contains. CloseAsAtsChanged is a change of cut-offs whose cause is not known.
    cut_offs=ClosedPeriodCutOffs(...),  # optional
    status="...",  # optional — The status of the Closed Period.
    branch_status="...",  # optional — The branch status of the closed period, e.g. Confirmed/Unconfirmed.
    display_name="...",  # optional — The name of the Closed Period.
    root_closed_period_id="...",  # optional — For a version written by a re-close, the Id of the Closed Period that was re-closed.
    reason="...",  # optional — For a version written by a re-close, the reason given for it.
    user_id="...",  # optional — The Id of the user who made the change.
    request_id="..."  # optional — The Id of the request that made the change.
)
```

- [ClosedPeriodCutOffs](ClosedPeriodCutOffs.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

