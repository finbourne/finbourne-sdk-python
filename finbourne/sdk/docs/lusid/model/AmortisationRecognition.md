# AmortisationRecognition

The amortisation a holding recognised on a recognition date of its NAV type's schedule, one row per tax lot.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **recognition_date** | **datetime** | Optional | *No description available.* |
| **lots** | [List[RecognisedLotAmortisation]](RecognisedLotAmortisation.md) | Optional | *No description available.* |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.lusid.models.AmortisationRecognition import AmortisationRecognition

instance = AmortisationRecognition(
    recognition_date=datetime.now(),  # optional
    lots=[]  # optional
)
```

- [RecognisedLotAmortisation](RecognisedLotAmortisation.md)


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

