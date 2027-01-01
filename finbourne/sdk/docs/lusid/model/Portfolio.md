# Portfolio

A portfolio of a particular type.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **href** | **str** | Optional | The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime. |
| **id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **type** | **str** | Required | The type of the portfolio. Available values: Transaction, Reference, DerivedTransaction, SimplePosition, Composite. |
| **display_name** | **str** | Required | The name of the portfolio. |
| **description** | **str** | Optional | The long form description of the portfolio. |
| **created** | **datetime** | Required | The effective datetime at which the portfolio was created. No transactions or constituents can be added to the portfolio before this date. |
| **enablement_date** | **datetime** | Optional | The effective datetime from which instrument events and corporate actions are generated and applied to the portfolio. Transactions and holdings booked to the portfolio contribute to holdings, valuations and other computed results from its creation date whatever the enablement date. Defaults to the portfolio&#39;s creation date when not explicitly set. |
| **parent_portfolio_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **parent_portfolio_ids** | [List[ResourceId]](ResourceId.md) | Optional | The scope and code of each portfolio this portfolio takes its contents from: the parent of a derived transaction portfolio, or the constituents of a composite portfolio at the effective date. Empty for a portfolio with no parent. |
| **version** | [Version](Version.md) | Optional | *No description available.* |
| **staged_modifications** | [StagedModificationsInfo](StagedModificationsInfo.md) | Optional | *No description available.* |
| **is_derived** | **bool** | Optional | Whether or not this is a derived portfolio. |
| **base_currency** | **str** | Optional | The base currency of the portfolio. |
| **properties** | [Dict[str, ModelProperty]](ModelProperty.md) | Optional | The requested portfolio properties. These will be from the &#39;Portfolio&#39; domain. |
| **relationships** | [List[Relationship]](Relationship.md) | Optional | A set of relationships associated to the portfolio. |
| **instrument_scopes** | **List[str]** | Optional | The instrument scope resolution strategy of this portfolio. |
| **accounting_method** | **str** | Optional | The AccountingMethod used for the portfolio. Available values: Default, AverageCost, FirstInFirstOut, LastInFirstOut, HighestCostFirst, LowestCostFirst, ProRateByUnits, ProRateByCost, ProRateByCostPortfolioCurrency, IntraDayThenFirstInFirstOut, LongTermHighestCostFirst, LongTermHighestCostFirstPortfolioCurrency, HighestCostFirstPortfolioCurrency, LowestCostFirstPortfolioCurrency, MaximumLossMinimumGain, MaximumLossMinimumGainPortfolioCurrency. |
| **amortisation_method** | **str** | Optional | The amortisation method used by the portfolio for the calculation. Available values: NoAmortisation, StraightLine, EffectiveYield, StraightLineSettlementDate, EffectiveYieldSettlementDate. |
| **transaction_type_scope** | **str** | Optional | The scope of the transaction types. |
| **cash_gain_loss_calculation_date** | **str** | Optional | The scope of the transaction types. |
| **instrument_event_configuration** | [InstrumentEventConfiguration](InstrumentEventConfiguration.md) | Optional | *No description available.* |
| **amortisation_rule_set_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **tax_rule_set_scope** | **str** | Optional | The scope of the tax rule sets for this portfolio. |
| **settlement_configuration** | [PortfolioSettlementConfiguration](PortfolioSettlementConfiguration.md) | Optional | *No description available.* |
| **transaction_exclusion_filter** | **str** | Optional | A filter expression that identifies transactions to exclude when building the transaction portfolio&#39;s transactions and holdings. Transactions matching this filter are flagged as excluded. |
| **tax_lot_selection_cost_basis** | **str** | Optional | The cost figure that cost-referencing accounting methods evaluate when selecting tax lots for a disposal. This can be: Cost or AmortisedCost. Defaults to Cost if not specified. Supply Default to explicitly reset it; a reset or never-configured basis reads back as absent. Available values: Default, Cost, AmortisedCost. |
| **fractional_units_true_up_configuration** | [FractionalUnitsTrueUpConfiguration](FractionalUnitsTrueUpConfiguration.md) | Optional | *No description available.* |
| **holdings_fungibility** | **str** | Optional | Whether the portfolio&#39;s holdings are fungible across the currencies of a currency group. This can be: Default or Enabled. Defaults to Default if not specified, which currently means holdings fungibility is not applied. Supply Default to explicitly reset it; a reset or never-configured flag reads back as absent. Available values: Default, Enabled. |
| **chargeable_gains_regime** | **str** | Optional | The chargeable gains regime the portfolio is elected into. This can be: Default or UkChargeableGains. Defaults to Default if not specified, which means no chargeable gains pooling is applied. Under UkChargeableGains, in-scope holdings (equities, preferred shares, fund share classes and simple instruments) are depleted under the UK chargeable gains rules regardless of the accounting method on the portfolio, transaction or custodian account; other holdings use the portfolio&#39;s accounting method. Supply Default to explicitly reset it; a reset or never-configured regime reads back as absent. Available values: Default, UkChargeableGains. |
| **loss_deferral_regime** | **str** | Optional | The loss deferral regime the portfolio is elected into. This can be: Default or UsWashSales. Defaults to Default if not specified, which means no loss deferral rule is applied. UsWashSales elects the portfolio into the US wash sale rule, which applies on top of the portfolio&#39;s accounting method. It requires a USD base currency and an accounting method other than AverageCost, cannot be combined with the UkChargeableGains chargeable gains regime, and is only available to domains that have been enabled for it. Supply Default to explicitly reset it; a reset or never-configured regime reads back as absent. Available values: Default, UsWashSales. |
| **amortisation_horizon** | [AmortisationHorizon](AmortisationHorizon.md) | Optional | *No description available.* |
| **amortisation_recognition_schedule** | [AmortisationRecognitionSchedule](AmortisationRecognitionSchedule.md) | Optional | *No description available.* |
| **wht_parameters** | [WhtParameters](WhtParameters.md) | Optional | *No description available.* |
| **time_zone_conventions** | [PortfolioTimeZoneConventions](PortfolioTimeZoneConventions.md) | Optional | *No description available.* |
| **links** | [List[Link]](Link.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.Portfolio import Portfolio

instance = Portfolio(
    href="...",  # optional — The specific Uniform Resource Identifier (URI) for this resource at the requested effective and asAt datetime.
    id=ResourceId(...),  # required
    type="...",  # required — The type of the portfolio. Available values: Transaction, Reference, DerivedTransaction, SimplePosition, Composite.
    display_name="...",  # required — The name of the portfolio.
    description="...",  # optional — The long form description of the portfolio.
    created=datetime.now(),  # required — The effective datetime at which the portfolio was created. No transactions or constituents can be added to the portfolio before this date.
    enablement_date=datetime.now(),  # optional — The effective datetime from which instrument events and corporate actions are generated and applied to the portfolio. Transactions and holdings booked to the portfolio contribute to holdings, valuations and other computed results from its creation date whatever the enablement date. Defaults to the portfolio&#39;s creation date when not explicitly set.
    parent_portfolio_id=ResourceId(...),  # optional
    parent_portfolio_ids=[],  # optional — The scope and code of each portfolio this portfolio takes its contents from: the parent of a derived transaction portfolio, or the constituents of a composite portfolio at the effective date. Empty for a portfolio with no parent.
    version=Version(...),  # optional
    staged_modifications=StagedModificationsInfo(...),  # optional
    is_derived=True,  # optional — Whether or not this is a derived portfolio.
    base_currency="...",  # optional — The base currency of the portfolio.
    properties=ModelProperty(...),  # optional — The requested portfolio properties. These will be from the &#39;Portfolio&#39; domain.
    relationships=[],  # optional — A set of relationships associated to the portfolio.
    instrument_scopes=,  # optional — The instrument scope resolution strategy of this portfolio.
    accounting_method="...",  # optional — The AccountingMethod used for the portfolio. Available values: Default, AverageCost, FirstInFirstOut, LastInFirstOut, HighestCostFirst, LowestCostFirst, ProRateByUnits, ProRateByCost, ProRateByCostPortfolioCurrency, IntraDayThenFirstInFirstOut, LongTermHighestCostFirst, LongTermHighestCostFirstPortfolioCurrency, HighestCostFirstPortfolioCurrency, LowestCostFirstPortfolioCurrency, MaximumLossMinimumGain, MaximumLossMinimumGainPortfolioCurrency.
    amortisation_method="...",  # optional — The amortisation method used by the portfolio for the calculation. Available values: NoAmortisation, StraightLine, EffectiveYield, StraightLineSettlementDate, EffectiveYieldSettlementDate.
    transaction_type_scope="...",  # optional — The scope of the transaction types.
    cash_gain_loss_calculation_date="...",  # optional — The scope of the transaction types.
    instrument_event_configuration=InstrumentEventConfiguration(...),  # optional
    amortisation_rule_set_id=ResourceId(...),  # optional
    tax_rule_set_scope="...",  # optional — The scope of the tax rule sets for this portfolio.
    settlement_configuration=PortfolioSettlementConfiguration(...),  # optional
    transaction_exclusion_filter="...",  # optional — A filter expression that identifies transactions to exclude when building the transaction portfolio&#39;s transactions and holdings. Transactions matching this filter are flagged as excluded.
    tax_lot_selection_cost_basis="...",  # optional — The cost figure that cost-referencing accounting methods evaluate when selecting tax lots for a disposal. This can be: Cost or AmortisedCost. Defaults to Cost if not specified. Supply Default to explicitly reset it; a reset or never-configured basis reads back as absent. Available values: Default, Cost, AmortisedCost.
    fractional_units_true_up_configuration=FractionalUnitsTrueUpConfiguration(...),  # optional
    holdings_fungibility="...",  # optional — Whether the portfolio&#39;s holdings are fungible across the currencies of a currency group. This can be: Default or Enabled. Defaults to Default if not specified, which currently means holdings fungibility is not applied. Supply Default to explicitly reset it; a reset or never-configured flag reads back as absent. Available values: Default, Enabled.
    chargeable_gains_regime="...",  # optional — The chargeable gains regime the portfolio is elected into. This can be: Default or UkChargeableGains. Defaults to Default if not specified, which means no chargeable gains pooling is applied. Under UkChargeableGains, in-scope holdings (equities, preferred shares, fund share classes and simple instruments) are depleted under the UK chargeable gains rules regardless of the accounting method on the portfolio, transaction or custodian account; other holdings use the portfolio&#39;s accounting method. Supply Default to explicitly reset it; a reset or never-configured regime reads back as absent. Available values: Default, UkChargeableGains.
    loss_deferral_regime="...",  # optional — The loss deferral regime the portfolio is elected into. This can be: Default or UsWashSales. Defaults to Default if not specified, which means no loss deferral rule is applied. UsWashSales elects the portfolio into the US wash sale rule, which applies on top of the portfolio&#39;s accounting method. It requires a USD base currency and an accounting method other than AverageCost, cannot be combined with the UkChargeableGains chargeable gains regime, and is only available to domains that have been enabled for it. Supply Default to explicitly reset it; a reset or never-configured regime reads back as absent. Available values: Default, UsWashSales.
    amortisation_horizon=AmortisationHorizon(...),  # optional
    amortisation_recognition_schedule=AmortisationRecognitionSchedule(...),  # optional
    wht_parameters=WhtParameters(...),  # optional
    time_zone_conventions=PortfolioTimeZoneConventions(...),  # optional
    links=[]  # optional
)
```

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md) — used in `parent_portfolio_ids`
- [Version](Version.md)
- [StagedModificationsInfo](StagedModificationsInfo.md)
- [ModelProperty](ModelProperty.md) — used in `properties`
- [Relationship](Relationship.md) — used in `relationships`
- [InstrumentEventConfiguration](InstrumentEventConfiguration.md)
- [ResourceId](ResourceId.md)
- [PortfolioSettlementConfiguration](PortfolioSettlementConfiguration.md)
- [FractionalUnitsTrueUpConfiguration](FractionalUnitsTrueUpConfiguration.md)
- [AmortisationHorizon](AmortisationHorizon.md)
- [AmortisationRecognitionSchedule](AmortisationRecognitionSchedule.md)
- [WhtParameters](WhtParameters.md)
- [PortfolioTimeZoneConventions](PortfolioTimeZoneConventions.md)
- [Link](Link.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

