# NavType

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **status** | **str** | Required | The Status of the Nav Type: Active, Inactive or InFlux. A follower added to a leader that already has finalised valuation points is InFlux until those points have been back-filled for it; it cannot be reported on while InFlux. Available values: Active, Inactive, InFlux. |
| **reporting_from_valuation_point_code** | **str** | Optional | The code of the earliest of the leader&#39;s finalised valuation points a back-filled follower Nav Type can be reported from. That point carries the true-up of every earlier period the back-fill could not value and is reported with the status Initialising. Read-only; not set on a leader, on a follower that needed no back-fill, or while the follower is InFlux. |
| **code** | **str** | Optional | The Code for the Nav Type. Must be unique within the Fund. |
| **display_name** | **str** | Optional | The Display Name for the Nav Type. Must be unique within the Fund. |
| **description** | **str** | Optional | The Description for the Nav Type. |
| **chart_of_accounts_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **posting_module_codes** | **List[str]** | Optional | The Posting Module Codes from which the rules to be applied are retrieved. |
| **cleardown_module_codes** | **List[str]** | Optional | The Cleardown Module Codes from which the rules to be applied are retrieved. |
| **settlement_configuration** | [NavSettlementConfiguration](NavSettlementConfiguration.md) | Required | *No description available.* |
| **valuation_recipe_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **holding_recipe_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **accounting_method** | **str** | Required | Determines the accounting treatment given to the simple position portfolio&#39;s tax lots. A non-default value is required. Available values: AverageCost, FirstInFirstOut, LastInFirstOut, HighestCostFirst, LowestCostFirst, ProRateByUnits, ProRateByCost, ProRateByCostPortfolioCurrency, IntraDayThenFirstInFirstOut, LongTermHighestCostFirst, LongTermHighestCostFirstPortfolioCurrency, HighestCostFirstPortfolioCurrency, LowestCostFirstPortfolioCurrency, MaximumLossMinimumGain, MaximumLossMinimumGainPortfolioCurrency. |
| **sub_holding_keys** | **List[str]** | Optional | A set of unique transaction properties to group the derived transaction portfolio&#39;s holdings by, perhaps for strategy tagging. Each property must be from the &#39;Transaction&#39; domain and identified by a key in the format {domain}/{scope}/{code}, for example &#39;Transaction/strategies/quantsignal&#39;. See https://support.lusid.com/docs/how-do-i-register-sub-holding-keys-shks-with-a-portfolio for more information. |
| **amortisation_method** | **str** | Required | The amortisation method used by the portfolio for the calculation. Available values: NoAmortisation, StraightLine, EffectiveYield, StraightLineSettlementDate, EffectiveYieldSettlementDate. |
| **amortisation_horizon** | [AmortisationHorizon](AmortisationHorizon.md) | Optional | *No description available.* |
| **transaction_type_scope** | **str** | Required | The scope of the transaction types. |
| **cash_gain_loss_calculation_date** | **str** | Required | The option when the Cash Gain Loss to be calulated, TransactionDate/SettlementDate. A non-default value is required. Available values: SettlementDate, TransactionDate. |
| **amortisation_rule_set_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **leader_nav_type_code** | **str** | Optional | The code of the Nav Type that this Nav Type will follow when set. |
| **transaction_template_scope** | **str** | Required | The Transaction Template Scope used by the NavType. |
| **transaction_exclusion_filter** | **str** | Optional | Optional filter expression to exclude specific transactions from this NavType&#39;s derived portfolios. The filter can reference Transaction, Portfolio, or Instrument fields and properties. The filter can be changed by patching the NavType, which propagates it to the NavType&#39;s derived portfolios. A NavType never inherits the filter of the Fund&#39;s portfolios: omitting the filter, or setting it to an empty string, means no filter. A transaction amended across a Final valuation point so that it newly matches the filter is reversed in the next valuation point, and one amended so that it stops matching is posted in the next valuation point as a true-up. |
| **pricing_basis** | **str** | Optional | The side of the quote this Nav Type values the fund on: Mid, Bid or Ask. Overrides the pricing basis of the valuation recipe&#39;s market options for this Nav Type only, so a bid NAV and an ask NAV can share one recipe. Omit it to value on the recipe&#39;s own pricing basis. Available values: Mid, Bid, Ask. |
| **swing_pricing** | [SwingPricingRule](SwingPricingRule.md) | Optional | *No description available.* |
| **notional_dealing_cost_table_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **valuation_template_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **chargeable_gains_regime** | **str** | Optional | The chargeable gains regime the Nav Type&#39;s derived portfolio is elected into. This can be: Default or UkChargeableGains. Omit it, or supply Default, to leave the derived portfolio inheriting its parent portfolio&#39;s regime. Under UkChargeableGains, in-scope holdings in the derived portfolio are depleted under the UK chargeable gains rules regardless of the Nav Type&#39;s accounting method; it requires the Fund&#39;s base currency to be GBP. Available values: Default, UkChargeableGains. |
| **loss_deferral_regime** | **str** | Optional | The loss deferral regime the Nav Type&#39;s derived portfolio is elected into. This can be: Default or UsWashSales. Omit it, or supply Default, to leave the derived portfolio inheriting its parent portfolio&#39;s regime. UsWashSales elects the derived portfolio into the US wash sale rule, on top of the Nav Type&#39;s accounting method; it requires the Fund&#39;s base currency to be USD and an accounting method other than AverageCost, cannot be combined with the UkChargeableGains chargeable gains regime on the same Nav Type, and is only available to domains that have been enabled for it. Available values: Default, UsWashSales. |
| **cash_cost_relief_method** | **str** | Optional | How this Nav Type relieves base cost when a cash position&#39;s local balance reduces towards zero. This can be: AverageCost or SettlementAmount. Omit it, or supply AverageCost, and a cash disposal releases the position&#39;s average base cost and posts the difference to the contra leg as realised FX on the settlement date. Under SettlementAmount, a cash disposal releases the base amount at which the contra leg of the same transaction is posted, so the settlement nets to nil in base currency and no realised FX is posted on the cash leg; the cash position then carries the unrecognised FX in its base cost until the deemed exposure event recognises it. It cannot be combined with calculateTradeDateToSettlementFxPnL, whether set on the Nav Type&#39;s settlement configuration or inherited from a portfolio&#39;s; a valuation point on the Nav Type fails while a transaction type in its scope turns calculateTradeDateToSettlementFxPnL on for a movement; and it can be changed on an existing Nav Type only while the Nav Type has no positions. Available values: AverageCost, SettlementAmount. |
| **share_class_closure_residual_account** | **str** | Optional | The code of the account in this Nav Type&#39;s chart of accounts that a share class&#39;s residual NAV is written off into when the class is redeemed to zero units in issue with a residual within the Fund&#39;s share class closure tolerance: a fund-level P&amp;L account, so the residual is apportioned to the remaining classes like any other fund P&amp;L. System journal entry lines book the residual on it twice, under the class&#39;s key and at fund level, so the class gives it up and the fund takes it with dealing untouched; they appear in the journal entry lines and trial balance from the valuation point that wrote it off onwards. Omit it to leave such a class keeping its residual, which the valuation point reports. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.NavType import NavType

