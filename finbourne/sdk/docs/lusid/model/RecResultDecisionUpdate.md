# RecResultDecisionUpdate

The decision update within a batch review item. Omitting the object leaves the existing decision  untouched; a null value nullifies it (dissolving any group).
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **value** | **str** | Optional | The decision value. Null nullifies the decision. Available values: Acknowledge, FixAtSource, FixAsGroup, Accept, ForceMatch, Tolerate. |
| **affirm** | **bool** | Optional | Whether to affirm an existing decision (e.g. after revisions were requested). |
| **core_rules_excused** | **List[str]** | Optional | The ruleNames of the core rules excused by a ForceMatch. Identical on every group member; non-null only for ForceMatch. |
| **propagate_until** | **str** | Optional | A date-time or cut label up to which the decision propagates to later instances. Exclusive: an instance instantiated on it does not receive the decision. Allowed with any decision value, not with affirm or without a value. Must be later than the asAtInstantiated of the result&#39;s instance. Identical on every member of a group decision. Recording a decision again replaces it; omitting it leaves none. |
| **close_streak** | **bool** | Optional | Close the open earlier members of the target&#39;s streak as ClosedBySuccessor too. Allowed only with value Accept or ForceMatch. Defaults to false. Recording the decision again reopens the members it closed. Affirming closes any member that has become eligible since. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RecResultDecisionUpdate import RecResultDecisionUpdate

instance = RecResultDecisionUpdate(
    value="...",  # optional — The decision value. Null nullifies the decision. Available values: Acknowledge, FixAtSource, FixAsGroup, Accept, ForceMatch, Tolerate.
    affirm=True,  # optional — Whether to affirm an existing decision (e.g. after revisions were requested).
    core_rules_excused=,  # optional — The ruleNames of the core rules excused by a ForceMatch. Identical on every group member; non-null only for ForceMatch.
    propagate_until="...",  # optional — A date-time or cut label up to which the decision propagates to later instances. Exclusive: an instance instantiated on it does not receive the decision. Allowed with any decision value, not with affirm or without a value. Must be later than the asAtInstantiated of the result&#39;s instance. Identical on every member of a group decision. Recording a decision again replaces it; omitting it leaves none.
    close_streak=True  # optional — Close the open earlier members of the target&#39;s streak as ClosedBySuccessor too. Allowed only with value Accept or ForceMatch. Defaults to false. Recording the decision again reopens the members it closed. Affirming closes any member that has become eligible since.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

