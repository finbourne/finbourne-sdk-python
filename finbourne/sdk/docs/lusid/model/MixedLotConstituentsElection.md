# MixedLotConstituentsElection

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **election_key** | **str** | Required | *No description available.* |
| **is_default** | **bool** | Optional | *No description available.* |
| **is_chosen** | **bool** | Optional | *No description available.* |
| **securities_constituents** | [List[SecurityOfferConstituent]](SecurityOfferConstituent.md) | Optional | *No description available.* |
| **cash_constituents** | [List[CashOfferConstituent]](CashOfferConstituent.md) | Optional | *No description available.* |
| **cost_factor** | **float** | Optional | *No description available.* |
| **consent_fee_price** | **float** | Optional | Optional. The consent fee paid to holders who consent, on top of the exchange consideration. Quoted per 1,000 of face for bonds, using the current notional at the effective date of the event, and per unit for other instruments. Must be greater than 0. Required together with ConsentFeeCurrency, and only supported on an ExchangeOfferEvent. |
| **consent_fee_currency** | **str** | Optional | Optional. Currency of the consent fee. Required if a consent fee price is provided, and only supported on an ExchangeOfferEvent. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.MixedLotConstituentsElection import MixedLotConstituentsElection

instance = MixedLotConstituentsElection(
    election_key="...",  # required
    is_default=True,  # optional
    is_chosen=True,  # optional
    securities_constituents=[],  # optional
    cash_constituents=[],  # optional
    cost_factor=0.0,  # optional
    consent_fee_price=0.0,  # optional — Optional. The consent fee paid to holders who consent, on top of the exchange consideration. Quoted per 1,000 of face for bonds, using the current notional at the effective date of the event, and per unit for other instruments. Must be greater than 0. Required together with ConsentFeeCurrency, and only supported on an ExchangeOfferEvent.
    consent_fee_currency="..."  # optional — Optional. Currency of the consent fee. Required if a consent fee price is provided, and only supported on an ExchangeOfferEvent.
)
```

- [SecurityOfferConstituent](SecurityOfferConstituent.md)
- [CashOfferConstituent](CashOfferConstituent.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

