# TaxLateChangeFigure

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **name** | **str** | Required | The name of the figure. Available values: LineA, LineD, LineLR, LedgerCapitalGainLoss. |
| **description** | **str** | Required | A description of the figure. |
| **before** | **float** | Required | The figure as the return was finalised. |
| **after** | **float** | Required | The figure as it stands at asAt. |
| **change** | **float** | Required | The figure as it stands less the figure as finalised. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxLateChangeFigure import TaxLateChangeFigure

instance = TaxLateChangeFigure(
    name="...",  # required — The name of the figure. Available values: LineA, LineD, LineLR, LedgerCapitalGainLoss.
    description="...",  # required — A description of the figure.
    before=0.0,  # required — The figure as the return was finalised.
    after=0.0,  # required — The figure as it stands at asAt.
    change=0.0  # required — The figure as it stands less the figure as finalised.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

