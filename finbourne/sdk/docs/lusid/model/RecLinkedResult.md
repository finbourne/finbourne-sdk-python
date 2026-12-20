# RecLinkedResult

A rec result of a different rec type whose items share an identifier with this result's items, the keys that  established the link, and the instance whose run established it. Links are symmetric: the linked result carries  one back with the same linkedInInstance.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **id** | **str** | Required | The id of the linked result, as carried in that result&#39;s own id field, e.g. &#39;CashHolding-break-3&#39;. Unique within the linked result&#39;s own instance. |
| **rec_type** | **str** | Required | The rec type of the linked result. Always differs from this result&#39;s rec type. Available values: Holding, CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, External, Instrument, LegalEntity, Portfolio, CustomEntity, Person. |
| **linked_by** | [RecLinkedBy](RecLinkedBy.md) | Required | *No description available.* |
| **instance** | [RecLinkedResultInstance](RecLinkedResultInstance.md) | Required | *No description available.* |
| **linked_in_instance** | [RecInstanceId](RecInstanceId.md) | Required | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RecLinkedResult import RecLinkedResult

instance = RecLinkedResult(
    id="...",  # required — The id of the linked result, as carried in that result&#39;s own id field, e.g. &#39;CashHolding-break-3&#39;. Unique within the linked result&#39;s own instance.
    rec_type="...",  # required — The rec type of the linked result. Always differs from this result&#39;s rec type. Available values: Holding, CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, External, Instrument, LegalEntity, Portfolio, CustomEntity, Person.
    linked_by=RecLinkedBy(...),  # required
    instance=RecLinkedResultInstance(...),  # required
    linked_in_instance=RecInstanceId(...)  # required
)
```

- [RecLinkedBy](RecLinkedBy.md)
- [RecLinkedResultInstance](RecLinkedResultInstance.md)
- [RecInstanceId](RecInstanceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

