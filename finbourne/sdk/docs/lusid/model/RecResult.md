# RecResult

An individual reconciliation result — the aggregate result for a set of core rule values within a  rec type, with its type/status, review and exception axes, rule values and item-level detail.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **id** | **str** | Required | The id of the result within its instance: its rec type, result type and result number, e.g. &#39;Holding-break-3&#39;. Unique within the instance, and kept across its runs for as long as the result keeps its result type. |
| **result_number** | **int** | Required | The result&#39;s number within its result type. Kept across runs while the result keeps its type; never reused once assigned. |
| **first_run_seen** | **int** | Required | The run in which the result was first assigned its id. |
| **as_at_first_seen** | **datetime** | Required | The runAsAt of the run in which the result first appeared in its instance, the run numbered firstRunSeen. Written once: re-runs leave it unchanged. |
| **rec_type** | **str** | Required | The type of rec that the result belongs to (e.g. Holding). Available values: Holding, CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, External, Instrument, LegalEntity, Portfolio, CustomEntity, Person. |
| **external_rec_type_name** | **str** | Optional | The client&#39;s name for an External rec type, as stamped from the matching ruleset&#39;s externalRecType when the run executed. Null for native rec types. Filterable. |
| **custom_entity_type** | **str** | Optional | The name of the custom entity type, which starts with ~. Set when the rec type is CustomEntity and null for every other rec type. Filterable. |
| **instance_id** | [RecInstanceId](RecInstanceId.md) | Required | *No description available.* |
| **as_at_instantiated** | **datetime** | Required | The asAt datetime at which the instance was first created. |
| **rec_definition_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **rec_definition_display_name** | **str** | Required | The display name of the rec definition the rec was instantiated for, as it stood as-at instantiation. Not re-synchronised if the definition is later renamed. |
| **run_number** | **int** | Required | The run number within the instance. Increments with each re-run. |
| **run_as_at** | **datetime** | Required | The asAt datetime at which the run happened. |
| **dates_reconciled** | [RecDatesReconciled](RecDatesReconciled.md) | Required | *No description available.* |
| **result_type** | **str** | Required | The type of result. Exceptions: PartialMatch, PartialCross, Break. Non-exceptions: Match, Cross. Available values: Match, Cross, PartialMatch, PartialCross, Break. |
| **result_cardinality** | **str** | Required | The item cardinality of the result, read left to right (e.g. OneToOne, ManyToNone). Available values: OneToOne, OneToMany, ManyToOne, ManyToMany, OneToNone, ManyToNone, NoneToOne, NoneToMany, NoneToNone. |
| **result_life_cycle** | **str** | Required | The run-over-run change in the result, evaluated each run against the prior run. Available values: New, Unchanged, Changed, Cleared. |
| **exception** | [RecResultException](RecResultException.md) | Optional | *No description available.* |
| **review** | [RecResultReview](RecResultReview.md) | Required | *No description available.* |
| **core_rules** | [List[CoreRuleValues]](CoreRuleValues.md) | Required | The core matching rules and the values that pin this result to its reconciled position. |
| **aggregate_rules** | [List[AggregateRuleValues]](AggregateRuleValues.md) | Required | The aggregate matching rules and their measured values. |
| **supplemental_attributes** | [List[SupplementalAttributeValues]](SupplementalAttributeValues.md) | Required | Additional attribute values carried on the result for context. Do not contribute to matching or the result id. |
| **items** | [RecResultItemDetails](RecResultItemDetails.md) | Required | *No description available.* |
| **linked_results** | [List[RecLinkedResult]](RecLinkedResult.md) | Required | Results of other rec types whose items share an identifier with this result&#39;s items, established by the linking pass of the instance named in linkedInInstance over that instance&#39;s own results and the open exceptions it had adopted from earlier instances. Only exceptions link, and only to exceptions; symmetric. The same pair may appear once per instance that linked it. Set at the end of each run, so empty until then. |
| **comments** | [List[RecUserComment]](RecUserComment.md) | Required | User-authored comments attached to the result. Carried forward across runs. |
| **streak** | [RecResultStreak](RecResultStreak.md) | Optional | *No description available.* |
| **properties** | [Dict[str, PerpetualProperty]](PerpetualProperty.md) | Optional | Properties in the RecResult domain. Filterable and sortable. Always includes the properties the matching ruleset populates, with a null value where the result holds none yet. |
| **assigned_user** | **str** | Optional | The LUSID user id assigned to the result. |
| **assigned_role** | **str** | Optional | The LUSID IAM role id assigned to the result. |
| **current_user_capabilities** | [Dict[str, RecCapability]](RecCapability.md) | Required | The review operations that the calling user can try on the result, keyed by name: provideReviewDecision, assign and annotate. Every key is always present. Evaluated for the calling user at the asAt of the response, so it cannot be filtered or sorted on. A batch response uses the latest asAt. The endpoint for each operation checks its gates again. |
| **href** | **str** | Optional | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. |
| **version** | [Version](Version.md) | Optional | *No description available.* |
| **links** | [List[Link]](Link.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RecResult import RecResult

instance = RecResult(
    id="...",  # required — The id of the result within its instance: its rec type, result type and result number, e.g. &#39;Holding-break-3&#39;. Unique within the instance, and kept across its runs for as long as the result keeps its result type.
    result_number=0,  # required — The result&#39;s number within its result type. Kept across runs while the result keeps its type; never reused once assigned.
    first_run_seen=0,  # required — The run in which the result was first assigned its id.
    as_at_first_seen=datetime.now(),  # required — The runAsAt of the run in which the result first appeared in its instance, the run numbered firstRunSeen. Written once: re-runs leave it unchanged.
    rec_type="...",  # required — The type of rec that the result belongs to (e.g. Holding). Available values: Holding, CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, External, Instrument, LegalEntity, Portfolio, CustomEntity, Person.
    external_rec_type_name="...",  # optional — The client&#39;s name for an External rec type, as stamped from the matching ruleset&#39;s externalRecType when the run executed. Null for native rec types. Filterable.
    custom_entity_type="...",  # optional — The name of the custom entity type, which starts with ~. Set when the rec type is CustomEntity and null for every other rec type. Filterable.
    instance_id=RecInstanceId(...),  # required
    as_at_instantiated=datetime.now(),  # required — The asAt datetime at which the instance was first created.
    rec_definition_id=ResourceId(...),  # required
    rec_definition_display_name="...",  # required — The display name of the rec definition the rec was instantiated for, as it stood as-at instantiation. Not re-synchronised if the definition is later renamed.
    run_number=0,  # required — The run number within the instance. Increments with each re-run.
    run_as_at=datetime.now(),  # required — The asAt datetime at which the run happened.
    dates_reconciled=RecDatesReconciled(...),  # required
    result_type="...",  # required — The type of result. Exceptions: PartialMatch, PartialCross, Break. Non-exceptions: Match, Cross. Available values: Match, Cross, PartialMatch, PartialCross, Break.
    result_cardinality="...",  # required — The item cardinality of the result, read left to right (e.g. OneToOne, ManyToNone). Available values: OneToOne, OneToMany, ManyToOne, ManyToMany, OneToNone, ManyToNone, NoneToOne, NoneToMany, NoneToNone.
    result_life_cycle="...",  # required — The run-over-run change in the result, evaluated each run against the prior run. Available values: New, Unchanged, Changed, Cleared.
    exception=RecResultException(...),  # optional
    review=RecResultReview(...),  # required
    core_rules=[],  # required — The core matching rules and the values that pin this result to its reconciled position.
    aggregate_rules=[],  # required — The aggregate matching rules and their measured values.
    supplemental_attributes=[],  # required — Additional attribute values carried on the result for context. Do not contribute to matching or the result id.
    items=RecResultItemDetails(...),  # required
    linked_results=[],  # required — Results of other rec types whose items share an identifier with this result&#39;s items, established by the linking pass of the instance named in linkedInInstance over that instance&#39;s own results and the open exceptions it had adopted from earlier instances. Only exceptions link, and only to exceptions; symmetric. The same pair may appear once per instance that linked it. Set at the end of each run, so empty until then.
    comments=[],  # required — User-authored comments attached to the result. Carried forward across runs.
    streak=RecResultStreak(...),  # optional
    properties=PerpetualProperty(...),  # optional — Properties in the RecResult domain. Filterable and sortable. Always includes the properties the matching ruleset populates, with a null value where the result holds none yet.
    assigned_user="...",  # optional — The LUSID user id assigned to the result.
    assigned_role="...",  # optional — The LUSID IAM role id assigned to the result.
    current_user_capabilities=RecCapability(...),  # required — The review operations that the calling user can try on the result, keyed by name: provideReviewDecision, assign and annotate. Every key is always present. Evaluated for the calling user at the asAt of the response, so it cannot be filtered or sorted on. A batch response uses the latest asAt. The endpoint for each operation checks its gates again.
    href="...",  # optional — The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime.
    version=Version(...),  # optional
    links=[]  # optional
)
```

- [RecInstanceId](RecInstanceId.md)
- [ResourceId](ResourceId.md)
- [RecDatesReconciled](RecDatesReconciled.md)
- [RecResultException](RecResultException.md)
- [RecResultReview](RecResultReview.md)
- [CoreRuleValues](CoreRuleValues.md) — used in `core_rules`
- [AggregateRuleValues](AggregateRuleValues.md) — used in `aggregate_rules`
- [SupplementalAttributeValues](SupplementalAttributeValues.md) — used in `supplemental_attributes`
- [RecResultItemDetails](RecResultItemDetails.md)
- [RecLinkedResult](RecLinkedResult.md) — used in `linked_results`
- [RecUserComment](RecUserComment.md) — used in `comments`
- [RecResultStreak](RecResultStreak.md)
- [PerpetualProperty](PerpetualProperty.md) — used in `properties`
- [RecCapability](RecCapability.md) — used in `current_user_capabilities`
- [Version](Version.md)
- [Link](Link.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

