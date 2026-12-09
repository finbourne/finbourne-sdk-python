# RecResultStreakComment

The latest comment on an earlier member of a streak, with the member it was written on.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **result** | [RecAgedResult](RecAgedResult.md) | Required | *No description available.* |
| **streak_types** | **List[str]** | Required | That member&#39;s streaks relative to this result: always Core, Difference if every link from that member to this result is Difference, and Open if that member is in the open sub-streak. Available values: Core, Difference, Open. |
| **comment** | [RecUserComment](RecUserComment.md) | Required | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RecResultStreakComment import RecResultStreakComment

instance = RecResultStreakComment(
    result=RecAgedResult(...),  # required
    streak_types=,  # required — That member&#39;s streaks relative to this result: always Core, Difference if every link from that member to this result is Difference, and Open if that member is in the open sub-streak. Available values: Core, Difference, Open.
    comment=RecUserComment(...)  # required
)
```


## Related Models

- [RecAgedResult](RecAgedResult.md)
- [RecUserComment](RecUserComment.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

