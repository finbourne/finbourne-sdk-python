# RecTimeOfDay

A local time of day to the minute, read in the time zone of the side that names it.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **hours** | **int** | Required | The hour of the day, 0 to 23. |
| **minutes** | **int** | Required | The minute of the hour, 0 to 59. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RecTimeOfDay import RecTimeOfDay

instance = RecTimeOfDay(
    hours=0,  # required — The hour of the day, 0 to 23.
    minutes=0  # required — The minute of the hour, 0 to 59.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

