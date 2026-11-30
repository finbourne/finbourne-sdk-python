# PortfolioTimeZoneConventions

## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **primary_time_zone** | **str** | Required | The IANA time zone identifier (e.g. &#39;America/New_York&#39;, &#39;Asia/Hong_Kong&#39;) used to determine local midnight when extending valuation lookback windows. When set, the lookback floors to midnight in this zone rather than UTC midnight. Accepts any zone in the IANA Time Zone Database (TZDB). Supply &#39;UTC&#39; or &#39;Etc/UTC&#39; to explicitly keep UTC behaviour. |
| **start_of_day** | **str** | Optional | Reserved for future use. The cut label or time-of-day string representing the start of the business day in this portfolio&#39;s time zone. |
| **primary_market_open** | **str** | Optional | Reserved for future use. The cut label or time-of-day string representing the primary market open for this portfolio&#39;s time zone. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.PortfolioTimeZoneConventions import PortfolioTimeZoneConventions

instance = PortfolioTimeZoneConventions(
    primary_time_zone="...",  # required — The IANA time zone identifier (e.g. &#39;America/New_York&#39;, &#39;Asia/Hong_Kong&#39;) used to determine local midnight when extending valuation lookback windows. When set, the lookback floors to midnight in this zone rather than UTC midnight. Accepts any zone in the IANA Time Zone Database (TZDB). Supply &#39;UTC&#39; or &#39;Etc/UTC&#39; to explicitly keep UTC behaviour.
    start_of_day="...",  # optional — Reserved for future use. The cut label or time-of-day string representing the start of the business day in this portfolio&#39;s time zone.
    primary_market_open="..."  # optional — Reserved for future use. The cut label or time-of-day string representing the primary market open for this portfolio&#39;s time zone.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

