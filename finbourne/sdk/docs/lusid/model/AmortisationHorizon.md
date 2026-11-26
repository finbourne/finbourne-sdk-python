# AmortisationHorizon

The redemption a bond's cost is amortised towards, chosen per tax lot by whether the lot is held at a premium  (cost per unit above par) or a discount. Each value is one of Maturity, NextCall, NextPut or YieldToWorst and  defaults to Maturity. NextCall strikes a lot to its next call where the call price is below the lot's carrying  value, else to maturity until that call passes, so a discount lot is never struck to a call at or above par.  NextPut strikes to the next put at its price. YieldToWorst strikes to whichever call or the maturity gives the  lowest yield from the lot's cost.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **premium** | **str** | Optional | Available values: Maturity, NextCall, NextPut, YieldToWorst. |
| **discount** | **str** | Optional | Available values: Maturity, NextCall, NextPut, YieldToWorst. |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AmortisationHorizon import AmortisationHorizon

instance = AmortisationHorizon(
    premium="...",  # optional — Available values: Maturity, NextCall, NextPut, YieldToWorst.
    discount="..."  # optional — Available values: Maturity, NextCall, NextPut, YieldToWorst.
)
```



[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

