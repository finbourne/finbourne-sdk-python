# SecurityOfferConstituent

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **new_instrument** | [NewInstrument](NewInstrument.md) | Required | *No description available.* |
| **units_ratio** | [UnitsRatio](UnitsRatio.md) | Required | *No description available.* |
| **settlement_date** | **datetime** | Required | *No description available.* |
| **min_piece_size** | **float** | Optional | *No description available.* |
| **min_increment** | **float** | Optional | *No description available.* |
| **cost_allocation_factor** | **float** | Optional | Optional. The share of the cost of the old holding that is carried to this constituent, from 0 to 1. Only supported on a BankruptcyEvent. Supply it on every security constituent of the election or on none. Without a cash constituent the factors must add up to 1 (within 0.000001). With a cash constituent the cash share of the cost is 1 minus the sum of the factors. Without it the cost is split by the units each constituent delivers. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.SecurityOfferConstituent import SecurityOfferConstituent

instance = SecurityOfferConstituent(
    new_instrument=NewInstrument(...),  # required
    units_ratio=UnitsRatio(...),  # required
    settlement_date=datetime.now(),  # required
    min_piece_size=0.0,  # optional
    min_increment=0.0,  # optional
    cost_allocation_factor=0.0  # optional — Optional. The share of the cost of the old holding that is carried to this constituent, from 0 to 1. Only supported on a BankruptcyEvent. Supply it on every security constituent of the election or on none. Without a cash constituent the factors must add up to 1 (within 0.000001). With a cash constituent the cash share of the cost is 1 minus the sum of the factors. Without it the cost is split by the units each constituent delivers.
)
```


## Related Models

- [NewInstrument](NewInstrument.md)
- [UnitsRatio](UnitsRatio.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

