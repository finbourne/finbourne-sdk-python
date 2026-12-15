# BondCurveConstituent

One bond of a BondCurveData: which bond it is, its price, and optionally the band inside which a miss by  the fitted curve costs nothing.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **instrument_identifiers** | **Dict[str, Optional[str]]** | Optional | The identifiers of a mastered bond, written as on a transaction: a map from an identifier key such as  &#39;Instrument/default/Isin&#39; to its value. Several identifiers can be given. The definition of the bond is  read from the instrument master when the curve is built, at the effective date and as-at time of the  valuation, and the identifiers are resolved as they are for a transaction, in the instrument scopes of  the curve. Identifiers that match no instrument, or more than one, fail the curve.  At most 10 identifiers, each key and each value at most 256 characters long.  Give exactly one of &#x60;instrumentIdentifiers&#x60; and &#x60;instrument&#x60;. |
| **instrument** | [LusidInstrument](LusidInstrument.md) | Optional | *No description available.* |
| **quote** | [MarketQuote](MarketQuote.md) | Optional | *No description available.* |
| **bid_offer_spread** | **float** | Optional | The full width of the band from bid to offer, in the units of the quote, centred on the quote.  A quote of 97.10 with a spread of 0.50 gives a band of 96.85 to 97.35.  Cannot be given together with &#x60;bid&#x60; or &#x60;ask&#x60;. When no band is given, the fit tolerance of the curve applies. |
| **bid** | [MarketQuote](MarketQuote.md) | Optional | *No description available.* |
| **ask** | [MarketQuote](MarketQuote.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.BondCurveConstituent import BondCurveConstituent

instance = BondCurveConstituent(
    instrument_identifiers=,  # optional — The identifiers of a mastered bond, written as on a transaction: a map from an identifier key such as  &#39;Instrument/default/Isin&#39; to its value. Several identifiers can be given. The definition of the bond is  read from the instrument master when the curve is built, at the effective date and as-at time of the  valuation, and the identifiers are resolved as they are for a transaction, in the instrument scopes of  the curve. Identifiers that match no instrument, or more than one, fail the curve.  At most 10 identifiers, each key and each value at most 256 characters long.  Give exactly one of &#x60;instrumentIdentifiers&#x60; and &#x60;instrument&#x60;.
    instrument=LusidInstrument(...),  # optional
    quote=MarketQuote(...),  # optional
    bid_offer_spread=0.0,  # optional — The full width of the band from bid to offer, in the units of the quote, centred on the quote.  A quote of 97.10 with a spread of 0.50 gives a band of 96.85 to 97.35.  Cannot be given together with &#x60;bid&#x60; or &#x60;ask&#x60;. When no band is given, the fit tolerance of the curve applies.
    bid=MarketQuote(...),  # optional
    ask=MarketQuote(...)  # optional
)
```

- [LusidInstrument](LusidInstrument.md)
- [MarketQuote](MarketQuote.md)
- [MarketQuote](MarketQuote.md)
- [MarketQuote](MarketQuote.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

