# MissingMovementOption

A movement option one of a transaction type's line legs must carry for the register to see what it books, and does not, named by that movement.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **movement_name** | **str** | Optional | The name of the movement that carries the delta. |
| **side** | **str** | Required | The side of the movement that carries the delta. |
| **option** | **str** | Required | The movement option the leg lacks. Currently always &#39;Registry&#39;. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.MissingMovementOption import MissingMovementOption

instance = MissingMovementOption(
    movement_name="...",  # optional — The name of the movement that carries the delta.
    side="...",  # required — The side of the movement that carries the delta.
    option="..."  # required — The movement option the leg lacks. Currently always &#39;Registry&#39;.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

