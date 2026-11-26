# SaveMultiQueryResultsToDriveRequest

Where (and how) to save the results of a custom multi-query to Drive as one file: the body equivalent of the query parameters of `GET api/MultiQueryBackground/{executionId}/drive`, each result formatted as `PUT {executionId}/download` formats it.
## Properties

| Name | Type | Required | Description |
|------|------|----------|-------------|
| **drive_location_and_file_name** | **str** | Required | Location and file name within Drive where this should be saved to. Missing paths will be created, and extension (if given) will be ignored and inferred from the chosen format (zip where several results are zipped). May contain the placeholders &#x60;{executionId}&#x60;, &#x60;{date:format}&#x60; (when the queries started, UTC, e.g. &#x60;{date:yyyyMMdd}&#x60;) and &#x60;{param:name}&#x60; (the value of a scalar parameter). |
| **may_overwrite** | **bool** | Optional | If there is an existing file at the requested location with the same name should this be overridden, or an error returned? False by default. |
| **format** | [ExportType](ExportType.md) | Optional | *No description available.* |
| **drive_template_location** | **str** | Optional | Drive path and full file name including extension to be used for the export. Only some export types support templates, such as Excel and Pdf, and this will need to match the format type, if given. A formatted excel save may not start from a template, so none of the results are formatted as their Saved Queries are. |
| **date_time_format** | **str** | Optional | Format to apply for DateTime data not otherwise formatted, leaving blank gives the Luminesce Exporter default, currently &#x60;yyyy-MM-dd HH:mm:ss.fff&#x60; |
| **load_wait_milliseconds** | **int** | Optional | Optional maximum additional wait period for post execution platform processing. |
| **timezone** | **str** | Optional | The IANA timezone the &#x60;dateTime&#x60; columns of every formatted result are shown in, e.g. &#x60;Europe/London&#x60;: UTC if not given |
| **locale** | **str** | Optional | The BCP-47 locale the numbers of every formatted result are shown in (their decimal and thousands separators), and the &#x60;L&#x60; date format is of, e.g. &#x60;en-GB&#x60;: invariant if not given |
| **queries** | [List[CustomMultiQueryResultFormatting]](CustomMultiQueryResultFormatting.md) | Optional | How the result of each query is exported, by its name, as for &#x60;PUT {executionId}/download&#x60; |


## Usage

### Creating from keyword arguments

```python
from finbourne.sdk.services.luminesce.models.SaveMultiQueryResultsToDriveRequest import SaveMultiQueryResultsToDriveRequest

instance = SaveMultiQueryResultsToDriveRequest(
    drive_location_and_file_name="...",  # required — Location and file name within Drive where this should be saved to. Missing paths will be created, and extension (if given) will be ignored and inferred from the chosen format (zip where several results are zipped). May contain the placeholders &#x60;{executionId}&#x60;, &#x60;{date:format}&#x60; (when the queries started, UTC, e.g. &#x60;{date:yyyyMMdd}&#x60;) and &#x60;{param:name}&#x60; (the value of a scalar parameter).
    may_overwrite=True,  # optional — If there is an existing file at the requested location with the same name should this be overridden, or an error returned? False by default.
    format=ExportType(...),  # optional
    drive_template_location="...",  # optional — Drive path and full file name including extension to be used for the export. Only some export types support templates, such as Excel and Pdf, and this will need to match the format type, if given. A formatted excel save may not start from a template, so none of the results are formatted as their Saved Queries are.
    date_time_format="...",  # optional — Format to apply for DateTime data not otherwise formatted, leaving blank gives the Luminesce Exporter default, currently &#x60;yyyy-MM-dd HH:mm:ss.fff&#x60;
    load_wait_milliseconds=0,  # optional — Optional maximum additional wait period for post execution platform processing.
    timezone="...",  # optional — The IANA timezone the &#x60;dateTime&#x60; columns of every formatted result are shown in, e.g. &#x60;Europe/London&#x60;: UTC if not given
    locale="...",  # optional — The BCP-47 locale the numbers of every formatted result are shown in (their decimal and thousands separators), and the &#x60;L&#x60; date format is of, e.g. &#x60;en-GB&#x60;: invariant if not given
    queries=[]  # optional — How the result of each query is exported, by its name, as for &#x60;PUT {executionId}/download&#x60;
)
```

- [ExportType](ExportType.md)
- [CustomMultiQueryResultFormatting](CustomMultiQueryResultFormatting.md) — used in `queries`


[Back to top](#) · [Back to API list](../../api_endpoints.md) · [Back to Model list](../../models.md) · [Back to README](../../../../../README.md)

