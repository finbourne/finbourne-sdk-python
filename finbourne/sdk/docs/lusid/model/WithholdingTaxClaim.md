# WithholdingTaxClaim

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **claim_id** | **str** | Required | The id of the claim: the id of the instrument event that booked its dividends, or the id of the dividend transaction when the dividend is not from an event. The claims of one event that differ in custodian account, currency, pay date or direction have the same id. |
| **portfolio_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **fund_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **lusid_instrument_id** | **str** | Required | The LUSID instrument id of the instrument that paid the dividend. |
| **custodian_account_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **currency** | **str** | Required | The currency of the claim. |
| **claim_amount** | **float** | Required | The amount of tax to reclaim, in the claim currency: the total of the parts. |
| **base_currency** | **str** | Required | The base currency of the portfolio. |
| **base_amount_at_creation** | **float** | Optional | The claim amount in the base currency, at the exchange rate of each dividend&#39;s trade date. Null when a dividend recorded no rate. |
| **base_outstanding_at_creation** | **float** | Optional | The amount still owed in the base currency, at the exchange rate of each dividend&#39;s trade date. Null when a dividend recorded no rate. |
| **trade_date** | **datetime** | Required | The trade date of the dividends that created the claim. The earliest one, if they differ. |
| **pay_date** | **datetime** | Required | The datetime at which the claim falls due: the contractual settlement date of its reclaim legs. |
| **status** | **str** | Required | The status of the claim, from the totals of its parts. Available values: Open, PartiallyReceived, FullyReceived, WrittenOff. |
| **received** | **float** | Required | The amount received in cash, in the claim currency: the total of the parts. |
| **written_off** | **float** | Required | The amount written off, in the claim currency: the total of the parts. |
| **outstanding** | **float** | Required | The amount still owed, in the claim currency: the total of the parts. |
| **age_in_days** | **int** | Required | The age of the claim in whole days, from its pay date to the effective datetime of the query. It is negative before the pay date. |
| **instruction_ids** | **List[str]** | Required | The ids of the settlement instructions that settled or wrote off a part of the claim, once each, in settlement date order. |
| **held** | **float** | Optional | The cash that the parts of the claim hold beyond their amounts, in the claim currency, with the sign of the claim amount: the total of the parts. Zero when they hold none. |
| **windfall** | **float** | Optional | The held cash that confirmations took as windfall, in the claim currency, with the sign of the claim amount: the total of the parts. Zero when none is confirmed. |
| **tax_market** | **str** | Optional | The tax market of the claim: the country of the instrument that paid the dividend, as the withholding tax calculation read it. Null when it read none, or when it read different ones for the dividends of the claim. |
| **deadline** | **datetime** | Optional | The last day on which the claim is in time, at midnight UTC: the claim is in time for the whole of that UTC day. It comes from the claim deadline dataset of the withholding tax configuration of the portfolio, or of its fund when the portfolio has no withholding tax parameters of its own. Null when that configuration names no claim deadline dataset, or when no deadline applies to the claim. |
| **no_deadline_reason** | **str** | Optional | Why a claim that still owes money has no deadline although its portfolio has a claim deadline dataset: NoDeadlineRow when no claim deadline was in force on the pay date for the tax market of the claim, NoTaxMarket when the claim has no tax market, or TaxMarketsDiffer when its dividends read different tax markets. The parts of a claim owe money together. Null for any other claim. Available values: NoDeadlineRow, NoTaxMarket, TaxMarketsDiffer. |
| **flags** | **List[str]** | Optional | The reasons to look at the claim at the effective datetime of the list, in a fixed order: Expired when the claim still owes money after its deadline, DeMinimis when the claim still owes money and its baseOutstandingAtCreation is at or below the de minimis cut-off that applies to it, NoDeadline when the claim still owes money and no claim deadline applies to it, CashHeld when a part of the claim holds cash beyond its amount, also when another part still owes money, Overreceived when a correction caused held cash, and CorrectedUp when a correction raised the claim after a write-off or a receipt. A flag is for the whole claim, also when only one part raises it. Empty when the claim has none. Available values: Expired, DeMinimis, NoDeadline, CashHeld, Overreceived, CorrectedUp. |
| **parts** | [List[WithholdingTaxClaimPart]](WithholdingTaxClaimPart.md) | Required | The parts of the claim: one for each dividend of the claim and each sub-holding key that the dividend booked a reclaim leg under. A claim has at least one part. |
| **future_bookings** | [List[WithholdingTaxClaimFutureBooking]](WithholdingTaxClaimFutureBooking.md) | Required | The receipts, write-offs and confirmations of held cash that are booked on the claim for a datetime after the effective datetime of the list, in date order. The list shows what is booked: the amounts and the status of the claim do not count them, and a booking is not shared over the parts. A booking that names an event shows on each claim of the event that it can settle, with its whole amount, so one booking can show on more than one claim. Empty when the claim has none. |
| **instructions** | [List[WithholdingTaxClaimInstruction]](WithholdingTaxClaimInstruction.md) | Required | The receipts, write-offs and confirmations of held cash that LUSID applied to the claim, and those that name the claim and that LUSID applied to no claim, dated up to the effective datetime of the list, in date order. Each one shows what LUSID did with it. Empty when the claim has none. |
| **corrected_up_by** | **float** | Optional | The amount by which a correction raised the claim after a write-off or a receipt that covers all its parts, in the claim currency: the claim amount now, less the claim amount that LUSID recorded on that booking. The booking with the latest settlement date decides, so a later booking that records the corrected claim clears it. It shows while the claim owes money and owes no more than that rise. For a claim of one part it is the amount of the part. It has no value when no such booking shows a rise. |
| **overreceived_by** | **float** | Optional | The part of the held cash of the claim that a correction caused, in the claim currency, with the sign of the claim amount: the amount by which the claim is now below the claim amount that LUSID recorded on a receipt that covers all its parts, up to the held cash. For a claim of one part it is the amount of the part. It has no value when no correction caused held cash. |
| **year_end** | [WithholdingTaxClaimYearEnd](WithholdingTaxClaimYearEnd.md) | Optional | *No description available.* |
| **de_minimis_not_checked_reason** | **str** | Optional | Why the list did not check whether a claim that still owes money is de minimis, although the withholding tax configuration of its portfolio names a de minimis cut-off dataset: NoAccess when the caller may not read that dataset or every row of it, TableNotUsable when the dataset cannot be used as a cut-off table, NoBaseAmount when the claim has no baseOutstandingAtCreation, or KeysDiffer when its dividends read different tax markets or instrument types. A claim that was not checked has no DeMinimis flag, and that does not mean it is not de minimis. Null for any other claim. Available values: NoAccess, TableNotUsable, NoBaseAmount, KeysDiffer. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.WithholdingTaxClaim import WithholdingTaxClaim

