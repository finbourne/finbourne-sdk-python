# TaxChange

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **id** | **str** | Required | An identifier unique within a read, built from the level and the item id. |
| **level** | **str** | Required | The level of the tax records the item sits at. Available values: ReturnLine, Provision, PoolRecord, Holding, DisposalMatch, Classification, Acknowledgement. A Provision is that of one valuation point of the Tax NAV type and a Classification that of one instrument. An Acknowledgement is not a tax record: it is an acknowledgement of the late changes to a Final return, always Added, with the digest acknowledged and the reason as its fields and who acknowledged and when on its cause. |
| **item_id** | **str** | Required | The identity of the item within its level, the same at both as-at times. Pass it as itemId, with the level, to compare the one item. A ReturnLine is LineA, LineD or LineLR; a Provision is navTypeCode:valuationPointCode; a Holding is portfolioScope/portfolioCode:instrument; a PoolRecord is a Holding&#39;s id followed by :role; a DisposalMatch is portfolioScope/portfolioCode:transactionId:instrument:matchRule; a Classification is the instrument; an Acknowledgement is its place among the period&#39;s acknowledgements, as six digits. |
| **change_type** | **str** | Required | How the item differs between the two as-at times. Available values: Added (known only at toAsAt), Removed (known only at fromAsAt), Changed. |
| **tax_period** | [TaxAccountingPeriod](TaxAccountingPeriod.md) | Required | *No description available.* |
| **period_closed** | **bool** | Required | Whether the period&#39;s tax return was Final at toAsAt. |
| **portfolio** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **instrument_id** | **str** | Optional | The LUSID unique identifier of the item&#39;s instrument. Absent for an item with no instrument. |
| **instrument_name** | **str** | Optional | The name of the item&#39;s instrument at toAsAt. Absent for an item with no instrument. |
| **description** | **str** | Required | A description of the item. |
| **fields** | [List[TaxChangeField]](TaxChangeField.md) | Required | Every figure of the item at the two as-at times, whether or not it changed. |
| **causes** | [List[TaxChangeCause]](TaxChangeCause.md) | Required | The changes written after fromAsAt and no later than toAsAt that explain the row. Empty where no cause can be attributed. More than one where several changes explain it. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxChange import TaxChange

instance = TaxChange(
    id="...",  # required — An identifier unique within a read, built from the level and the item id.
    level="...",  # required — The level of the tax records the item sits at. Available values: ReturnLine, Provision, PoolRecord, Holding, DisposalMatch, Classification, Acknowledgement. A Provision is that of one valuation point of the Tax NAV type and a Classification that of one instrument. An Acknowledgement is not a tax record: it is an acknowledgement of the late changes to a Final return, always Added, with the digest acknowledged and the reason as its fields and who acknowledged and when on its cause.
    item_id="...",  # required — The identity of the item within its level, the same at both as-at times. Pass it as itemId, with the level, to compare the one item. A ReturnLine is LineA, LineD or LineLR; a Provision is navTypeCode:valuationPointCode; a Holding is portfolioScope/portfolioCode:instrument; a PoolRecord is a Holding&#39;s id followed by :role; a DisposalMatch is portfolioScope/portfolioCode:transactionId:instrument:matchRule; a Classification is the instrument; an Acknowledgement is its place among the period&#39;s acknowledgements, as six digits.
    change_type="...",  # required — How the item differs between the two as-at times. Available values: Added (known only at toAsAt), Removed (known only at fromAsAt), Changed.
    tax_period=TaxAccountingPeriod(...),  # required
    period_closed=True,  # required — Whether the period&#39;s tax return was Final at toAsAt.
    portfolio=ResourceId(...),  # optional
    instrument_id="...",  # optional — The LUSID unique identifier of the item&#39;s instrument. Absent for an item with no instrument.
    instrument_name="...",  # optional — The name of the item&#39;s instrument at toAsAt. Absent for an item with no instrument.
    description="...",  # required — A description of the item.
    fields=[],  # required — Every figure of the item at the two as-at times, whether or not it changed.
    causes=[]  # required — The changes written after fromAsAt and no later than toAsAt that explain the row. Empty where no cause can be attributed. More than one where several changes explain it.
)
```

- [TaxAccountingPeriod](TaxAccountingPeriod.md)
- [ResourceId](ResourceId.md)
- [TaxChangeField](TaxChangeField.md) — used in `fields`
- [TaxChangeCause](TaxChangeCause.md) — used in `causes`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

