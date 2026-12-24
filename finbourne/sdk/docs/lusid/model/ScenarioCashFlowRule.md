# ScenarioCashFlowRule

What a scenario does to the cash flows it matches: a haircut, a delay of the payment date, or both. Rules are  read in order and only the first rule that matches a cash flow applies to it.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **rule_id** | **str** | Required | The identifier of the rule, unique within the scenario and compared exactly. Reported on each cash flow the rule applies to. |
| **filter** | **str** | Optional | An instrument filter in the language of a price shift&#39;s filter: eq, neq, gt, gte, lt, lte, in, and and or over name, lusidInstrumentId, assetClass, instrumentDefinition.instrumentType, domCcy, scope, identifiers[...] and properties[Instrument/{scope}/{code}]. When omitted the rule matches every instrument. |
| **flow_type** | **str** | Optional | The name of the cash flow type the rule matches, built in (such as &#39;Coupon&#39;) or the client&#39;s own. When omitted the rule matches every type. |
| **direction** | **str** | Optional | Which cash flows the rule matches by direction. One of &#39;Receive&#39;, &#39;Pay&#39; or &#39;Both&#39;. Defaults to &#39;Both&#39;. Available values: Both, Receive, Pay. |
| **haircut_type** | **str** | Optional | The form of the haircut. One of &#39;Flat&#39; or &#39;CumulativeAnnualised&#39;, as on a cash flow haircut rule. Requires exactly one of Rate and TermStructure. Available values: CumulativeAnnualised, Flat. |
| **rate** | **float** | Optional | The haircut rate as a fraction in the range [0, 1]. Requires HaircutType; exactly one of Rate and TermStructure may be given. |
| **term_structure** | [List[CashFlowHaircutTermPoint]](CashFlowHaircutTermPoint.md) | Optional | The haircut rate term structure, with a distinct positive tenor on each point, all in business days (BD), all in days or weeks (D, W), or all in months or years (M, Y). Requires HaircutType; exactly one of Rate and TermStructure may be given. |
| **delay** | **str** | Optional | How much later each matching payment is made, as a positive tenor such as &#39;3M&#39; or &#39;5BD&#39;, where BD counts weekdays. A rule needs a haircut, a delay or both. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ScenarioCashFlowRule import ScenarioCashFlowRule

instance = ScenarioCashFlowRule(
    rule_id="...",  # required — The identifier of the rule, unique within the scenario and compared exactly. Reported on each cash flow the rule applies to.
    filter="...",  # optional — An instrument filter in the language of a price shift&#39;s filter: eq, neq, gt, gte, lt, lte, in, and and or over name, lusidInstrumentId, assetClass, instrumentDefinition.instrumentType, domCcy, scope, identifiers[...] and properties[Instrument/{scope}/{code}]. When omitted the rule matches every instrument.
    flow_type="...",  # optional — The name of the cash flow type the rule matches, built in (such as &#39;Coupon&#39;) or the client&#39;s own. When omitted the rule matches every type.
    direction="...",  # optional — Which cash flows the rule matches by direction. One of &#39;Receive&#39;, &#39;Pay&#39; or &#39;Both&#39;. Defaults to &#39;Both&#39;. Available values: Both, Receive, Pay.
    haircut_type="...",  # optional — The form of the haircut. One of &#39;Flat&#39; or &#39;CumulativeAnnualised&#39;, as on a cash flow haircut rule. Requires exactly one of Rate and TermStructure. Available values: CumulativeAnnualised, Flat.
    rate=0.0,  # optional — The haircut rate as a fraction in the range [0, 1]. Requires HaircutType; exactly one of Rate and TermStructure may be given.
    term_structure=[],  # optional — The haircut rate term structure, with a distinct positive tenor on each point, all in business days (BD), all in days or weeks (D, W), or all in months or years (M, Y). Requires HaircutType; exactly one of Rate and TermStructure may be given.
    delay="..."  # optional — How much later each matching payment is made, as a positive tenor such as &#39;3M&#39; or &#39;5BD&#39;, where BD counts weekdays. A rule needs a haircut, a delay or both.
)
```

- [CashFlowHaircutTermPoint](CashFlowHaircutTermPoint.md) — used in `term_structure`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

