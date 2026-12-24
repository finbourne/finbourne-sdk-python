# RecResultStreakMember

A member of a result's streak, tagged relative to the requested result.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **result** | [RecResult](RecResult.md) | Required | *No description available.* |
| **streak_types** | **List[str]** | Required | Which streaks the member shares with the requested result: always Core; Difference when, on every link between them, the difference of each aggregate rule is unchanged and each non-numeric rule with a difference above zero has the same two values; Open when it, the requested result and every member between them have an open exception. The requested result is always Difference. Available values: Core, Difference, Open. |
| **relation** | **str** | Required | Where the member sits relative to the requested result: Predecessor in an earlier instance, Requested for the result itself, Successor in a later instance. Available values: Predecessor, Requested, Successor. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RecResultStreakMember import RecResultStreakMember

instance = RecResultStreakMember(
    result=RecResult(...),  # required
    streak_types=,  # required — Which streaks the member shares with the requested result: always Core; Difference when, on every link between them, the difference of each aggregate rule is unchanged and each non-numeric rule with a difference above zero has the same two values; Open when it, the requested result and every member between them have an open exception. The requested result is always Difference. Available values: Core, Difference, Open.
    relation="..."  # required — Where the member sits relative to the requested result: Predecessor in an earlier instance, Requested for the result itself, Successor in a later instance. Available values: Predecessor, Requested, Successor.
)
```


## Related Models

- [RecResult](RecResult.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

