# NextPeriodApportionment

The latest apportionment factors recalculated against a final valuation point, for the period after it.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **version** | **int** | Required | The version of the factors. Each recalculation against the valuation point adds a version; earlier ones are kept. |
| **calculated_as_at** | **datetime** | Required | The asAt the factors were recalculated at. |
| **nodes** | [List[NextPeriodApportionmentNode]](NextPeriodApportionmentNode.md) | Required | The factors for the fund, and for each allocation group the fund apportions within. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.NextPeriodApportionment import NextPeriodApportionment

instance = NextPeriodApportionment(
    version=0,  # required — The version of the factors. Each recalculation against the valuation point adds a version; earlier ones are kept.
    calculated_as_at=datetime.now(),  # required — The asAt the factors were recalculated at.
    nodes=[]  # required — The factors for the fund, and for each allocation group the fund apportions within.
)
```

- [NextPeriodApportionmentNode](NextPeriodApportionmentNode.md) — used in `nodes`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

