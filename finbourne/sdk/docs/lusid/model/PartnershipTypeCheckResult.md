# PartnershipTypeCheckResult

The outcome of checking a fund's transaction types against the type contract of its partnership configuration  pack: the pack checked against and every type whose register balance deltas are not its contract.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **pack** | [PartnershipConfigPack](PartnershipConfigPack.md) | Required | *No description available.* |
| **status** | **str** | Required | The outcome of the check. Available values: Ok, Differences. |
| **differences** | [List[PartnershipTypeDifference]](PartnershipTypeDifference.md) | Required | The transaction types whose register balance deltas are not their contract in the pack, whose movements book through a side the fund&#39;s transaction type scope does not define, or whose line legs lack the &#39;Registry&#39; movement option that books them into the registry; empty when the status is Ok. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PartnershipTypeCheckResult import PartnershipTypeCheckResult

instance = PartnershipTypeCheckResult(
    pack=PartnershipConfigPack(...),  # required
    status="...",  # required — The outcome of the check. Available values: Ok, Differences.
    differences=[]  # required — The transaction types whose register balance deltas are not their contract in the pack, whose movements book through a side the fund&#39;s transaction type scope does not define, or whose line legs lack the &#39;Registry&#39; movement option that books them into the registry; empty when the status is Ok.
)
```


## Related Models

- [PartnershipConfigPack](PartnershipConfigPack.md)
- [PartnershipTypeDifference](PartnershipTypeDifference.md) — used in `differences`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

