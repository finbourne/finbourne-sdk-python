# WithholdingTaxClaim

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **claim_id** | **str** | Required | The id of the claim: the id of the dividend transaction that created it. A dividend with more than one reclaim leg has one claim for each sub-holding key. |
| **portfolio_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **fund_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **lusid_instrument_id** | **str** | Required | The LUSID instrument id of the instrument that paid the dividend. |
| **sub_holding_keys** | [Dict[str, PerpetualProperty]](PerpetualProperty.md) | Optional | The sub-holding keys of the claim. |
| **currency** | **str** | Required | The currency of the claim. |
| **claim_amount** | **float** | Required | The amount of tax to reclaim, in the claim currency. |
| **base_currency** | **str** | Required | The base currency of the portfolio. |
| **base_amount_at_creation** | **float** | Optional | The claim amount in the base currency, at the exchange rate of the dividend&#39;s trade date. Null when the dividend recorded no rate. |
| **base_outstanding_at_creation** | **float** | Optional | The amount still owed in the base currency, at the exchange rate of the dividend&#39;s trade date. Null when the dividend recorded no rate. |
| **trade_date** | **datetime** | Required | The trade date of the dividend that created the claim. |
| **pay_date** | **datetime** | Required | The datetime at which the claim falls due: the contractual settlement date of its reclaim leg. |
| **status** | **str** | Required | The status of the claim. Available values: Open, PartiallyReceived, FullyReceived, WrittenOff. |
| **received** | **float** | Required | The amount received in cash, in the claim currency. |
| **written_off** | **float** | Required | The amount written off, in the claim currency. |
| **outstanding** | **float** | Required | The amount still owed, in the claim currency. |
| **age_in_days** | **int** | Required | The age of the claim in whole days, from its pay date to the effective datetime of the query. It is negative before the pay date. |
| **instruction_ids** | **List[str]** | Required | The ids of the settlement instructions that settled or wrote off the claim, in settlement date order. |
| **corrected_up_by** | **float** | Optional | The amount by which a correction raised the claim after a write-off that states the claim amount at booking, in the claim currency. Null when no such write-off shows a rise that the claim still owes. |
| **held** | **float** | Optional | The cash that the claim holds beyond its amount, in the claim currency, with the sign of the claim amount. Zero when it holds none. |
| **overreceived_by** | **float** | Optional | The part of the held cash that a correction caused, in the claim currency, with the sign of the claim amount: the amount by which the claim is now below the claim amount at booking that a receipt states, up to the held cash. It has no value when no correction caused held cash. |
| **windfall** | **float** | Optional | The held cash that confirmations took as windfall, in the claim currency, with the sign of the claim amount. Zero when none is confirmed. |
| **tax_market** | **str** | Optional | The tax market of the claim: the country of the instrument that paid the dividend, as the withholding tax calculation read it. Null when it read none. |
| **deadline** | **datetime** | Optional | The last day on which the claim is in time, at midnight UTC: the claim is in time for the whole of that UTC day. It comes from the claim deadline dataset of the withholding tax configuration of the portfolio, or of its fund when the portfolio has no withholding tax parameters of its own. Null when that configuration names no claim deadline dataset, or when no deadline applies to the claim. |
| **no_deadline_reason** | **str** | Optional | Why a claim that still owes money has no deadline although its portfolio has a claim deadline dataset: NoDeadlineRow when no claim deadline was in force on the pay date for the tax market of the claim, or NoTaxMarket when the claim has no tax market. The rows of one claim id owe money together, so a row can show a reason when another row of its claim owes. Null for any other claim. Available values: NoDeadlineRow, NoTaxMarket. |
| **flags** | **List[str]** | Optional | The reasons to look at the claim at the effective datetime of the list, in a fixed order: Expired when the claim still owes money after its deadline, NoDeadline when the claim still owes money and no claim deadline applies to it, CashHeld when a part of the claim holds cash beyond its amount, also when another part still owes money, Overreceived when a correction caused held cash, and CorrectedUp when a correction raised the claim after a write-off. A flag is for the whole claim, so every part of one dividend&#39;s claim shows the same flags. Empty when the claim has none. Available values: Expired, NoDeadline, CashHeld, Overreceived, CorrectedUp. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.WithholdingTaxClaim import WithholdingTaxClaim

