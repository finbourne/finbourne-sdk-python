# PartnerAllocation

One partner's share of an allocation pool.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **investor_record_id** | **str** | Required | The investor record the allocation belongs to. |
| **basis_weight** | **float** | Required | The partner&#39;s weight in the pool&#39;s basis. |
| **amount** | **float** | Required | The amount allocated to the partner. |
| **reason** | **str** | Optional | Why a partner listed at 0.00 took no share of the pool. Available values: Excluded (the bucket&#39;s rule leaves the partner out), Exempt (the partner&#39;s register flag sits it out), ZeroBasis (the partner has nothing on the pool&#39;s basis). Absent on a partner that shares; a partner at 0.00 with no reason shares the pool, but its share rounded to nothing at the pool&#39;s scale. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PartnerAllocation import PartnerAllocation

instance = PartnerAllocation(
    investor_record_id="...",  # required — The investor record the allocation belongs to.
    basis_weight=0.0,  # required — The partner&#39;s weight in the pool&#39;s basis.
    amount=0.0,  # required — The amount allocated to the partner.
    reason="..."  # optional — Why a partner listed at 0.00 took no share of the pool. Available values: Excluded (the bucket&#39;s rule leaves the partner out), Exempt (the partner&#39;s register flag sits it out), ZeroBasis (the partner has nothing on the pool&#39;s basis). Absent on a partner that shares; a partner at 0.00 with no reason shares the pool, but its share rounded to nothing at the pool&#39;s scale.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

