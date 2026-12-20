# TaxTakeOnCheckSummary

The number of take-on reconciliation checks by status.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **total** | **int** | Optional | The number of checks. |
| **passed** | **int** | Optional | The number of checks whose two sides agree within tolerance. |
| **failed** | **int** | Optional | The number of checks whose two sides differ by more than the tolerance. |
| **not_applicable** | **int** | Optional | The number of checks that have nothing to compare, for example the indexation date of a record loaded without one. |
| **all_passing** | **bool** | Optional | True when there is at least one passing check and no failing check. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxTakeOnCheckSummary import TaxTakeOnCheckSummary

instance = TaxTakeOnCheckSummary(
    total=0,  # optional — The number of checks.
    passed=0,  # optional — The number of checks whose two sides agree within tolerance.
    failed=0,  # optional — The number of checks whose two sides differ by more than the tolerance.
    not_applicable=0,  # optional — The number of checks that have nothing to compare, for example the indexation date of a record loaded without one.
    all_passing=True  # optional — True when there is at least one passing check and no failing check.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

