# PackTypeContract

The register deltas a transaction type must carry for the partner register to read right.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **type** | **str** | Required | The transaction type the contract is for. |
| **required_deltas** | [List[PackRegisterDelta]](PackRegisterDelta.md) | Required | The register balance deltas the type must carry, counted with repeats. |
| **optional_deltas** | [List[PackRegisterDelta]](PackRegisterDelta.md) | Required | The register balance deltas the type may carry, each at most once, in the direction given and from the source given. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PackTypeContract import PackTypeContract

instance = PackTypeContract(
    type="...",  # required — The transaction type the contract is for.
    required_deltas=[],  # required — The register balance deltas the type must carry, counted with repeats.
    optional_deltas=[]  # required — The register balance deltas the type may carry, each at most once, in the direction given and from the source given.
)
```

- [PackRegisterDelta](PackRegisterDelta.md) — used in `required_deltas`
- [PackRegisterDelta](PackRegisterDelta.md) — used in `optional_deltas`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

