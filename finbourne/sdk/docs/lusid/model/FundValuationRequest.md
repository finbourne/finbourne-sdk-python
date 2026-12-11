# FundValuationRequest

Specification object for the parameters of a valuation
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **as_at** | **datetime** | Optional | The asAt date to use. |
| **metrics** | [List[AggregateSpec]](AggregateSpec.md) | Required | The set of specifications to calculate or retrieve during the valuation and present in the results. For example:  AggregateSpec(&#39;Valuation/PV&#39;,&#39;Sum&#39;) for returning the PV (present value) of holdings  AggregateSpec(&#39;Holding/default/Units&#39;,&#39;Sum&#39;) for returning the units of holidays  AggregateSpec(&#39;Instrument/default/LusidInstrumentId&#39;,&#39;Value&#39;) for returning the Lusid Instrument identifier |
| **group_by** | **List[str]** | Optional | The set of items by which to perform grouping. This primarily matters when one or more of the metric operators is a mapping  that reduces set size, e.g. sum or proportion. The group-by statement determines the set of keys by which to break the results out. |
| **filters** | [List[PropertyFilter]](PropertyFilter.md) | Optional | A set of filters to use to reduce the data found in a request. Equivalent to the &#39;where ...&#39; part of a Sql select statement.  For example, filter a set of values within a given range or matching a particular value. |
| **sort** | [List[OrderBySpec]](OrderBySpec.md) | Optional | A (possibly empty/null) set of specifications for how to order the results. |
| **equip_with_subtotals** | **bool** | Optional | Flag directing the Valuation call to populate the results with subtotals of aggregates. |
| **return_result_as_expanded_types** | **bool** | Optional | Financially meaningful results can be presented as either simple flat types or more complex expanded types.  For example, the present value (PV) of a holding could be represented either as a simple decimal (with currency implied)  or as a decimal-currency pair. This flag allows either representation to be returned. In the PV example,  the returned value would be the decimal-currency pair if this flag is true, or the decimal only if this flag is false. |
| **include_order_flow** | [OrderFlowConfiguration](OrderFlowConfiguration.md) | Optional | *No description available.* |
| **fund_valuation_schedule** | [FundValuationSchedule](FundValuationSchedule.md) | Required | *No description available.* |
| **market_data_overrides** | [MarketDataOverrides](MarketDataOverrides.md) | Optional | *No description available.* |
| **corporate_action_source_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **recipe_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **additional_recipes** | [List[AdditionalRecipeReference]](AdditionalRecipeReference.md) | Optional | Further recipes to value the same request under, each returned as one block of additionalResults as if it were the NAV type&#39;s recipe. Early access: off unless enabled for the client.  Each block keeps the NAV type&#39;s portfolios, timeline, closed period, pricing basis and notional dealing cost table. Not supported in audit mode. |
| **use_nav_type_additional_recipes** | **bool** | Optional | Also value under the additional recipes stored on the NAV type. A NAV type cannot store them yet, so this has no effect today. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.FundValuationRequest import FundValuationRequest

instance = FundValuationRequest(
    as_at=datetime.now(),  # optional — The asAt date to use.
    metrics=[],  # required — The set of specifications to calculate or retrieve during the valuation and present in the results. For example:  AggregateSpec(&#39;Valuation/PV&#39;,&#39;Sum&#39;) for returning the PV (present value) of holdings  AggregateSpec(&#39;Holding/default/Units&#39;,&#39;Sum&#39;) for returning the units of holidays  AggregateSpec(&#39;Instrument/default/LusidInstrumentId&#39;,&#39;Value&#39;) for returning the Lusid Instrument identifier
    group_by=,  # optional — The set of items by which to perform grouping. This primarily matters when one or more of the metric operators is a mapping  that reduces set size, e.g. sum or proportion. The group-by statement determines the set of keys by which to break the results out.
    filters=[],  # optional — A set of filters to use to reduce the data found in a request. Equivalent to the &#39;where ...&#39; part of a Sql select statement.  For example, filter a set of values within a given range or matching a particular value.
    sort=[],  # optional — A (possibly empty/null) set of specifications for how to order the results.
    equip_with_subtotals=True,  # optional — Flag directing the Valuation call to populate the results with subtotals of aggregates.
    return_result_as_expanded_types=True,  # optional — Financially meaningful results can be presented as either simple flat types or more complex expanded types.  For example, the present value (PV) of a holding could be represented either as a simple decimal (with currency implied)  or as a decimal-currency pair. This flag allows either representation to be returned. In the PV example,  the returned value would be the decimal-currency pair if this flag is true, or the decimal only if this flag is false.
    include_order_flow=OrderFlowConfiguration(...),  # optional
    fund_valuation_schedule=FundValuationSchedule(...),  # required
    market_data_overrides=MarketDataOverrides(...),  # optional
    corporate_action_source_id=ResourceId(...),  # optional
    recipe_id=ResourceId(...),  # optional
    additional_recipes=[],  # optional — Further recipes to value the same request under, each returned as one block of additionalResults as if it were the NAV type&#39;s recipe. Early access: off unless enabled for the client.  Each block keeps the NAV type&#39;s portfolios, timeline, closed period, pricing basis and notional dealing cost table. Not supported in audit mode.
    use_nav_type_additional_recipes=True  # optional — Also value under the additional recipes stored on the NAV type. A NAV type cannot store them yet, so this has no effect today.
)
```

- [AggregateSpec](AggregateSpec.md) — used in `metrics`
- [PropertyFilter](PropertyFilter.md) — used in `filters`
- [OrderBySpec](OrderBySpec.md) — used in `sort`
- [OrderFlowConfiguration](OrderFlowConfiguration.md)
- [FundValuationSchedule](FundValuationSchedule.md)
- [MarketDataOverrides](MarketDataOverrides.md)
- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [AdditionalRecipeReference](AdditionalRecipeReference.md) — used in `additional_recipes`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

