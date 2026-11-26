# FundCashStatementLocalCurrency

A single row in the local-currency Fund Cash Statement report. Each row is a settled cash  movement with a running balance in local currency, and the base-currency cash flow, realised FX  (split into its trade-date-to-settlement-date and cash pool parts), cost basis, balance at the  recipe's rate on the row's date and the unrealised FX between the two.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **group_by_id** | **int** | Optional | The groupBy subHoldings and currency. |
| **sequence_number** | **int** | Optional | Sequence number determining the order of the cash flow records. |
| **sub_holding_keys** | [Dict[str, PerpetualProperty]](PerpetualProperty.md) | Optional | The sub-holding properties which identify the holding. Each property will be from the &#39;Transaction&#39; domain. These are configured on a transaction portfolio. |
| **source_id** | **str** | Optional | The transaction ID that sourced this cash movement. |
| **cash_statement_action_type** | **str** | Optional | The action type: Default, Reversal, TrueUp, SystemCorrection, Opening, or Closing. |
| **entry_type** | **str** | Optional | What drove the row: SystemGenerated (accounting-engine housekeeping such as a reversal/true-up around a backdated transaction) or UserEntered (a real cash movement booked by a user, e.g. a late trade or amendment). |
| **accounting_date** | **datetime** | Optional | The accounting date of the cash movement. |
| **activity_date** | **datetime** | Optional | The activity date (trade/settlement date) of the cash movement. |
| **movement_name** | **str** | Optional | The movement type (e.g. Receivable_Cash_Trade, Payable_Cash_Trade). |
| **portfolio_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **instruction_type** | **str** | Optional | The settlement instruction type: Automatic, Instructed_Complete, Instructed - Cancel Automatic. |
| **diary_entry_code** | **str** | Optional | The diary entry code of the valuation point this row belongs to. |
| **origin_diary_entry_code** | **str** | Optional | For Reversal/TrueUp rows: the diary entry code of the period the original row belonged to. |
| **cashflow_local** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **balance_local** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **properties** | [Dict[str, ModelProperty]](ModelProperty.md) | Optional | The requested properties decorated onto the cash statement row. |
| **cashflow_base** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **trade_date_to_settlement_date_fx_pnl_base** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **cash_pool_fx_pnl_base** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **cost_basis_base** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **balance_base** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **unrealised_fx_pnl_base** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **balance_fx_rate** | **float** | Optional | The FX rate BalanceBase was struck at, from the row&#39;s currency to the base currency, or 1 for a balance already in the base currency. Not returned when BalanceBase is not, nor when BalanceLocal is zero and no rate was found. |
| **balance_base_failure_reason** | **str** | Optional | Why BalanceBase, BalanceFxRate and UnrealisedFxPnlBase are not returned on this row: no FX rate was found for the row&#39;s currency at its accounting date within the recipe&#39;s quote interval, the rate found was not positive, or the rates could not be read. Null when the balance was struck, and on a row whose BalanceLocal is zero, which is zero in the base currency without a rate. |
| **avg_rate** | **float** | Optional | Weighted average FX rate (costBasisBase / balanceLocal). Null when balance is zero. |
| **fx_rate_movement** | **float** | Optional | FX rate for this specific movement (CashflowBase / CashFlowLocal). Null when localAmount is zero. |
| **links** | [List[Link]](Link.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.FundCashStatementLocalCurrency import FundCashStatementLocalCurrency

instance = FundCashStatementLocalCurrency(
    group_by_id=0,  # optional — The groupBy subHoldings and currency.
    sequence_number=0,  # optional — Sequence number determining the order of the cash flow records.
    sub_holding_keys=PerpetualProperty(...),  # optional — The sub-holding properties which identify the holding. Each property will be from the &#39;Transaction&#39; domain. These are configured on a transaction portfolio.
    source_id="...",  # optional — The transaction ID that sourced this cash movement.
    cash_statement_action_type="...",  # optional — The action type: Default, Reversal, TrueUp, SystemCorrection, Opening, or Closing.
    entry_type="...",  # optional — What drove the row: SystemGenerated (accounting-engine housekeeping such as a reversal/true-up around a backdated transaction) or UserEntered (a real cash movement booked by a user, e.g. a late trade or amendment).
    accounting_date=datetime.now(),  # optional — The accounting date of the cash movement.
    activity_date=datetime.now(),  # optional — The activity date (trade/settlement date) of the cash movement.
    movement_name="...",  # optional — The movement type (e.g. Receivable_Cash_Trade, Payable_Cash_Trade).
    portfolio_id=ResourceId(...),  # optional
    instruction_type="...",  # optional — The settlement instruction type: Automatic, Instructed_Complete, Instructed - Cancel Automatic.
    diary_entry_code="...",  # optional — The diary entry code of the valuation point this row belongs to.
    origin_diary_entry_code="...",  # optional — For Reversal/TrueUp rows: the diary entry code of the period the original row belonged to.
    cashflow_local=CurrencyAndAmount(...),  # optional
    balance_local=CurrencyAndAmount(...),  # optional
    properties=ModelProperty(...),  # optional — The requested properties decorated onto the cash statement row.
    cashflow_base=CurrencyAndAmount(...),  # optional
    trade_date_to_settlement_date_fx_pnl_base=CurrencyAndAmount(...),  # optional
    cash_pool_fx_pnl_base=CurrencyAndAmount(...),  # optional
    cost_basis_base=CurrencyAndAmount(...),  # optional
    balance_base=CurrencyAndAmount(...),  # optional
    unrealised_fx_pnl_base=CurrencyAndAmount(...),  # optional
    balance_fx_rate=0.0,  # optional — The FX rate BalanceBase was struck at, from the row&#39;s currency to the base currency, or 1 for a balance already in the base currency. Not returned when BalanceBase is not, nor when BalanceLocal is zero and no rate was found.
    balance_base_failure_reason="...",  # optional — Why BalanceBase, BalanceFxRate and UnrealisedFxPnlBase are not returned on this row: no FX rate was found for the row&#39;s currency at its accounting date within the recipe&#39;s quote interval, the rate found was not positive, or the rates could not be read. Null when the balance was struck, and on a row whose BalanceLocal is zero, which is zero in the base currency without a rate.
    avg_rate=0.0,  # optional — Weighted average FX rate (costBasisBase / balanceLocal). Null when balance is zero.
    fx_rate_movement=0.0,  # optional — FX rate for this specific movement (CashflowBase / CashFlowLocal). Null when localAmount is zero.
    links=[]  # optional
)
```

- [PerpetualProperty](PerpetualProperty.md) — used in `sub_holding_keys`
- [ResourceId](ResourceId.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [ModelProperty](ModelProperty.md) — used in `properties`
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [Link](Link.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

