# CollateralSubstitutionConstituent

A single collateral instrument taking part in a FlexibleRepoCollateralSubstitutionEvent, either as outgoing  collateral being returned or as incoming collateral replacing it. Contains a reference to the instrument as a  NewInstrument object, an optional amount and the type of that amount (Units or Percentage of current units).
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **instrument** | [NewInstrument](NewInstrument.md) | Required | *No description available.* |
| **amount** | **float** | Optional | If AmountType is set to Units, this field represents the number of units of the instrument being transferred.  If AmountType is set to Percentage, this field represents the percentage of the repoed units of the instrument being transferred.  Required for outgoing collateral. For incoming collateral it is required when AdjustCollateralUnits is false,  when the instrument is held in the units given and its AmountType must be Units; it must be omitted when  AdjustCollateralUnits is true, and is then filled in with the units calculated automatically from market  value when the event is read on or after its settlement date, and null before it. |
| **amount_type** | **str** | Optional | The type of amount represented by the Amount field.  I.e., does it represent a number of units or a percentage of the repoed units of the instrument?  Supported string (enumeration) values are: [Percentage, Units]. Defaults to Units. Must be Units for incoming  collateral. Available values: Percentage, Units. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.CollateralSubstitutionConstituent import CollateralSubstitutionConstituent

instance = CollateralSubstitutionConstituent(
    instrument=NewInstrument(...),  # required
    amount=0.0,  # optional — If AmountType is set to Units, this field represents the number of units of the instrument being transferred.  If AmountType is set to Percentage, this field represents the percentage of the repoed units of the instrument being transferred.  Required for outgoing collateral. For incoming collateral it is required when AdjustCollateralUnits is false,  when the instrument is held in the units given and its AmountType must be Units; it must be omitted when  AdjustCollateralUnits is true, and is then filled in with the units calculated automatically from market  value when the event is read on or after its settlement date, and null before it.
    amount_type="..."  # optional — The type of amount represented by the Amount field.  I.e., does it represent a number of units or a percentage of the repoed units of the instrument?  Supported string (enumeration) values are: [Percentage, Units]. Defaults to Units. Must be Units for incoming  collateral. Available values: Percentage, Units.
)
```


## Related Models

- [NewInstrument](NewInstrument.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