instance = WithholdingTaxClaim(
    claim_id="...",  # required — The id of the claim: the id of the dividend transaction that created it. A dividend with more than one reclaim leg has one claim for each sub-holding key.
    portfolio_id=ResourceId(...),  # required
    fund_id=ResourceId(...),  # optional
    lusid_instrument_id="...",  # required — The LUSID instrument id of the instrument that paid the dividend.
    sub_holding_keys=PerpetualProperty(...),  # optional — The sub-holding keys of the claim.
    currency="...",  # required — The currency of the claim.
    claim_amount=0.0,  # required — The amount of tax to reclaim, in the claim currency.
    base_currency="...",  # required — The base currency of the portfolio.
    base_amount_at_creation=0.0,  # optional — The claim amount in the base currency, at the exchange rate of the dividend&#39;s trade date. Null when the dividend recorded no rate.
    base_outstanding_at_creation=0.0,  # optional — The amount still owed in the base currency, at the exchange rate of the dividend&#39;s trade date. Null when the dividend recorded no rate.
    trade_date=datetime.now(),  # required — The trade date of the dividend that created the claim.
    pay_date=datetime.now(),  # required — The datetime at which the claim falls due: the contractual settlement date of its reclaim leg.
    status="...",  # required — The status of the claim. Available values: Open, PartiallyReceived, FullyReceived, WrittenOff.
    received=0.0,  # required — The amount received in cash, in the claim currency.
    written_off=0.0,  # required — The amount written off, in the claim currency.
    outstanding=0.0,  # required — The amount still owed, in the claim currency.
    age_in_days=0,  # required — The age of the claim in whole days, from its pay date to the effective datetime of the query. It is negative before the pay date.
    instruction_ids=,  # required — The ids of the settlement instructions that settled or wrote off the claim, in settlement date order.
    corrected_up_by=0.0,  # optional — The amount by which a correction raised the claim after a write-off that states the claim amount at booking, in the claim currency. Null when no such write-off shows a rise that the claim still owes.
    held=0.0,  # optional — The cash that the claim holds beyond its amount, in the claim currency, with the sign of the claim amount. Zero when it holds none.
    overreceived_by=0.0,  # optional — The part of the held cash that a correction caused, in the claim currency, with the sign of the claim amount: the amount by which the claim is now below the claim amount at booking that a receipt states, up to the held cash. It has no value when no correction caused held cash.
    windfall=0.0,  # optional — The held cash that confirmations took as windfall, in the claim currency, with the sign of the claim amount. Zero when none is confirmed.
    tax_market="...",  # optional — The tax market of the claim: the country of the instrument that paid the dividend, as the withholding tax calculation read it. Null when it read none.
    deadline=datetime.now(),  # optional — The last day on which the claim is in time, at midnight UTC: the claim is in time for the whole of that UTC day. It comes from the claim deadline dataset of the withholding tax configuration of the portfolio, or of its fund when the portfolio has no withholding tax parameters of its own. Null when that configuration names no claim deadline dataset, or when no deadline applies to the claim.
    no_deadline_reason="...",  # optional — Why a claim that still owes money has no deadline although its portfolio has a claim deadline dataset: NoDeadlineRow when no claim deadline was in force on the pay date for the tax market of the claim, or NoTaxMarket when the claim has no tax market. The rows of one claim id owe money together, so a row can show a reason when another row of its claim owes. Null for any other claim. Available values: NoDeadlineRow, NoTaxMarket.
    flags=  # optional — The reasons to look at the claim at the effective datetime of the list, in a fixed order: Expired when the claim still owes money after its deadline, NoDeadline when the claim still owes money and no claim deadline applies to it, CashHeld when a part of the claim holds cash beyond its amount, also when another part still owes money, Overreceived when a correction caused held cash, and CorrectedUp when a correction raised the claim after a write-off. A flag is for the whole claim, so every part of one dividend&#39;s claim shows the same flags. Empty when the claim has none. Available values: Expired, NoDeadline, CashHeld, Overreceived, CorrectedUp.
)
```

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [PerpetualProperty](PerpetualProperty.md) — used in `sub_holding_keys`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

