# lusid.ExpressionsApi

All URIs are relative to *http://localhost*

Method | HTTP request | Description
------------- | ------------- | -------------
[**validate_expression**](ExpressionsApi.md#validate_expression) | **POST** /api/api/expressions/$validate | [EXPERIMENTAL] ValidateExpression: ValidateExpression


### Example

```python
from finbourne.sdk.exceptions import ApiException
from finbourne.sdk.extensions.configuration_options import ConfigurationOptions
from finbourne.sdk.services.lusid.models import *

from finbourne.sdk.extensions import (
  SyncApiClientFactory
)

from finbourne.sdk.services.lusid.api.expressions_api import ExpressionsApi

# opts = ConfigurationOptions()
# opts.total_timeout_ms = 30_000

# uncomment the below to use an api client factory with overrides
# api_client_factory = SyncApiClientFactory(opts=opts)

api_client_factory = SyncApiClientFactory()
api_instance = api_client_factory.build(ExpressionsApi)
```

---

# **validate_expression**
> ValidateExpressionResponse validateExpression = validate_expression(validate_expression_request)

[EXPERIMENTAL] ValidateExpression: ValidateExpression

Check whether an expression is valid as a filter, derived property formula, reconciliation rule, data quality  rule or custom data model condition, without saving anything. The expression is evaluated against either an  entity type or a relational dataset definition, and goes through the same checks as saving it in that usage.                An invalid expression returns a 200 with isValid false and the errors found, rather than a 400. A 400 means  the request itself is not valid, and a 404 that a dataset, custom entity type or custom data model it names  does not exist or cannot be read, or that the custom data model is not for the entity type.                For validateAs ReconciliationRule, entityType is a reconciliation type rather than a LUSID domain: Holding,  CashHolding, Valuation, InputTransaction, OutputTransaction, SettlementActivity, Instrument, LegalEntity,  Portfolio or Person, or a custom entity type named with a '~' prefix.                For validateAs CustomDataModelCondition, customDataModelId also checks the condition against the allowed and  required keys of that model and its parents. Without it only the grammar, the entity type and the Boolean  result are checked, so a condition reported valid may still be rejected when saved to a particular model.                expectedValueType and resolvedValueType are one of String, Decimal, DateTime, Boolean, StringList,  DecimalList, DateTimeList or BooleanList. Filter, DataQualityRule and CustomDataModelCondition expressions must  resolve to Boolean.

### Example

```python
api_instance = api_client_factory.build(ExpressionsApi)
validate_expression_request = ValidateExpressionRequest()
api_response = api_instance.validate_expression(validate_expression_request)
pprint(api_response)
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **validate_expression_request** | [**ValidateExpressionRequest**](../model/ValidateExpressionRequest.md)| The expression to validate and the usage to validate it as. | [required] 

### Return type

[**ValidateExpressionResponse**](../model/ValidateExpressionResponse.md)

### HTTP request headers

 - **Content-Type**: application/json-patch+json, application/json, text/json, application/*+json
 - **Accept**: text/plain, application/json, text/json

### HTTP response details
| Status code | Description | Response headers |
|-------------|-------------|------------------|
**200** | Whether the expression is valid, the value type it resolves to and any errors found. |  -  |
**400** | The details of the input related failure |  -  |
**404** | A relational dataset definition, custom entity type or custom data model named in the request does not exist or cannot be read, or the custom data model is not for the entity type. |  -  |
**0** | Error response |  -  |

[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../README.md)

