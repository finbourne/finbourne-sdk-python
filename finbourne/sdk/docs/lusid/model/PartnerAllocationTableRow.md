# PartnerAllocationTableRow

One row of a partner allocation table: the amount of the period's profit and loss in one allocation bucket that  an investor record takes exactly.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **investor_record_id** | **str** | Required | The investor record the amount is for. |
| **bucket** | **str** | Required | The allocation bucket of the fund&#39;s allocation bucket set the amount is in. |
| **amount** | **float** | Required | The amount the investor record takes exactly, in the fund&#39;s currency, signed as the partner&#39;s capital moves. |
| **line_id** | **str** | Optional | The register line the amount is for, where the row names one. |
| **currency** | **str** | Optional | The currency of the amount, where the row states one. The amount is in the fund&#39;s currency, so a dry run refuses a row that states another. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PartnerAllocationTableRow import PartnerAllocationTableRow

instance = PartnerAllocationTableRow(
    investor_record_id="...",  # required — The investor record the amount is for.
    bucket="...",  # required — The allocation bucket of the fund&#39;s allocation bucket set the amount is in.
    amount=0.0,  # required — The amount the investor record takes exactly, in the fund&#39;s currency, signed as the partner&#39;s capital moves.
    line_id="...",  # optional — The register line the amount is for, where the row names one.
    currency="..."  # optional — The currency of the amount, where the row states one. The amount is in the fund&#39;s currency, so a dry run refuses a row that states another.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

