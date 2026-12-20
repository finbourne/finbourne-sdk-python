# SubscriptionDefinition

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **scope** | **str** | Required | *No description available.* |
| **code** | **str** | Required | *No description available.* |
| **display_name** | **str** | Optional | *No description available.* |
| **description** | **str** | Optional | *No description available.* |
| **portfolio_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **timeline_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **timeline_property** | **str** | Optional | A portfolio property key (Portfolio/scope/code) naming a perpetual portfolio property whose value  (scope/code) identifies the timeline for each portfolio. Mutually exclusive with timelineId.  The property must be defined, with a data type of value type ResourceId or String. |
| **portfolio_filter** | **str** | Optional | A filter, in the syntax of the list portfolios filter, that narrows a wildcard portfolioId to the portfolios  of the scope that match it. Only valid when portfolioId.code is \&quot;*\&quot;. It may use the portfolio&#39;s own fields and  its perpetual Portfolio properties; time-variant and derived properties and relationships are not supported.  A portfolio that starts or stops matching joins or leaves the subscription. |
| **address_keys** | **List[str]** | Optional | The set of addresses the subscriber wishes to receive. |
| **by_tax_lots** | **bool** | Optional | *No description available.* |
| **subscription_type** | **str** | Required | Required. The kind of data the subscription streams: before/after effects per  holding (holdings), the transactions themselves (transactions), or each changed holding&#39;s  complete current state (positions). Address keys and byTaxLots are not valid for a  transactions subscription. Available values: Holdings, Transactions, Positions. |
| **start_effective_at** | **datetime** | Optional | *No description available.* |
| **end_effective_at** | **datetime** | Optional | Deprecated and no longer honoured: a fixed forward date stops being a forward view once  the live edge passes it. Use effectiveForwardDays instead. Still accepted and echoed back  so existing subscriptions keep round-tripping. |
| **effective_forward_days** | **int** | Optional | How far forward the subscription reports, as a number of calendar days past the live  edge — a rolling forward view that advances as time passes. |
| **instrument_identifiers** | **List[str]** | Optional | The instrument identifiers each published change carries, as Instrument/default/{type} property keys, for  example Instrument/default/ClientInternal. Each must name an instrument identifier type. At most 5. |
| **report_currency** | **str** | Optional | The currency the report-currency values are given in, as a three-letter ISO code stored upper-case. Required  when addressKeys names any key other than the quantity, cost, current face, notional cost, variation margin  and currency keys: Holding/Units, Holding/SettledUnits, Holding/Cost/Dom, Holding/Cost/Pfolio,  Holding/CurrentFace, Holding/NotionalCost, Holding/VariationMargin, Holding/VariationMarginInPortfolioCcy,  Holding/HoldingType, Holding/DomCcy and Holding/PortfolioCcy. Not valid for a transactions subscription. |
| **transaction_properties** | **List[str]** | Optional | The property keys each published transaction carries, as for propertyKeys on the transactions API, for example  Transaction/MyScope/Broker or Instrument/MyScope/Sector. Each must be defined, in the Transaction, Instrument,  Leg or Portfolio domain, and readable by the caller; a derived property is supported. Each transaction  carries these keys as well as its stored properties and the system properties, each key once. At most 20.  Only valid for a transactions subscription. |
| **period_notifications_timeline_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.SubscriptionDefinition import SubscriptionDefinition

instance = SubscriptionDefinition(
    scope="...",  # required
    code="...",  # required
    display_name="...",  # optional
    description="...",  # optional
    portfolio_id=ResourceId(...),  # required
    timeline_id=ResourceId(...),  # optional
    timeline_property="...",  # optional — A portfolio property key (Portfolio/scope/code) naming a perpetual portfolio property whose value  (scope/code) identifies the timeline for each portfolio. Mutually exclusive with timelineId.  The property must be defined, with a data type of value type ResourceId or String.
    portfolio_filter="...",  # optional — A filter, in the syntax of the list portfolios filter, that narrows a wildcard portfolioId to the portfolios  of the scope that match it. Only valid when portfolioId.code is \&quot;*\&quot;. It may use the portfolio&#39;s own fields and  its perpetual Portfolio properties; time-variant and derived properties and relationships are not supported.  A portfolio that starts or stops matching joins or leaves the subscription.
    address_keys=,  # optional — The set of addresses the subscriber wishes to receive.
    by_tax_lots=True,  # optional
    subscription_type="...",  # required — Required. The kind of data the subscription streams: before/after effects per  holding (holdings), the transactions themselves (transactions), or each changed holding&#39;s  complete current state (positions). Address keys and byTaxLots are not valid for a  transactions subscription. Available values: Holdings, Transactions, Positions.
    start_effective_at=datetime.now(),  # optional
    end_effective_at=datetime.now(),  # optional — Deprecated and no longer honoured: a fixed forward date stops being a forward view once  the live edge passes it. Use effectiveForwardDays instead. Still accepted and echoed back  so existing subscriptions keep round-tripping.
    effective_forward_days=0,  # optional — How far forward the subscription reports, as a number of calendar days past the live  edge — a rolling forward view that advances as time passes.
    instrument_identifiers=,  # optional — The instrument identifiers each published change carries, as Instrument/default/{type} property keys, for  example Instrument/default/ClientInternal. Each must name an instrument identifier type. At most 5.
    report_currency="...",  # optional — The currency the report-currency values are given in, as a three-letter ISO code stored upper-case. Required  when addressKeys names any key other than the quantity, cost, current face, notional cost, variation margin  and currency keys: Holding/Units, Holding/SettledUnits, Holding/Cost/Dom, Holding/Cost/Pfolio,  Holding/CurrentFace, Holding/NotionalCost, Holding/VariationMargin, Holding/VariationMarginInPortfolioCcy,  Holding/HoldingType, Holding/DomCcy and Holding/PortfolioCcy. Not valid for a transactions subscription.
    transaction_properties=,  # optional — The property keys each published transaction carries, as for propertyKeys on the transactions API, for example  Transaction/MyScope/Broker or Instrument/MyScope/Sector. Each must be defined, in the Transaction, Instrument,  Leg or Portfolio domain, and readable by the caller; a derived property is supported. Each transaction  carries these keys as well as its stored properties and the system properties, each key once. At most 20.  Only valid for a transactions subscription.
    period_notifications_timeline_id=ResourceId(...)  # optional
)
```

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

