# TargetTaxLot

Used to specify holdings target amounts at the tax-lot level
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **units** | **float** | Required | The number of units of the instrument in this tax-lot. |
| **cost** | [CurrencyAndAmount](CurrencyAndAmount.md) | Optional | *No description available.* |
| **portfolio_cost** | **float** | Optional | The total cost of the tax-lot in the transaction portfolio&#39;s base currency. |
| **price** | **float** | Optional | The purchase price of each unit of the instrument held in this tax-lot. This forms part of the unique key required for multiple tax-lots. |
| **purchase_date** | **datetime** | Optional | The purchase date of this tax-lot. This forms part of the unique key required for multiple tax-lots. |
| **settlement_date** | **datetime** | Optional | The settlement date of the tax-lot&#39;s opening transaction. |
| **notional_cost** | **float** | Optional | The notional cost of the tax-lot&#39;s opening transaction. |
| **variation_margin** | **float** | Optional | The variation margin of the tax-lot&#39;s opening transaction. |
| **variation_margin_portfolio_ccy** | **float** | Optional | The variation margin in portfolio currency of the tax-lot&#39;s opening transaction. |
| **amortised_cost** | **float** | Optional | The amortised cost of the tax-lot in the settlement currency, for example a supplied amortised cost at migration. If supplied, this value seeds the tax-lot&#39;s amortised cost at the adjustment date and amortisation continues forward from it; if not supplied, the amortised cost defaults to the cost of the tax-lot. |
| **current_face** | **float** | Optional | The current face of the tax-lot, i.e. its outstanding notional after any reduction by the instrument&#39;s pool factor. If supplied, this value seeds the tax-lot&#39;s current face, so that later paydowns on an asset-backed instrument reduce the cost against it; if not supplied, a tax-lot that already has a current face keeps its pool factor as its units change. |
| **chargeable_gains_take_on** | [ChargeableGainsTakeOn](ChargeableGainsTakeOn.md) | Optional | *No description available.* |
| **variation_margin_accrued** | **float** | Optional | The accrued interest already settled through variation margin on the tax-lot, in the settlement currency. |
| **variation_margin_accrued_portfolio_ccy** | **float** | Optional | The accrued interest already settled through variation margin on the tax-lot, in the portfolio currency. |
| **balance** | **float** | Optional | The balance of the tax-lot in the settlement currency. Only used for a position in a FlexibleDeposit or a standalone FlexibleLoan, where the balance of the tax-lot is set, or adjusted, to this value. If populated for any other instrument, the value is ignored. |
| **accrued_interest** | **float** | Optional | The accrued interest of the tax-lot at the start of the effective date, in the settlement currency. Only used for a position in a FlexibleDeposit or a standalone FlexibleLoan, where the accrued interest of the tax-lot is set, or adjusted, to this value. If populated for any other instrument, the value is ignored. |
| **supplied_effective_yield** | **float** | Optional | The effective yield of the tax-lot, as an annual rate compounded on the bond&#39;s coupon frequency, for example 0.05 for 5%. If supplied, the tax-lot&#39;s cost is amortised at this yield from the adjustment date forward, in place of the yield LUSID solves, and any balance the yield leaves is recognised on the date the amortisation runs to; if not supplied, a tax-lot that already has a supplied effective yield keeps it. A yield supplied before a call or put date the tax-lot is amortised to ends with that date, after which the cost is amortised at the yield LUSID solves unless a yield is supplied on or after that date; a yield supplied on or after that date, whether or not its value has changed, is used from the day after it is supplied towards the next call, put or maturity. A valuation on the date of an adjustment that carries a yield reports no amortisation diagnostics for the tax-lot, because the tax-lot is stated on that date; this shows on a call or put date where the yield is restated, on the date a corrected yield arrives and on a take-on date. |
| **wash_sale_take_on** | [WashSaleTakeOn](WashSaleTakeOn.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TargetTaxLot import TargetTaxLot

instance = TargetTaxLot(
    units=0.0,  # required — The number of units of the instrument in this tax-lot.
    cost=CurrencyAndAmount(...),  # optional
    portfolio_cost=0.0,  # optional — The total cost of the tax-lot in the transaction portfolio&#39;s base currency.
    price=0.0,  # optional — The purchase price of each unit of the instrument held in this tax-lot. This forms part of the unique key required for multiple tax-lots.
    purchase_date=datetime.now(),  # optional — The purchase date of this tax-lot. This forms part of the unique key required for multiple tax-lots.
    settlement_date=datetime.now(),  # optional — The settlement date of the tax-lot&#39;s opening transaction.
    notional_cost=0.0,  # optional — The notional cost of the tax-lot&#39;s opening transaction.
    variation_margin=0.0,  # optional — The variation margin of the tax-lot&#39;s opening transaction.
    variation_margin_portfolio_ccy=0.0,  # optional — The variation margin in portfolio currency of the tax-lot&#39;s opening transaction.
    amortised_cost=0.0,  # optional — The amortised cost of the tax-lot in the settlement currency, for example a supplied amortised cost at migration. If supplied, this value seeds the tax-lot&#39;s amortised cost at the adjustment date and amortisation continues forward from it; if not supplied, the amortised cost defaults to the cost of the tax-lot.
    current_face=0.0,  # optional — The current face of the tax-lot, i.e. its outstanding notional after any reduction by the instrument&#39;s pool factor. If supplied, this value seeds the tax-lot&#39;s current face, so that later paydowns on an asset-backed instrument reduce the cost against it; if not supplied, a tax-lot that already has a current face keeps its pool factor as its units change.
    chargeable_gains_take_on=ChargeableGainsTakeOn(...),  # optional
    variation_margin_accrued=0.0,  # optional — The accrued interest already settled through variation margin on the tax-lot, in the settlement currency.
    variation_margin_accrued_portfolio_ccy=0.0,  # optional — The accrued interest already settled through variation margin on the tax-lot, in the portfolio currency.
    balance=0.0,  # optional — The balance of the tax-lot in the settlement currency. Only used for a position in a FlexibleDeposit or a standalone FlexibleLoan, where the balance of the tax-lot is set, or adjusted, to this value. If populated for any other instrument, the value is ignored.
    accrued_interest=0.0,  # optional — The accrued interest of the tax-lot at the start of the effective date, in the settlement currency. Only used for a position in a FlexibleDeposit or a standalone FlexibleLoan, where the accrued interest of the tax-lot is set, or adjusted, to this value. If populated for any other instrument, the value is ignored.
    supplied_effective_yield=0.0,  # optional — The effective yield of the tax-lot, as an annual rate compounded on the bond&#39;s coupon frequency, for example 0.05 for 5%. If supplied, the tax-lot&#39;s cost is amortised at this yield from the adjustment date forward, in place of the yield LUSID solves, and any balance the yield leaves is recognised on the date the amortisation runs to; if not supplied, a tax-lot that already has a supplied effective yield keeps it. A yield supplied before a call or put date the tax-lot is amortised to ends with that date, after which the cost is amortised at the yield LUSID solves unless a yield is supplied on or after that date; a yield supplied on or after that date, whether or not its value has changed, is used from the day after it is supplied towards the next call, put or maturity. A valuation on the date of an adjustment that carries a yield reports no amortisation diagnostics for the tax-lot, because the tax-lot is stated on that date; this shows on a call or put date where the yield is restated, on the date a corrected yield arrives and on a take-on date.
    wash_sale_take_on=WashSaleTakeOn(...)  # optional
)
```

- [CurrencyAndAmount](CurrencyAndAmount.md)
- [ChargeableGainsTakeOn](ChargeableGainsTakeOn.md)
- [WashSaleTakeOn](WashSaleTakeOn.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

