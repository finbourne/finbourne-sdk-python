# TaxLateChangeCorrections

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **var_from** | **datetime** | Required | The start of the tax period, which the ledger was read from. |
| **to** | **datetime** | Required | The datetime the ledger was read to: the time of the request. |
| **reversal_total** | **float** | Required | The capital gain or loss the reversal lines take out of the ledger: the sum of the reversal lines in the realised and unrealised gain and loss buckets, with a gain positive. |
| **true_up_total** | **float** | Required | The capital gain or loss the true-up lines put into the ledger, with a gain positive. |
| **net_total** | **float** | Required | The sum of reversalTotal and trueUpTotal. |
| **line_count** | **int** | Required | The number of correction rows, however many are listed. |
| **lines** | [List[TaxLateChangeCorrectionLine]](TaxLateChangeCorrectionLine.md) | Required | The correction lines summed to one row for each transaction, action and economic bucket, ordered by those. At most 500 are listed. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxLateChangeCorrections import TaxLateChangeCorrections

instance = TaxLateChangeCorrections(
    var_from=datetime.now(),  # required — The start of the tax period, which the ledger was read from.
    to=datetime.now(),  # required — The datetime the ledger was read to: the time of the request.
    reversal_total=0.0,  # required — The capital gain or loss the reversal lines take out of the ledger: the sum of the reversal lines in the realised and unrealised gain and loss buckets, with a gain positive.
    true_up_total=0.0,  # required — The capital gain or loss the true-up lines put into the ledger, with a gain positive.
    net_total=0.0,  # required — The sum of reversalTotal and trueUpTotal.
    line_count=0,  # required — The number of correction rows, however many are listed.
    lines=[]  # required — The correction lines summed to one row for each transaction, action and economic bucket, ordered by those. At most 500 are listed.
)
```

- [TaxLateChangeCorrectionLine](TaxLateChangeCorrectionLine.md) — used in `lines`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

