# RecResultReview

The per-result review axis: the workflow state and the recorded review decision. Always present,  including on Match and Cross.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **status** | **str** | Required | The review workflow state: NotRequired, Required or Reviewed. The review configuration sets it. A run sets it to Required when a Force Match no longer holds. Available values: NotRequired, Required, Reviewed. |
| **decision** | **str** | Optional | The recorded review decision. Null until a decision is made. Available values: Acknowledge, FixAtSource, FixAsGroup, Accept, ForceMatch, Tolerate. |
| **decision_group** | [RecResultDecisionGroup](RecResultDecisionGroup.md) | Optional | *No description available.* |
| **as_at_decided** | **datetime** | Optional | When the decision was last recorded or affirmed. Null while there is no decision, and on results decided before this field was introduced until they are next decided or affirmed. Filterable and sortable. A null sorts last in either direction. |
| **propagate_until** | **datetime** | Optional | The propagation date given with the decision, or null if none was given. Filterable and sortable. A null sorts last in either direction. |
| **propagated** | **bool** | Required | Whether the decision was propagated from the previous instance rather than recorded by a person. Filterable and sortable. |
| **adopted_by** | [RecResultAdoptedBy](RecResultAdoptedBy.md) | Optional | *No description available.* |
| **close_streak** | **bool** | Required | Whether the standing decision was recorded with closeStreak. False after the decision is cleared and on a propagated decision. Filterable and sortable. |
| **reviewing_instance** | [RecResultReviewingInstance](RecResultReviewingInstance.md) | Required | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RecResultReview import RecResultReview

instance = RecResultReview(
    status="...",  # required — The review workflow state: NotRequired, Required or Reviewed. The review configuration sets it. A run sets it to Required when a Force Match no longer holds. Available values: NotRequired, Required, Reviewed.
    decision="...",  # optional — The recorded review decision. Null until a decision is made. Available values: Acknowledge, FixAtSource, FixAsGroup, Accept, ForceMatch, Tolerate.
    decision_group=RecResultDecisionGroup(...),  # optional
    as_at_decided=datetime.now(),  # optional — When the decision was last recorded or affirmed. Null while there is no decision, and on results decided before this field was introduced until they are next decided or affirmed. Filterable and sortable. A null sorts last in either direction.
    propagate_until=datetime.now(),  # optional — The propagation date given with the decision, or null if none was given. Filterable and sortable. A null sorts last in either direction.
    propagated=True,  # required — Whether the decision was propagated from the previous instance rather than recorded by a person. Filterable and sortable.
    adopted_by=RecResultAdoptedBy(...),  # optional
    close_streak=True,  # required — Whether the standing decision was recorded with closeStreak. False after the decision is cleared and on a propagated decision. Filterable and sortable.
    reviewing_instance=RecResultReviewingInstance(...)  # required
)
```

- [RecResultDecisionGroup](RecResultDecisionGroup.md)
- [RecResultAdoptedBy](RecResultAdoptedBy.md)
- [RecResultReviewingInstance](RecResultReviewingInstance.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

