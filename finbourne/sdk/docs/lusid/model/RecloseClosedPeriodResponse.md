# RecloseClosedPeriodResponse

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **version_as_at** | **datetime** | Optional | The asAt at which every version the re-close wrote was published. Null for a preview, or when nothing changed. |
| **changes** | [List[ReclosedClosedPeriod]](ReclosedClosedPeriod.md) | Optional | Every Closed Period the re-close versions, in effective order: the one re-closed, each later one whose cut-offs it raised, and the first one after those, whose cut-offs are unchanged but whose activity moves back into the re-closed periods. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RecloseClosedPeriodResponse import RecloseClosedPeriodResponse

instance = RecloseClosedPeriodResponse(
    version_as_at=datetime.now(),  # optional — The asAt at which every version the re-close wrote was published. Null for a preview, or when nothing changed.
    changes=[]  # optional — Every Closed Period the re-close versions, in effective order: the one re-closed, each later one whose cut-offs it raised, and the first one after those, whose cut-offs are unchanged but whose activity moves back into the re-closed periods.
)
```

- [ReclosedClosedPeriod](ReclosedClosedPeriod.md) — used in `changes`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

