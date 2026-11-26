# SideDefinition

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **side** | **str** | Required | A unique label identifying the side definition. |
| **security** | **str** | Required | The field or property key defining the side&#39;s security, or instrument. |
| **currency** | **str** | Required | The field or property key defining the side&#39;s currency. |
| **rate** | **str** | Required | The field or property key defining the side&#39;s rate. |
| **units** | **str** | Required | The value, field or property key defining the side&#39;s units. |
| **amount** | **str** | Required | The value, field or property key defining the side&#39;s amount |
| **notional_amount** | **str** | Optional | The value, field or property key defining the side&#39;s notional amount |
| **current_face** | **str** | Optional | The value, field or property key defining the side&#39;s current face / outstanding notional. |
| **scope** | **str** | Optional | The scope in which the side definition exists. |
| **metadata** | **Dict[str, List[ResponseMetaData]]** | Optional | Contains warnings related to the side definition, such as a stored copy of a platform side that differs from the platform&#39;s current definition. |
| **links** | [List[Link]](Link.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.SideDefinition import SideDefinition

instance = SideDefinition(
    side="...",  # required — A unique label identifying the side definition.
    security="...",  # required — The field or property key defining the side&#39;s security, or instrument.
    currency="...",  # required — The field or property key defining the side&#39;s currency.
    rate="...",  # required — The field or property key defining the side&#39;s rate.
    units="...",  # required — The value, field or property key defining the side&#39;s units.
    amount="...",  # required — The value, field or property key defining the side&#39;s amount
    notional_amount="...",  # optional — The value, field or property key defining the side&#39;s notional amount
    current_face="...",  # optional — The value, field or property key defining the side&#39;s current face / outstanding notional.
    scope="...",  # optional — The scope in which the side definition exists.
    metadata=,  # optional — Contains warnings related to the side definition, such as a stored copy of a platform side that differs from the platform&#39;s current definition.
    links=[]  # optional
)
```

- [Link](Link.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

