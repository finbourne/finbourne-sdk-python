# TaxChangeField

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **name** | **str** | Required | The name of the figure, for example Units, Cost, IndexedCost, ChargeableGain, Amount, ProvisionAmount, Status or Leaf. |
| **before** | **float** | Optional | The figure at fromAsAt, where it is a number. Absent when the item was not known at fromAsAt. |
| **after** | **float** | Optional | The figure at toAsAt, where it is a number. Absent when the item was not known at toAsAt. |
| **before_text** | **str** | Optional | The figure at fromAsAt, where it is not a number. Absent when the item was not known at fromAsAt. |
| **after_text** | **str** | Optional | The figure at toAsAt, where it is not a number. Absent when the item was not known at toAsAt. |
| **changed** | **bool** | Required | Whether the figure differs between the two as-at times. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxChangeField import TaxChangeField

instance = TaxChangeField(
    name="...",  # required — The name of the figure, for example Units, Cost, IndexedCost, ChargeableGain, Amount, ProvisionAmount, Status or Leaf.
    before=0.0,  # optional — The figure at fromAsAt, where it is a number. Absent when the item was not known at fromAsAt.
    after=0.0,  # optional — The figure at toAsAt, where it is a number. Absent when the item was not known at toAsAt.
    before_text="...",  # optional — The figure at fromAsAt, where it is not a number. Absent when the item was not known at fromAsAt.
    after_text="...",  # optional — The figure at toAsAt, where it is not a number. Absent when the item was not known at toAsAt.
    changed=True  # required — Whether the figure differs between the two as-at times.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

