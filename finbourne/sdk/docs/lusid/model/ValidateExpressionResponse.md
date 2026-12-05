# ValidateExpressionResponse

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **entity_type** | **str** | Optional | The entity type the expression is evaluated against. For ReconciliationRule this is a reconciliation type: Holding, CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, Instrument, LegalEntity, Portfolio or Person. A custom entity type is named with a &#39;~&#39; prefix. Exactly one of this and relationalDatasetDefinitionId must be specified. |
| **relational_dataset_definition_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **expression** | **str** | Optional | The expression to validate. |
| **validate_as** | **str** | Optional | The kind of formula field to validate the expression as: Filter, DerivedPropertyFormula, ReconciliationRule, DataQualityRule or CustomDataModelCondition. A DerivedPropertyFormula is checked without knowing which property it derives, so a formula that refers back to that property, directly or through other derived properties, is reported valid but rejected when saved. Available values: Filter, DerivedPropertyFormula, ReconciliationRule, DataQualityRule, CustomDataModelCondition. |
| **expected_value_type** | **str** | Optional | The value type the expression must resolve to: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList or BooleanList. Filter, DataQualityRule and CustomDataModelCondition only accept Boolean. Available values: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList, BooleanList. |
| **custom_data_model_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **is_valid** | **bool** | Optional | Whether the expression is valid for the requested usage. |
| **resolved_value_type** | **str** | Optional | The value type the expression resolves to, when it is one of String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList or BooleanList. Available values: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList, BooleanList. |
| **errors** | [List[ExpressionError]](ExpressionError.md) | Optional | The problems found with the expression, each with where in the expression it arose. Empty when the expression is valid. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ValidateExpressionResponse import ValidateExpressionResponse

instance = ValidateExpressionResponse(
    entity_type="...",  # optional — The entity type the expression is evaluated against. For ReconciliationRule this is a reconciliation type: Holding, CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, Instrument, LegalEntity, Portfolio or Person. A custom entity type is named with a &#39;~&#39; prefix. Exactly one of this and relationalDatasetDefinitionId must be specified.
    relational_dataset_definition_id=ResourceId(...),  # optional
    expression="...",  # optional — The expression to validate.
    validate_as="...",  # optional — The kind of formula field to validate the expression as: Filter, DerivedPropertyFormula, ReconciliationRule, DataQualityRule or CustomDataModelCondition. A DerivedPropertyFormula is checked without knowing which property it derives, so a formula that refers back to that property, directly or through other derived properties, is reported valid but rejected when saved. Available values: Filter, DerivedPropertyFormula, ReconciliationRule, DataQualityRule, CustomDataModelCondition.
    expected_value_type="...",  # optional — The value type the expression must resolve to: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList or BooleanList. Filter, DataQualityRule and CustomDataModelCondition only accept Boolean. Available values: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList, BooleanList.
    custom_data_model_id=ResourceId(...),  # optional
    is_valid=True,  # optional — Whether the expression is valid for the requested usage.
    resolved_value_type="...",  # optional — The value type the expression resolves to, when it is one of String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList or BooleanList. Available values: String, Decimal, DateTime, Boolean, StringList, DecimalList, DateTimeList, BooleanList.
    errors=[]  # optional — The problems found with the expression, each with where in the expression it arose. Empty when the expression is valid.
)
```

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [ExpressionError](ExpressionError.md) — used in `errors`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

