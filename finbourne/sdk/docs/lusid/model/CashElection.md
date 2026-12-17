# CashElection

Cash election for Events that result in a cash payment.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **election_key** | **str** | Required | Unique key used to identify this election. |
| **exchange_rate** | **float** | Optional | The exchange rate if this is not the declared CashElection.  Defaults to 1 if Election is Declared. |
| **dividend_rate** | **float** | Optional | The payment rate for this CashElection. |
| **is_chosen** | **bool** | Optional | Has this election been chosen.  Only one Election may be Chosen per Event. |
| **is_declared** | **bool** | Optional | Is this the declared CashElection.  Only one Election may be Declared per Event. |
| **is_default** | **bool** | Optional | Is this election the default.  Only one Election may be Default per Event |
| **dividend_currency** | **str** | Required | The payment currency for this CashElection. |
| **payment_date** | **datetime** | Optional | Optional option-level payment date. When set, it takes precedence over the event-level payment date; when omitted, the event-level payment date applies. |
| **rate_breakdown** | [List[RateBreakdownComponent]](RateBreakdownComponent.md) | Optional | Optional tax-characterised payout lines for this election (CashDividendEvent only). When absent or empty, the election produces a single standard payment. |
| **instalments** | [List[CashDividendInstalment]](CashDividendInstalment.md) | Optional | Optional instalments for this election (CashDividendEvent only). Each pays its part of the dividend rate on its own payment date, as its own transaction. The instalment rates must sum to the election&#39;s dividendRate, the event&#39;s paymentDate must be the latest instalment paymentDate, and at least one instalment must be dated. An instalment without a paymentDate books nothing until the date is added. When absent or empty, the election pays once on its payment date. Not combined with rateBreakdown or with an election-level paymentDate. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.CashElection import CashElection

instance = CashElection(
    election_key="...",  # required — Unique key used to identify this election.
    exchange_rate=0.0,  # optional — The exchange rate if this is not the declared CashElection.  Defaults to 1 if Election is Declared.
    dividend_rate=0.0,  # optional — The payment rate for this CashElection.
    is_chosen=True,  # optional — Has this election been chosen.  Only one Election may be Chosen per Event.
    is_declared=True,  # optional — Is this the declared CashElection.  Only one Election may be Declared per Event.
    is_default=True,  # optional — Is this election the default.  Only one Election may be Default per Event
    dividend_currency="...",  # required — The payment currency for this CashElection.
    payment_date=datetime.now(),  # optional — Optional option-level payment date. When set, it takes precedence over the event-level payment date; when omitted, the event-level payment date applies.
    rate_breakdown=[],  # optional — Optional tax-characterised payout lines for this election (CashDividendEvent only). When absent or empty, the election produces a single standard payment.
    instalments=[]  # optional — Optional instalments for this election (CashDividendEvent only). Each pays its part of the dividend rate on its own payment date, as its own transaction. The instalment rates must sum to the election&#39;s dividendRate, the event&#39;s paymentDate must be the latest instalment paymentDate, and at least one instalment must be dated. An instalment without a paymentDate books nothing until the date is added. When absent or empty, the election pays once on its payment date. Not combined with rateBreakdown or with an election-level paymentDate.
)
```

- [RateBreakdownComponent](RateBreakdownComponent.md) — used in `rate_breakdown`
- [CashDividendInstalment](CashDividendInstalment.md) — used in `instalments`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

