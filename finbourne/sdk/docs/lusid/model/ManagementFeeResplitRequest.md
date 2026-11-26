# ManagementFeeResplitRequest

The request to re-split a partnership fund's prepaid management fee periods between the fee payable and the  receivable from the manager.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **period_start** | **datetime** | Optional | The start of the window to re-split, exclusive: every prepaid period whose window meets it is re-split. Defaults to the fund&#39;s earliest prepaid period. |
| **period_end** | **datetime** | Optional | The end of the window to re-split, inclusive. Defaults to the latest prepaid period. |
| **dry_run** | **bool** | Optional | When true, nothing is written and the response says which prepaid periods&#39; splits are out of date. Defaults to false. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.ManagementFeeResplitRequest import ManagementFeeResplitRequest

instance = ManagementFeeResplitRequest(
    period_start=datetime.now(),  # optional — The start of the window to re-split, exclusive: every prepaid period whose window meets it is re-split. Defaults to the fund&#39;s earliest prepaid period.
    period_end=datetime.now(),  # optional — The end of the window to re-split, inclusive. Defaults to the latest prepaid period.
    dry_run=True  # optional — When true, nothing is written and the response says which prepaid periods&#39; splits are out of date. Defaults to false.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

