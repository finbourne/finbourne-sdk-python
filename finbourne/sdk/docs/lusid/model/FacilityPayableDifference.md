# FacilityPayableDifference

A date on which a Facility's principal balance and its payable differ.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **var_date** | **datetime** | Required | The date the principal balance and the payable differ on. |
| **balance** | **float** | Required | The principal balance at the end of the date. |
| **payable** | **float** | Required | The principal on the payable at the end of the date. |
| **difference** | **float** | Required | The principal balance less the payable. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.FacilityPayableDifference import FacilityPayableDifference

instance = FacilityPayableDifference(
    var_date=datetime.now(),  # required — The date the principal balance and the payable differ on.
    balance=0.0,  # required — The principal balance at the end of the date.
    payable=0.0,  # required — The principal on the payable at the end of the date.
    difference=0.0  # required — The principal balance less the payable.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

