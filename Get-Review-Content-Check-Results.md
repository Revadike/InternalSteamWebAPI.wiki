# GET /userreviews/ajaxgetcontentcheckresults/:recommendationid

Returns the automated content check results of a review.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/userreviews/ajaxgetcontentcheckresults/:recommendationid`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:recommendationid` | string | The ID of the review |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful:<br><ul><li>`1` = success</li><li>`24` = the account does not meet the requirements</li></ul> |
> | `error` | string | The error message. Only when the request failed (e.g. `"Account does not have enough privileges for this operation"`) |
> | `results[]` | array | The content check results |
> | `results[].str_provider` | string | The name of the content check provider |
> | `results[].ban_check_result_string` | string | The result of the content check |
> | `results[].score` | `TODO` | The score of the content check |
> | `results[].provider_response` | string | The response of the provider |
> | `results[].review_text` | string | The review text at the time of the check |
> | `results[].timestamp_evaluated_string` | string | The date and time the check was evaluated |

## Example
```
GET https://steamcommunity.com/userreviews/ajaxgetcontentcheckresults/236692607
```
```json
{
    "success": 24,
    "error": "Account does not have enough privileges for this operation"
}
```
