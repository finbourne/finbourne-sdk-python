# PartnerAllocationPoolSources

The amount reaching a pool by each route: its bucket's lines, lines tagged with its character and lines allocated  directly to one partner.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **bucket** | **float** | Required | The amount reaching the pool from the lines its bucket&#39;s rule placed. |
| **line_tag** | **float** | Required | The amount reaching the pool from lines tagged with its character. |
| **direct** | **float** | Required | The amount reaching the pool from lines allocated directly to one partner. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PartnerAllocationPoolSources import PartnerAllocationPoolSources

instance = PartnerAllocationPoolSources(
    bucket=0.0,  # required — The amount reaching the pool from the lines its bucket&#39;s rule placed.
    line_tag=0.0,  # required — The amount reaching the pool from lines tagged with its character.
    direct=0.0  # required — The amount reaching the pool from lines allocated directly to one partner.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

