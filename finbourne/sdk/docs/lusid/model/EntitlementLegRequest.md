# EntitlementLegRequest

One child position or cash movement produced by a holding entitlement.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **leg_id** | **str** | Required | The identifier of this leg, unique within the entitlement and included in the identifiers of the transactions it produces. It must not contain &#39;-&#39; |
| **instrument_scope** | **str** | Optional | The scope of the instrument this leg receives. Given together with the instrument identifier |
| **instrument_id** | **str** | Optional | The LUSID instrument identifier of the instrument this leg receives. Required for CarryCost, ReceiveAndSell, ReceiveInterestInKind and ReceiveDividendInKind, optional for RealiseAtAmount where its absence settles the proceeds to cash, and absent for every treatment that produces no position |
| **units** | **float** | Optional | The units this leg receives. Required where the leg names an instrument and absent where it does not |
| **cost_fraction** | **float** | Optional | The share of the parent&#39;s pre-event cost that this leg takes, from 0 to 1. Required for CarryCost and ReceiveAndSell and absent otherwise. The fractions across all legs must not sum to more than 1 |
| **cash_paid** | **float** | Optional | The cash the holder pays to receive this leg. It adds to the leg&#39;s cost and is neither income nor expense. Must not be negative |
| **price** | **float** | Optional | The stated price of this leg. Must not be negative for RealiseAtAmount and ReceiveAndSell |
| **amount** | **float** | Optional | The stated amount of this leg. Required unless the treatment is CarryCost. For RealiseCash it is the signed cash moved; for ReceiveInterestInKind, ReceiveDividendInKind and for every other treatment that produces no position it must be positive. For RealiseAtAmount and ReceiveAndSell it must not be negative |
| **settlement_currency** | **str** | Optional | The currency of this leg&#39;s cash movement. Defaults to the currency of the holding, and must be that currency where given. The RealiseAtAmount legs of an entitlement must all settle in one currency |
| **treatment** | **str** | Required | How this leg is booked: CarryCost, RealiseAtAmount, ReceiveAndSell, RealiseCash, ExpenseCash, ReturnOfCapital, ReceiveDividendIncome, ReceiveInterestIncome, ReceiveOtherIncome, PayWithholdingTax, PayFee, ReceiveInterestInKind, ReclassifyIncomeAsCapital or ReceiveDividendInKind. Available values: CarryCost, RealiseAtAmount, ReceiveAndSell, RealiseCash, ExpenseCash, ReturnOfCapital, ReceiveDividendIncome, ReceiveInterestIncome, ReceiveOtherIncome, PayWithholdingTax, PayFee, ReceiveInterestInKind, ReclassifyIncomeAsCapital, ReceiveDividendInKind. |
| **transaction_properties** | [Dict[str, PerpetualProperty]](PerpetualProperty.md) | Optional | The transaction properties to set on every transaction this leg books, at most 100. Each must be in the Transaction domain. A value given here replaces the value the entitlement gives for the same property on this leg&#39;s transactions, and the value the transaction template gives |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.EntitlementLegRequest import EntitlementLegRequest

instance = EntitlementLegRequest(
    leg_id="...",  # required — The identifier of this leg, unique within the entitlement and included in the identifiers of the transactions it produces. It must not contain &#39;-&#39;
    instrument_scope="...",  # optional — The scope of the instrument this leg receives. Given together with the instrument identifier
    instrument_id="...",  # optional — The LUSID instrument identifier of the instrument this leg receives. Required for CarryCost, ReceiveAndSell, ReceiveInterestInKind and ReceiveDividendInKind, optional for RealiseAtAmount where its absence settles the proceeds to cash, and absent for every treatment that produces no position
    units=0.0,  # optional — The units this leg receives. Required where the leg names an instrument and absent where it does not
    cost_fraction=0.0,  # optional — The share of the parent&#39;s pre-event cost that this leg takes, from 0 to 1. Required for CarryCost and ReceiveAndSell and absent otherwise. The fractions across all legs must not sum to more than 1
    cash_paid=0.0,  # optional — The cash the holder pays to receive this leg. It adds to the leg&#39;s cost and is neither income nor expense. Must not be negative
    price=0.0,  # optional — The stated price of this leg. Must not be negative for RealiseAtAmount and ReceiveAndSell
    amount=0.0,  # optional — The stated amount of this leg. Required unless the treatment is CarryCost. For RealiseCash it is the signed cash moved; for ReceiveInterestInKind, ReceiveDividendInKind and for every other treatment that produces no position it must be positive. For RealiseAtAmount and ReceiveAndSell it must not be negative
    settlement_currency="...",  # optional — The currency of this leg&#39;s cash movement. Defaults to the currency of the holding, and must be that currency where given. The RealiseAtAmount legs of an entitlement must all settle in one currency
    treatment="...",  # required — How this leg is booked: CarryCost, RealiseAtAmount, ReceiveAndSell, RealiseCash, ExpenseCash, ReturnOfCapital, ReceiveDividendIncome, ReceiveInterestIncome, ReceiveOtherIncome, PayWithholdingTax, PayFee, ReceiveInterestInKind, ReclassifyIncomeAsCapital or ReceiveDividendInKind. Available values: CarryCost, RealiseAtAmount, ReceiveAndSell, RealiseCash, ExpenseCash, ReturnOfCapital, ReceiveDividendIncome, ReceiveInterestIncome, ReceiveOtherIncome, PayWithholdingTax, PayFee, ReceiveInterestInKind, ReclassifyIncomeAsCapital, ReceiveDividendInKind.
    transaction_properties=PerpetualProperty(...)  # optional — The transaction properties to set on every transaction this leg books, at most 100. Each must be in the Transaction domain. A value given here replaces the value the entitlement gives for the same property on this leg&#39;s transactions, and the value the transaction template gives
)
```

- [PerpetualProperty](PerpetualProperty.md) — used in `transaction_properties`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