instance = WithholdingTaxClaim(
    claim_id="...",  # required — The id of the claim: the id of the instrument event that booked its dividends, or the id of the dividend transaction when the dividend is not from an event. The claims of one event that differ in custodian account, currency, pay date or direction have the same id.
    portfolio_id=ResourceId(...),  # required
    fund_id=ResourceId(...),  # optional
    lusid_instrument_id="...",  # required — The LUSID instrument id of the instrument that paid the dividend.
    custodian_account_id=ResourceId(...),  # optional
    currency="...",  # required — The currency of the claim.
    claim_amount=0.0,  # required — The amount of tax to reclaim, in the claim currency: the total of the parts.
    base_currency="...",  # required — The base currency of the portfolio.
    base_amount_at_creation=0.0,  # optional — The claim amount in the base currency, at the exchange rate of each dividend&#39;s trade date. Null when a dividend recorded no rate.
    base_outstanding_at_creation=0.0,  # optional — The amount still owed in the base currency, at the exchange rate of each dividend&#39;s trade date. Null when a dividend recorded no rate.
    trade_date=datetime.now(),  # required — The trade date of the dividends that created the claim. The earliest one, if they differ.
    pay_date=datetime.now(),  # required — The datetime at which the claim falls due: the contractual settlement date of its reclaim legs.
    status="...",  # required — The status of the claim, from the totals of its parts. Available values: Open, PartiallyReceived, FullyReceived, WrittenOff.
    received=0.0,  # required — The amount received in cash, in the claim currency: the total of the parts.
    written_off=0.0,  # required — The amount written off, in the claim currency: the total of the parts.
    outstanding=0.0,  # required — The amount still owed, in the claim currency: the total of the parts.
    age_in_days=0,  # required — The age of the claim in whole days, from its pay date to the effective datetime of the query. It is negative before the pay date.
    instruction_ids=,  # required — The ids of the settlement instructions that settled or wrote off a part of the claim, once each, in settlement date order.
    held=0.0,  # optional — The cash that the parts of the claim hold beyond their amounts, in the claim currency, with the sign of the claim amount: the total of the parts. Zero when they hold none.
    windfall=0.0,  # optional — The held cash that confirmations took as windfall, in the claim currency, with the sign of the claim amount: the total of the parts. Zero when none is confirmed.
    tax_market="...",  # optional — The tax market of the claim: the country of the instrument that paid the dividend, as the withholding tax calculation read it. Null when it read none, or when it read different ones for the dividends of the claim.
    deadline=datetime.now(),  # optional — The last day on which the claim is in time, at midnight UTC: the claim is in time for the whole of that UTC day. It comes from the claim deadline dataset of the withholding tax configuration of the portfolio, or of its fund when the portfolio has no withholding tax parameters of its own. Null when that configuration names no claim deadline dataset, or when no deadline applies to the claim.
    no_deadline_reason="...",  # optional — Why a claim that still owes money has no deadline although its portfolio has a claim deadline dataset: NoDeadlineRow when no claim deadline was in force on the pay date for the tax market of the claim, NoTaxMarket when the claim has no tax market, or TaxMarketsDiffer when its dividends read different tax markets. The parts of a claim owe money together. Null for any other claim. Available values: NoDeadlineRow, NoTaxMarket, TaxMarketsDiffer.
    flags=,  # optional — The reasons to look at the claim at the effective datetime of the list, in a fixed order: Expired when the claim still owes money after its deadline, DeMinimis when the claim still owes money and its baseOutstandingAtCreation is at or below the de minimis cut-off that applies to it, NoDeadline when the claim still owes money and no claim deadline applies to it, CashHeld when a part of the claim holds cash beyond its amount, also when another part still owes money, Overreceived when a correction caused held cash, and CorrectedUp when a correction raised the claim after a write-off or a receipt. A flag is for the whole claim, also when only one part raises it. Empty when the claim has none. Available values: Expired, DeMinimis, NoDeadline, CashHeld, Overreceived, CorrectedUp.
    parts=[],  # required — The parts of the claim: one for each dividend of the claim and each sub-holding key that the dividend booked a reclaim leg under. A claim has at least one part.
    future_bookings=[],  # required — The receipts, write-offs and confirmations of held cash that are booked on the claim for a datetime after the effective datetime of the list, in date order. The list shows what is booked: the amounts and the status of the claim do not count them, and a booking is not shared over the parts. A booking that names an event shows on each claim of the event that it can settle, with its whole amount, so one booking can show on more than one claim. Empty when the claim has none.
    instructions=[],  # required — The receipts, write-offs and confirmations of held cash that LUSID applied to the claim, and those that name the claim and that LUSID applied to no claim, dated up to the effective datetime of the list, in date order. Each one shows what LUSID did with it. Empty when the claim has none.
    corrected_up_by=0.0,  # optional — The amount by which a correction raised the claim after a write-off or a receipt that covers all its parts, in the claim currency: the claim amount now, less the claim amount that LUSID recorded on that booking. The booking with the latest settlement date decides, so a later booking that records the corrected claim clears it. It shows while the claim owes money and owes no more than that rise. For a claim of one part it is the amount of the part. It has no value when no such booking shows a rise.
    overreceived_by=0.0,  # optional — The part of the held cash of the claim that a correction caused, in the claim currency, with the sign of the claim amount: the amount by which the claim is now below the claim amount that LUSID recorded on a receipt that covers all its parts, up to the held cash. For a claim of one part it is the amount of the part. It has no value when no correction caused held cash.
    year_end=WithholdingTaxClaimYearEnd(...),  # optional
    de_minimis_not_checked_reason="..."  # optional — Why the list did not check whether a claim that still owes money is de minimis, although the withholding tax configuration of its portfolio names a de minimis cut-off dataset: NoAccess when the caller may not read that dataset or every row of it, TableNotUsable when the dataset cannot be used as a cut-off table, NoBaseAmount when the claim has no baseOutstandingAtCreation, or KeysDiffer when its dividends read different tax markets or instrument types. A claim that was not checked has no DeMinimis flag, and that does not mean it is not de minimis. Null for any other claim. Available values: NoAccess, TableNotUsable, NoBaseAmount, KeysDiffer.
)
```

- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [ResourceId](ResourceId.md)
- [WithholdingTaxClaimPart](WithholdingTaxClaimPart.md) — used in `parts`
- [WithholdingTaxClaimFutureBooking](WithholdingTaxClaimFutureBooking.md) — used in `future_bookings`
- [WithholdingTaxClaimInstruction](WithholdingTaxClaimInstruction.md) — used in `instructions`
- [WithholdingTaxClaimYearEnd](WithholdingTaxClaimYearEnd.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

