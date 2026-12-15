# TransactionType

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **aliases** | [List[TransactionTypeAlias]](TransactionTypeAlias.md) | Required | List of transaction types that map to this specific transaction configuration |
| **movements** | [List[TransactionTypeMovement]](TransactionTypeMovement.md) | Required | Movement data for the transaction type |
| **properties** | [Dict[str, PerpetualProperty]](PerpetualProperty.md) | Optional | Properties attached to the transaction type |
| **calculations** | [List[TransactionTypeCalculation]](TransactionTypeCalculation.md) | Optional | Calculations to be performed for the transaction type |
| **scope** | **str** | Optional | The scope in which the transaction type exists. |
| **metadata** | **Dict[str, List[ResponseMetaData]]** | Optional | Contains warnings related to the transaction type as saved, such as a copy of a platform transaction type whose movement lacks an option the platform&#39;s type now carries. |
| **links** | [List[Link]](Link.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TransactionType import TransactionType

instance = TransactionType(
    aliases=[],  # required — List of transaction types that map to this specific transaction configuration
    movements=[],  # required — Movement data for the transaction type
    properties=PerpetualProperty(...),  # optional — Properties attached to the transaction type
    calculations=[],  # optional — Calculations to be performed for the transaction type
    scope="...",  # optional — The scope in which the transaction type exists.
    metadata=,  # optional — Contains warnings related to the transaction type as saved, such as a copy of a platform transaction type whose movement lacks an option the platform&#39;s type now carries.
    links=[]  # optional
)
```


## Related Models

- [TransactionTypeAlias](TransactionTypeAlias.md) — used in `aliases`
- [TransactionTypeMovement](TransactionTypeMovement.md) — used in `movements`
- [PerpetualProperty](PerpetualProperty.md) — used in `properties`
- [TransactionTypeCalculation](TransactionTypeCalculation.md) — used in `calculations`
- [Link](Link.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