instance = NavType(
    status="...",  # required — The Status of the Nav Type: Active, Inactive or InFlux. A follower added to a leader that already has finalised valuation points is InFlux until those points have been back-filled for it; it cannot be reported on while InFlux. Available values: Active, Inactive, InFlux.
    reporting_from_valuation_point_code="...",  # optional — The code of the earliest of the leader&#39;s finalised valuation points a back-filled follower Nav Type can be reported from. That point carries the true-up of every earlier period the back-fill could not value and is reported with the status Initialising. Read-only; not set on a leader, on a follower that needed no back-fill, or while the follower is InFlux.
    code="...",  # optional — The Code for the Nav Type. Must be unique within the Fund.
    display_name="...",  # optional — The Display Name for the Nav Type. Must be unique within the Fund.
    description="...",  # optional — The Description for the Nav Type.
    chart_of_accounts_id=ResourceId(...),  # required
    posting_module_codes=,  # optional — The Posting Module Codes from which the rules to be applied are retrieved.
    cleardown_module_codes=,  # optional — The Cleardown Module Codes from which the rules to be applied are retrieved.
    settlement_configuration=NavSettlementConfiguration(...),  # required
    valuation_recipe_id=ResourceId(...),  # required
    holding_recipe_id=ResourceId(...),  # required
    accounting_method="...",  # required — Determines the accounting treatment given to the simple position portfolio&#39;s tax lots. A non-default value is required. Available values: AverageCost, FirstInFirstOut, LastInFirstOut, HighestCostFirst, LowestCostFirst, ProRateByUnits, ProRateByCost, ProRateByCostPortfolioCurrency, IntraDayThenFirstInFirstOut, LongTermHighestCostFirst, LongTermHighestCostFirstPortfolioCurrency, HighestCostFirstPortfolioCurrency, LowestCostFirstPortfolioCurrency, MaximumLossMinimumGain, MaximumLossMinimumGainPortfolioCurrency.
    sub_holding_keys=,  # optional — A set of unique transaction properties to group the derived transaction portfolio&#39;s holdings by, perhaps for strategy tagging. Each property must be from the &#39;Transaction&#39; domain and identified by a key in the format {domain}/{scope}/{code}, for example &#39;Transaction/strategies/quantsignal&#39;. See https://support.lusid.com/docs/how-do-i-register-sub-holding-keys-shks-with-a-portfolio for more information.
    amortisation_method="...",  # required — The amortisation method used by the portfolio for the calculation. Available values: NoAmortisation, StraightLine, EffectiveYield, StraightLineSettlementDate, EffectiveYieldSettlementDate.
    amortisation_horizon=AmortisationHorizon(...),  # optional
    transaction_type_scope="...",  # required — The scope of the transaction types.
    cash_gain_loss_calculation_date="...",  # required — The option when the Cash Gain Loss to be calulated, TransactionDate/SettlementDate. A non-default value is required. Available values: SettlementDate, TransactionDate.
    amortisation_rule_set_id=ResourceId(...),  # optional
    leader_nav_type_code="...",  # optional — The code of the Nav Type that this Nav Type will follow when set.
    transaction_template_scope="...",  # required — The Transaction Template Scope used by the NavType.
    transaction_exclusion_filter="...",  # optional — Optional filter expression to exclude specific transactions from this NavType&#39;s derived portfolios. The filter can reference Transaction, Portfolio, or Instrument fields and properties. The filter can be changed by patching the NavType, which propagates it to the NavType&#39;s derived portfolios. A NavType never inherits the filter of the Fund&#39;s portfolios: omitting the filter, or setting it to an empty string, means no filter. A transaction amended across a Final valuation point so that it newly matches the filter is reversed in the next valuation point, and one amended so that it stops matching is posted in the next valuation point as a true-up.
    pricing_basis="...",  # optional — The side of the quote this Nav Type values the fund on: Mid, Bid or Ask. Overrides the pricing basis of the valuation recipe&#39;s market options for this Nav Type only, so a bid NAV and an ask NAV can share one recipe. Omit it to value on the recipe&#39;s own pricing basis. Available values: Mid, Bid, Ask.
    swing_pricing=SwingPricingRule(...),  # optional
    notional_dealing_cost_table_id=ResourceId(...),  # optional
    valuation_template_id=ResourceId(...),  # optional
    chargeable_gains_regime="...",  # optional — The chargeable gains regime the Nav Type&#39;s derived portfolio is elected into. This can be: Default or UkChargeableGains. Omit it, or supply Default, to leave the derived portfolio inheriting its parent portfolio&#39;s regime. Under UkChargeableGains, in-scope holdings in the derived portfolio are depleted under the UK chargeable gains rules regardless of the Nav Type&#39;s accounting method; it requires the Fund&#39;s base currency to be GBP. Available values: Default, UkChargeableGains.
    loss_deferral_regime="...",  # optional — The loss deferral regime the Nav Type&#39;s derived portfolio is elected into. This can be: Default or UsWashSales. Omit it, or supply Default, to leave the derived portfolio inheriting its parent portfolio&#39;s regime. UsWashSales elects the derived portfolio into the US wash sale rule, on top of the Nav Type&#39;s accounting method; it requires the Fund&#39;s base currency to be USD and an accounting method other than AverageCost, cannot be combined with the UkChargeableGains chargeable gains regime on the same Nav Type, and is only available to domains that have been enabled for it. Available values: Default, UsWashSales.
    cash_cost_relief_method="...",  # optional — How this Nav Type relieves base cost when a cash position&#39;s local balance reduces towards zero. This can be: AverageCost or SettlementAmount. Omit it, or supply AverageCost, and a cash disposal releases the position&#39;s average base cost and posts the difference to the contra leg as realised FX on the settlement date. Under SettlementAmount, a cash disposal releases the base amount at which the contra leg of the same transaction is posted, so the settlement nets to nil in base currency and no realised FX is posted on the cash leg; the cash position then carries the unrecognised FX in its base cost until the deemed exposure event recognises it. It cannot be combined with calculateTradeDateToSettlementFxPnL, whether set on the Nav Type&#39;s settlement configuration or inherited from a portfolio&#39;s; a valuation point on the Nav Type fails while a transaction type in its scope turns calculateTradeDateToSettlementFxPnL on for a movement; and it can be changed on an existing Nav Type only while the Nav Type has no positions. Available values: AverageCost, SettlementAmount.
    share_class_closure_residual_account="..."  # optional — The code of the account in this Nav Type&#39;s chart of accounts that a share class&#39;s residual NAV is written off into when the class is redeemed to zero units in issue with a residual within the Fund&#39;s share class closure tolerance: a fund-level P&amp;L account, so the residual is apportioned to the remaining classes like any other fund P&amp;L. System journal entry lines book the residual on it twice, under the class&#39;s key and at fund level, so the class gives it up and the fund takes it with dealing untouched; they appear in the journal entry lines and trial balance from the valuation point that wrote it off onwards. Omit it to leave such a class keeping its residual, which the valuation point reports.
)
```

- [ResourceId](ResourceId.md)
- [NavSettlementConfiguration](NavSettlementConfiguration.md)
- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [AmortisationHorizon](AmortisationHorizon.md)
- [ResourceId](ResourceId.md)
- [SwingPricingRule](SwingPricingRule.md)
- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

