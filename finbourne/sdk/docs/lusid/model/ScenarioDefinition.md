# ScenarioDefinition

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **scope** | **str** | Required | *No description available.* |
| **code** | **str** | Required | *No description available.* |
| **display_name** | **str** | Optional | *No description available.* |
| **description** | **str** | Optional | *No description available.* |
| **short_code** | **str** | Optional | A short, memorable identifier for the scenario, for use in reporting. Optional on upsert:  when omitted, reads return a value inferred from the display name (falling back to the  code) rather than null; the inferred value is computed fresh on every read and is never  persisted. When supplied, the value is stored and returned verbatim. Independent of  scenarioType. |
| **scenario_type** | **str** | Required | Classifies the scenario. Required on upsert; supported string (enumeration) values are:  [Historical, Regulatory, Hypothetical]. Independent of shortCode. Available values: Historical, Regulatory, Hypothetical. |
| **shifts** | [List[ScenarioShiftDefinition]](ScenarioShiftDefinition.md) | Optional | *No description available.* |
| **cash_flow_rules** | [List[ScenarioCashFlowRule]](ScenarioCashFlowRule.md) | Optional | What the scenario does to cash flows: a haircut, a delay of the payment date, or both. Rules are read in order and only the first rule that matches a cash flow applies to it. At most 200. Empty when not given. |
| **liquidity_schedule** | [List[LiquidityScheduleRow]](LiquidityScheduleRow.md) | Optional | How fast holdings can be sold or redeemed under the scenario. Rows are read in order and only the first row that matches a holding applies to it. At most 200. Empty when not given. |
| **cash_flow_forecast_overrides** | [List[ScenarioCashFlowForecastOverride]](ScenarioCashFlowForecastOverride.md) | Optional | Documents this scenario&#39;s loaded cash flows are read from on the cash ladder, in order and ahead of the document the recipe names. At most 10. Empty when not given. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ScenarioDefinition import ScenarioDefinition

instance = ScenarioDefinition(
    scope="...",  # required
    code="...",  # required
    display_name="...",  # optional
    description="...",  # optional
    short_code="...",  # optional — A short, memorable identifier for the scenario, for use in reporting. Optional on upsert:  when omitted, reads return a value inferred from the display name (falling back to the  code) rather than null; the inferred value is computed fresh on every read and is never  persisted. When supplied, the value is stored and returned verbatim. Independent of  scenarioType.
    scenario_type="...",  # required — Classifies the scenario. Required on upsert; supported string (enumeration) values are:  [Historical, Regulatory, Hypothetical]. Independent of shortCode. Available values: Historical, Regulatory, Hypothetical.
    shifts=[],  # optional
    cash_flow_rules=[],  # optional — What the scenario does to cash flows: a haircut, a delay of the payment date, or both. Rules are read in order and only the first rule that matches a cash flow applies to it. At most 200. Empty when not given.
    liquidity_schedule=[],  # optional — How fast holdings can be sold or redeemed under the scenario. Rows are read in order and only the first row that matches a holding applies to it. At most 200. Empty when not given.
    cash_flow_forecast_overrides=[]  # optional — Documents this scenario&#39;s loaded cash flows are read from on the cash ladder, in order and ahead of the document the recipe names. At most 10. Empty when not given.
)
```

- [ScenarioShiftDefinition](ScenarioShiftDefinition.md)
- [ScenarioCashFlowRule](ScenarioCashFlowRule.md) — used in `cash_flow_rules`
- [LiquidityScheduleRow](LiquidityScheduleRow.md) — used in `liquidity_schedule`
- [ScenarioCashFlowForecastOverride](ScenarioCashFlowForecastOverride.md) — used in `cash_flow_forecast_overrides`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

