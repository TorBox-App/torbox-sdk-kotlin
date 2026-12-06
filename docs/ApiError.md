
# ApiError

## Properties
| Name | Type | Description | Notes |
| ------------ | ------------- | ------------- | ------------- |
| **success** | **kotlin.Boolean** | False when the request failed. A list with nothing to return answers &#x60;ITEM_NOT_FOUND&#x60; with &#x60;success&#x60; true: the request worked, there is no data. |  |
| **error** | **kotlin.String** | The error code, such as &#x60;BAD_TOKEN&#x60;. Listed in the introduction. |  |
| **detail** | **kotlin.String** | What went wrong, in words. |  |
| **&#x60;data&#x60;** | [**kotlin.Any**](.md) | Extra data for some errors, usually null. For &#x60;VALIDATION_ERROR&#x60; it is the list of problems, each with &#x60;loc&#x60;, &#x60;msg&#x60; and &#x60;type&#x60;. |  [optional] |



