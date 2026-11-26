# AllocationEventTransferee

A transferee a Transfer's booking gives a line: the line, and the investment account it is opened under.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **investor_record_id** | **str** | Optional | The transferee&#39;s investor record, as the leg names it. |
| **fund_id** | [ResourceId](ResourceId.md) | Optional | *No description available.* |
| **line_id** | **str** | Optional | The commitment line opened for the transferee. |
| **line** | **str** | Optional | What happens to the line: Open when a booking would open it, Opened when this booking opened it. |
| **investment_account_scope** | **str** | Optional | The scope of the investment account the line is opened under: the fund&#39;s. |
| **investment_account_identifier_type** | **str** | Optional | The type of the investment account&#39;s identifier, as a property key. An account a transfer opens is identified by InvestmentAccount/system/TransfereeAccountId. |
| **investment_account_identifier_value** | **str** | Optional | The value of the investment account&#39;s identifier. An account a transfer opens has the value &#39;{fundCode}-{investor record LUID}&#39;, so a retry or a concurrent transfer finds the same account. |
| **investment_account** | **str** | Optional | What happens to the investment account: Existing when the transferee already holds it, Create when a booking would open it, Created when this booking opened it. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AllocationEventTransferee import AllocationEventTransferee

instance = AllocationEventTransferee(
    investor_record_id="...",  # optional — The transferee&#39;s investor record, as the leg names it.
    fund_id=ResourceId(...),  # optional
    line_id="...",  # optional — The commitment line opened for the transferee.
    line="...",  # optional — What happens to the line: Open when a booking would open it, Opened when this booking opened it.
    investment_account_scope="...",  # optional — The scope of the investment account the line is opened under: the fund&#39;s.
    investment_account_identifier_type="...",  # optional — The type of the investment account&#39;s identifier, as a property key. An account a transfer opens is identified by InvestmentAccount/system/TransfereeAccountId.
    investment_account_identifier_value="...",  # optional — The value of the investment account&#39;s identifier. An account a transfer opens has the value &#39;{fundCode}-{investor record LUID}&#39;, so a retry or a concurrent transfer finds the same account.
    investment_account="..."  # optional — What happens to the investment account: Existing when the transferee already holds it, Create when a booking would open it, Created when this booking opened it.
)
```

- [ResourceId](ResourceId.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

