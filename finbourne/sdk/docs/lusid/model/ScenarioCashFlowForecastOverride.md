# ScenarioCashFlowForecastOverride

A document a scenario's loaded cash flows are read from on the cash ladder, ahead of the recipe's. A short form of  a recipe's result data rule for UnitResult/Valuation/Cashflows: what it leaves out is taken from the recipe's rule.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **document_code** | **str** | Required | The code of the document to read loaded cash flows (UnitResult/Valuation/Cashflows) from. 1 to 64 letters, digits, hyphens or underscores. |
| **scope** | **str** | Optional | The scope of the document in the structured result store. When absent, the scope of the recipe&#39;s rule for UnitResult/Valuation/Cashflows. |
| **supplier** | **str** | Optional | The supplier of the document, such as Client. When absent, the supplier of the recipe&#39;s rule for UnitResult/Valuation/Cashflows. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ScenarioCashFlowForecastOverride import ScenarioCashFlowForecastOverride

instance = ScenarioCashFlowForecastOverride(
    document_code="...",  # required — The code of the document to read loaded cash flows (UnitResult/Valuation/Cashflows) from. 1 to 64 letters, digits, hyphens or underscores.
    scope="...",  # optional — The scope of the document in the structured result store. When absent, the scope of the recipe&#39;s rule for UnitResult/Valuation/Cashflows.
    supplier="..."  # optional — The supplier of the document, such as Client. When absent, the supplier of the recipe&#39;s rule for UnitResult/Valuation/Cashflows.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

