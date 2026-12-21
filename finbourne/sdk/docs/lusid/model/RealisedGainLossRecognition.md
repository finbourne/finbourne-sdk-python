# RealisedGainLossRecognition

For a sale on a NAV type that recognises amortisation on a schedule: the amortisation the sold units had recognised  at the last recognition date before the sale, and the catch-up the sale realises on top of it. Together they are  the sale's realised amortisation.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **recognition_date** | **datetime** | Optional | *No description available.* |
| **previously_recognised** | [AmortisationComponents](AmortisationComponents.md) | Optional | *No description available.* |
| **previously_recognised_portfolio_ccy** | [AmortisationComponents](AmortisationComponents.md) | Optional | *No description available.* |
| **catch_up** | [AmortisationComponents](AmortisationComponents.md) | Optional | *No description available.* |
| **catch_up_portfolio_ccy** | [AmortisationComponents](AmortisationComponents.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.RealisedGainLossRecognition import RealisedGainLossRecognition

instance = RealisedGainLossRecognition(
    recognition_date=datetime.now(),  # optional
    previously_recognised=AmortisationComponents(...),  # optional
    previously_recognised_portfolio_ccy=AmortisationComponents(...),  # optional
    catch_up=AmortisationComponents(...),  # optional
    catch_up_portfolio_ccy=AmortisationComponents(...)  # optional
)
```

- [AmortisationComponents](AmortisationComponents.md)
- [AmortisationComponents](AmortisationComponents.md)
- [AmortisationComponents](AmortisationComponents.md)
- [AmortisationComponents](AmortisationComponents.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

