We will be using express as the main framework and [tsoa](https://tsoa-community.github.io/docs/) as a framework to abstract away some manual processes such as:

- Route creation (All done in controllers)
- Authentication middleware
- Request validation
- Documentation (Done through annotations)

This means that for the backend we will need to focus on writing:

`response-models`: Typescript *interfaces* which describe what response data will be returned

`request-models`: Typescript *interfaces* which describe what data is expected in the request

`models` of `DTOs`: Typescript *interfaces* which describe the shape of data

`services`: Typescript *classes* which perform operations that are consumed by *controllers*

`controllers`: Typescript *classes* annotated using [tsoa](https://tsoa-community.github.io/docs/) to describe the behavior of routes

## Note on dates

Please be aware that **ALL** dates should be stored as UTC midnight - i.e if you want to store the date `27/04/2022` you must first remove the local timezone offset and then set the time to *exactly* midnight on every level of precision. 

Due to the way readonly props are serialized, the `nanoseconds` and `seconds` fields in `Timestamp` are prefixed with an underscore (`_`) keep this in mind when writing tests etc