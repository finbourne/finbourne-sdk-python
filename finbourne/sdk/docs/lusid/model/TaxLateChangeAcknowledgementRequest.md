# TaxLateChangeAcknowledgementRequest

A request to acknowledge the late changes to a tax period: the period, the digest of the impact that was read and  the reason the changes are accepted.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **tax_period** | **str** | Required | The tax period whose late changes are acknowledged: a calendar year as four digits. |
| **impact_digest** | **str** | Required | The impactDigest of the impact that was read with GetTaxLateChangeImpact. The request is refused when it is not the digest of the late changes as they stand now. |
| **reason** | **str** | Required | The reason the late changes are accepted. It is kept on the acknowledgement. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.TaxLateChangeAcknowledgementRequest import TaxLateChangeAcknowledgementRequest

instance = TaxLateChangeAcknowledgementRequest(
    tax_period="...",  # required — The tax period whose late changes are acknowledged: a calendar year as four digits.
    impact_digest="...",  # required — The impactDigest of the impact that was read with GetTaxLateChangeImpact. The request is refused when it is not the digest of the late changes as they stand now.
    reason="..."  # required — The reason the late changes are accepted. It is kept on the acknowledgement.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

