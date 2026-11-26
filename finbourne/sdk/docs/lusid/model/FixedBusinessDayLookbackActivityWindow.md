# FixedBusinessDayLookbackActivityWindow

The activity window whose since bound on each side is a set number of business days before that side's  effectiveAt, counted in a time zone against optional holiday calendars, with each side configured on its own.  Stateless, so it is accepted under every effectiveAtProgression.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **left** | [RecBusinessDayLookbackSide](RecBusinessDayLookbackSide.md) | Required | *No description available.* |
| **right** | [RecBusinessDayLookbackSide](RecBusinessDayLookbackSide.md) | Required | *No description available.* |
| **window_type** | **str** | Required | Polymorphic discriminator. Supported types: Contiguous, FixedPeriodLookback, FixedBusinessDayLookback. Contiguous requires effectiveAtProgression Series; the lookback types are accepted under any progression. Available values: Contiguous, FixedPeriodLookback, FixedBusinessDayLookback, Explicit, ClosedPeriod, ContiguousAsAt. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.FixedBusinessDayLookbackActivityWindow import FixedBusinessDayLookbackActivityWindow

instance = FixedBusinessDayLookbackActivityWindow(
    left=RecBusinessDayLookbackSide(...),  # required
    right=RecBusinessDayLookbackSide(...),  # required
    window_type="..."  # required — Polymorphic discriminator. Supported types: Contiguous, FixedPeriodLookback, FixedBusinessDayLookback. Contiguous requires effectiveAtProgression Series; the lookback types are accepted under any progression. Available values: Contiguous, FixedPeriodLookback, FixedBusinessDayLookback, Explicit, ClosedPeriod, ContiguousAsAt.
)
```


## Related Models

- [RecBusinessDayLookbackSide](RecBusinessDayLookbackSide.md)
- [RecBusinessDayLookbackSide](RecBusinessDayLookbackSide.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

