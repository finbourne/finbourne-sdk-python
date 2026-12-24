# FundJournalEntryLine

A Journal Entry line entity specifically for fund valuation point lines.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **accounting_date** | **datetime** | Required | The Journal Entry Line accounting date. |
| **activity_date** | **datetime** | Required | The actual date of the activity. Differs from the accounting date when creating journals that would occur in a closed period. |
| **portfolio_id** | [ResourceId](ResourceId.md) | Required | *No description available.* |
| **instrument_id** | **str** | Required | To indicate the instrument of the transaction that the Journal Entry Line posted for, if applicable. |
| **instrument_scope** | **str** | Required | The scope in which the Journal Entry Line instrument is in. |
| **sub_holding_keys** | [Dict[str, PerpetualProperty]](PerpetualProperty.md) | Optional | The sub-holding properties which are part of the AccountingKey. |
| **tax_lot_id** | **str** | Optional | If the holding type is &#39;B&#39; (settled cash balance), this is 1. Otherwise, this is the ID of a tax lot if applicable, or the source ID of the original transaction if not. |
| **general_ledger_account_code** | **str** | Required | The code of the account in the general ledger the Journal Entry was posted to. |
| **local** | [CurrencyAndAmount](CurrencyAndAmount.md) | Required | *No description available.* |
| **base** | [CurrencyAndAmount](CurrencyAndAmount.md) | Required | *No description available.* |
| **units** | **float** | Required | Units held for the Journal Entry Line. |
| **posting_module_code** | **str** | Optional | The code of the posting module where the posting rules derived the Journal Entry lines. |
| **posting_rule** | **str** | Required | The rule generating the Journal Entry Line. |
| **posting_rule_version** | **int** | Optional | The version of the rule generating the Journal Entry Line. Null where no rule matched the line. |
| **as_at_date** | **datetime** | Required | The corresponding input date and time of the Transaction generating the Journal Entry Line. |
| **activities_description** | **str** | Optional | This would be the description of the business activities this Journal Entry Line is for. |
| **source_type** | **str** | Required | The type of source for the Journal Entry Line. Available values: LusidTransaction, LusidValuation, Manual, External. |
| **source_id** | **str** | Required | For the Lusid Source Type this will be the txn Id. For the rest will be what the user populates. |
| **properties** | [Dict[str, ModelProperty]](ModelProperty.md) | Optional | A set of properties for the Abor. |
| **movement_name** | **str** | Optional | If the JE Line is generated from a transaction, the name of the side in the transaction type&#39;s movement. If from a valuation, this is &#39;MarkToMarket&#39;. |
| **txn_type** | **str** | Optional | If the JE Line is generated from a transaction, the type of that transaction. Null where the line is not linked to a transaction, such as a valuation line. |
| **holding_type** | **str** | Required | One of the LUSID holding types such as &#39;P&#39; for position or &#39;B&#39; for settled cash balance. |
| **economic_bucket** | **str** | Required | LUSID automatically categorises a JE Line into a broad economic bucket such as &#39;NA_Cost&#39; or &#39;PL_RealPriceGL&#39;. |
| **economic_bucket_component** | **str** | Optional | Sub bucket of the economic bucket. Premium/OID/MarketDiscount/AcquisitionPremium: the element of amortised cost realised on the line. CoreMarket: the realised price gain/loss in the local currency. CrossGainLoss: the realised gain/loss from the interaction of the price and FX movements. TradedInterest: interest bought or sold with the position, with variant &#39;Bought&#39; or &#39;Sold&#39;. Income/Expense: the line is the income or expense declared on the movement that produced it. Fee/Tax: the kind of charge declared on the movement, where the charge is a slice of a wider bucket such as &#39;CA_Capital&#39;, or of the income named by variant &#39;Coupon&#39; or &#39;Dividend&#39; on &#39;PL_Carry&#39;. ChargeableGain/IndexationAllowance/Rebasing1982: the split of a realised price gain under the UK chargeable-gains rules into the chargeable gain, the indexation allowance taken against it and, for a holding held on 31 March 1982, the rebasing difference; for a holding not in sterling the statutory gain is ChargeableGain plus the disposal&#39;s CrossGainLoss and PL_RealFXGL lines. Dilution: the dilution adjustment of a deal split into price components, on the line of the movement that reads Transaction/system/PriceComponentDilution. WashSaleDeferral: a loss the US wash sale rule disallows, on the ledger of a portfolio that elects the rule; on the date the replacement shares take the loss, lines of the same amount on their tax lot debit &#39;NA_Cost&#39; and credit &#39;PL_RealPriceGL&#39;, and credit &#39;NA_UnrealPriceGL&#39; and debit &#39;PL_UnrealPriceGL&#39; so that net assets do not move, and the lines are reversed when the replacement shares are sold. The &#39;PL_RealPriceGL&#39; line carries the variant &#39;ShortTerm&#39; or &#39;LongTerm&#39; for the tax holding period of the shares sold, and the other lines carry none. Where the term of a sale for tax differs from its term on the books, a pair of lines that sums to nil, on &#39;PL_RealPriceGL&#39; and on &#39;PL_RealFXGL&#39;, moves the sale&#39;s book gain or loss from the one variant to the other. The term for tax counts days and includes the holding period carried over from shares sold at a deferred loss. A lot taken on already carrying a disallowed loss (&#39;washSaleTakeOn&#39;) has no line with this component on the date it is taken on yet, and its sale writes the lines of the reversal alone. The component is to appear on the take-on as well, on lines of the amount carried that debit &#39;NA_Cost&#39;, credit &#39;NA_UnrealPriceGL&#39;, debit &#39;PL_UnrealPriceGL&#39; and credit &#39;PL_Other&#39;, because that loss was realised before the lot was taken on; for such a lot the lines of this component then do not sum to nil in each economic bucket. Available values: Undefined, Premium, OID, MarketDiscount, AcquisitionPremium, CoreMarket, CrossGainLoss, TradedInterest, Income, Expense, Fee, Tax, ChargeableGain, IndexationAllowance, Rebasing1982, Dilution, WashSaleDeferral. |
| **economic_bucket_variant** | **str** | Optional | Further categorisation of a journal entry line. LongTerm/ShortTerm: based on whether the ActivityDate is more than a year after the purchase trade date. Bought/Sold: the direction of traded interest. Rounding: a cost normalisation line that removes a rounding difference. TradeDateToSettlementDate: FX gain/loss between trade date and settlement date. InLieuSubstitution: FX gain/loss from settling in a different currency when the original settlement currency is the portfolio base currency. Coupon/Dividend: the kind of income declared on the movement that produced the line, for the gross income line and for a Fee or Tax taken out of that income. Fee/Tax: the kind of charge declared on the movement that produced the line, where the whole line is the charge (&#39;PL_Fees&#39;, or &#39;PL_Carry&#39; with component &#39;Expense&#39;). DeemedDisposal: realised gain from rebasing a holding&#39;s cost to its value at a valuation point, without disposing of any units. Available values: Undefined, ShortTerm, LongTerm, Bought, Sold, TradeDateToSettlementDate, Rounding, InLieuSubstitution, Coupon, Dividend, Fee, Tax, DeemedDisposal. |
| **levels** | **List[str]** | Optional | Resolved data from the general ledger profile where the GeneralLedgerProfileCode is specified in the GetJournalEntryLines request body. |
| **source_levels** | **List[str]** | Optional | Source data from the general ledger profile where the GeneralLedgerProfileCode is specified in the GetJournalEntryLines request body. |
| **movement_sign** | **str** | Optional | Indicates if the Journal Entry Line corresponds to a Long or Short movement. Available values: NA, Long, Short. |
| **holding_sign** | **str** | Optional | Indicates if the Journal Entry Line is operating against a Long or Short holding. Available values: NA, Long, Short. |
| **ledger_column** | **str** | Optional | Indicates if the Journal Entry Line is credit or debit. Available values: Debit, Credit. |
| **journal_entry_line_type** | **str** | Optional | Indicates the Journal Entry Line type. Available values: Default, Reversal, TrueUp. |
| **share_class_breakdowns** | [List[JournalEntryLineShareClassBreakdown]](JournalEntryLineShareClassBreakdown.md) | Optional | Share Class breakdown data for this Journal Entry Line. |
| **custodian_account_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **custodian_account_type** | **str** | Optional | Indicates the Account Type of the resolved Custodian Account for this Journal Entry Line. |
| **bucket_memberships** | [List[BucketMembership]](BucketMembership.md) | Optional | The bucket this Journal Entry Line is assigned to in each of the Fund Configuration&#39;s bucket sets that covers the NAV type, in bucket set definition order. Each bucket set classifies the line independently, so a line normally carries one entry per bucket set. |
| **links** | [List[Link]](Link.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.FundJournalEntryLine import FundJournalEntryLine

instance = FundJournalEntryLine(
    accounting_date=datetime.now(),  # required — The Journal Entry Line accounting date.
    activity_date=datetime.now(),  # required — The actual date of the activity. Differs from the accounting date when creating journals that would occur in a closed period.
    portfolio_id=ResourceId(...),  # required
    instrument_id="...",  # required — To indicate the instrument of the transaction that the Journal Entry Line posted for, if applicable.
    instrument_scope="...",  # required — The scope in which the Journal Entry Line instrument is in.
    sub_holding_keys=PerpetualProperty(...),  # optional — The sub-holding properties which are part of the AccountingKey.
    tax_lot_id="...",  # optional — If the holding type is &#39;B&#39; (settled cash balance), this is 1. Otherwise, this is the ID of a tax lot if applicable, or the source ID of the original transaction if not.
    general_ledger_account_code="...",  # required — The code of the account in the general ledger the Journal Entry was posted to.
    local=CurrencyAndAmount(...),  # required
    base=CurrencyAndAmount(...),  # required
    units=0.0,  # required — Units held for the Journal Entry Line.
    posting_module_code="...",  # optional — The code of the posting module where the posting rules derived the Journal Entry lines.
    posting_rule="...",  # required — The rule generating the Journal Entry Line.
    posting_rule_version=0,  # optional — The version of the rule generating the Journal Entry Line. Null where no rule matched the line.
    as_at_date=datetime.now(),  # required — The corresponding input date and time of the Transaction generating the Journal Entry Line.
    activities_description="...",  # optional — This would be the description of the business activities this Journal Entry Line is for.
    source_type="...",  # required — The type of source for the Journal Entry Line. Available values: LusidTransaction, LusidValuation, Manual, External.
    source_id="...",  # required — For the Lusid Source Type this will be the txn Id. For the rest will be what the user populates.
    properties=ModelProperty(...),  # optional — A set of properties for the Abor.
    movement_name="...",  # optional — If the JE Line is generated from a transaction, the name of the side in the transaction type&#39;s movement. If from a valuation, this is &#39;MarkToMarket&#39;.
    txn_type="...",  # optional — If the JE Line is generated from a transaction, the type of that transaction. Null where the line is not linked to a transaction, such as a valuation line.
    holding_type="...",  # required — One of the LUSID holding types such as &#39;P&#39; for position or &#39;B&#39; for settled cash balance.
    economic_bucket="...",  # required — LUSID automatically categorises a JE Line into a broad economic bucket such as &#39;NA_Cost&#39; or &#39;PL_RealPriceGL&#39;.
    economic_bucket_component="...",  # optional — Sub bucket of the economic bucket. Premium/OID/MarketDiscount/AcquisitionPremium: the element of amortised cost realised on the line. CoreMarket: the realised price gain/loss in the local currency. CrossGainLoss: the realised gain/loss from the interaction of the price and FX movements. TradedInterest: interest bought or sold with the position, with variant &#39;Bought&#39; or &#39;Sold&#39;. Income/Expense: the line is the income or expense declared on the movement that produced it. Fee/Tax: the kind of charge declared on the movement, where the charge is a slice of a wider bucket such as &#39;CA_Capital&#39;, or of the income named by variant &#39;Coupon&#39; or &#39;Dividend&#39; on &#39;PL_Carry&#39;. ChargeableGain/IndexationAllowance/Rebasing1982: the split of a realised price gain under the UK chargeable-gains rules into the chargeable gain, the indexation allowance taken against it and, for a holding held on 31 March 1982, the rebasing difference; for a holding not in sterling the statutory gain is ChargeableGain plus the disposal&#39;s CrossGainLoss and PL_RealFXGL lines. Dilution: the dilution adjustment of a deal split into price components, on the line of the movement that reads Transaction/system/PriceComponentDilution. WashSaleDeferral: a loss the US wash sale rule disallows, on the ledger of a portfolio that elects the rule; on the date the replacement shares take the loss, lines of the same amount on their tax lot debit &#39;NA_Cost&#39; and credit &#39;PL_RealPriceGL&#39;, and credit &#39;NA_UnrealPriceGL&#39; and debit &#39;PL_UnrealPriceGL&#39; so that net assets do not move, and the lines are reversed when the replacement shares are sold. The &#39;PL_RealPriceGL&#39; line carries the variant &#39;ShortTerm&#39; or &#39;LongTerm&#39; for the tax holding period of the shares sold, and the other lines carry none. Where the term of a sale for tax differs from its term on the books, a pair of lines that sums to nil, on &#39;PL_RealPriceGL&#39; and on &#39;PL_RealFXGL&#39;, moves the sale&#39;s book gain or loss from the one variant to the other. The term for tax counts days and includes the holding period carried over from shares sold at a deferred loss. A lot taken on already carrying a disallowed loss (&#39;washSaleTakeOn&#39;) has no line with this component on the date it is taken on yet, and its sale writes the lines of the reversal alone. The component is to appear on the take-on as well, on lines of the amount carried that debit &#39;NA_Cost&#39;, credit &#39;NA_UnrealPriceGL&#39;, debit &#39;PL_UnrealPriceGL&#39; and credit &#39;PL_Other&#39;, because that loss was realised before the lot was taken on; for such a lot the lines of this component then do not sum to nil in each economic bucket. Available values: Undefined, Premium, OID, MarketDiscount, AcquisitionPremium, CoreMarket, CrossGainLoss, TradedInterest, Income, Expense, Fee, Tax, ChargeableGain, IndexationAllowance, Rebasing1982, Dilution, WashSaleDeferral.
    economic_bucket_variant="...",  # optional — Further categorisation of a journal entry line. LongTerm/ShortTerm: based on whether the ActivityDate is more than a year after the purchase trade date. Bought/Sold: the direction of traded interest. Rounding: a cost normalisation line that removes a rounding difference. TradeDateToSettlementDate: FX gain/loss between trade date and settlement date. InLieuSubstitution: FX gain/loss from settling in a different currency when the original settlement currency is the portfolio base currency. Coupon/Dividend: the kind of income declared on the movement that produced the line, for the gross income line and for a Fee or Tax taken out of that income. Fee/Tax: the kind of charge declared on the movement that produced the line, where the whole line is the charge (&#39;PL_Fees&#39;, or &#39;PL_Carry&#39; with component &#39;Expense&#39;). DeemedDisposal: realised gain from rebasing a holding&#39;s cost to its value at a valuation point, without disposing of any units. Available values: Undefined, ShortTerm, LongTerm, Bought, Sold, TradeDateToSettlementDate, Rounding, InLieuSubstitution, Coupon, Dividend, Fee, Tax, DeemedDisposal.
    levels=,  # optional — Resolved data from the general ledger profile where the GeneralLedgerProfileCode is specified in the GetJournalEntryLines request body.
    source_levels=,  # optional — Source data from the general ledger profile where the GeneralLedgerProfileCode is specified in the GetJournalEntryLines request body.
    movement_sign="...",  # optional — Indicates if the Journal Entry Line corresponds to a Long or Short movement. Available values: NA, Long, Short.
    holding_sign="...",  # optional — Indicates if the Journal Entry Line is operating against a Long or Short holding. Available values: NA, Long, Short.
    ledger_column="...",  # optional — Indicates if the Journal Entry Line is credit or debit. Available values: Debit, Credit.
    journal_entry_line_type="...",  # optional — Indicates the Journal Entry Line type. Available values: Default, Reversal, TrueUp.
    share_class_breakdowns=[],  # optional — Share Class breakdown data for this Journal Entry Line.
    custodian_account_id=ResourceId(...),  # optional
    custodian_account_type="...",  # optional — Indicates the Account Type of the resolved Custodian Account for this Journal Entry Line.
    bucket_memberships=[],  # optional — The bucket this Journal Entry Line is assigned to in each of the Fund Configuration&#39;s bucket sets that covers the NAV type, in bucket set definition order. Each bucket set classifies the line independently, so a line normally carries one entry per bucket set.
    links=[]  # optional
)
```

- [ResourceId](ResourceId.md)
- [PerpetualProperty](PerpetualProperty.md) — used in `sub_holding_keys`
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [CurrencyAndAmount](CurrencyAndAmount.md)
- [ModelProperty](ModelProperty.md) — used in `properties`
- [JournalEntryLineShareClassBreakdown](JournalEntryLineShareClassBreakdown.md) — used in `share_class_breakdowns`
- [ResourceId](ResourceId.md)
- [BucketMembership](BucketMembership.md) — used in `bucket_memberships`
- [Link](Link.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

