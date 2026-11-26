# PartnershipTypeDifference

A transaction type a fund's portfolios resolve whose register deltas are not its contract, whose sides its scope does not define, or whose line legs lack the option that books them into the registry.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **source** | **str** | Required | The source the transaction type is defined in. |
| **type** | **str** | Required | The transaction type. |
| **scope** | **str** | Required | The transaction type scope the fund&#39;s portfolio resolves the type in. |
| **expected** | [List[PackRegisterDelta]](PackRegisterDelta.md) | Required | The register balance deltas the pack&#39;s contract expects of the type. |
| **actual** | [List[RegisterDeltaMovement]](RegisterDeltaMovement.md) | Required | The register balance deltas the type&#39;s movements carry, each named by its movement. |
| **missing_sides** | **List[str]** | Required | The sides the type&#39;s movements book through that the fund&#39;s transaction type scope does not define, so the type cannot be booked there; empty when every side is defined. |
| **missing_options** | [List[MissingMovementOption]](MissingMovementOption.md) | Required | The movement options the type&#39;s line legs must carry to book the register and do not, each named by its movement. A leg that moves a register balance, or books the line&#39;s units and cost, without the &#39;Registry&#39; option books into the portfolio&#39;s holdings, where the register never looks; empty when every line leg carries it. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PartnershipTypeDifference import PartnershipTypeDifference

instance = PartnershipTypeDifference(
    source="...",  # required — The source the transaction type is defined in.
    type="...",  # required — The transaction type.
    scope="...",  # required — The transaction type scope the fund&#39;s portfolio resolves the type in.
    expected=[],  # required — The register balance deltas the pack&#39;s contract expects of the type.
    actual=[],  # required — The register balance deltas the type&#39;s movements carry, each named by its movement.
    missing_sides=,  # required — The sides the type&#39;s movements book through that the fund&#39;s transaction type scope does not define, so the type cannot be booked there; empty when every side is defined.
    missing_options=[]  # required — The movement options the type&#39;s line legs must carry to book the register and do not, each named by its movement. A leg that moves a register balance, or books the line&#39;s units and cost, without the &#39;Registry&#39; option books into the portfolio&#39;s holdings, where the register never looks; empty when every line leg carries it.
)
```

- [PackRegisterDelta](PackRegisterDelta.md) — used in `expected`
- [RegisterDeltaMovement](RegisterDeltaMovement.md) — used in `actual`
- [MissingMovementOption](MissingMovementOption.md) — used in `missing_options`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

