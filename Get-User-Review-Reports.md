# POST /userreviews/ajaxgetreports/:recommendationid

Returns the reports of a review.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/userreviews/ajaxgetreports/:recommendationid`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:recommendationid` | string | The ID of the review |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful:<br><ul><li>`1` = success</li><li>`15` = the account lacks moderator privileges</li><li>`21` = not logged in</li></ul> |
> | `reports[]` | array | The reports |
> | `reports[].reporter` | string | The persona name of the reporter |
> | `reports[].reporter_url` | string | URL of the reporter's profile |
> | `reports[].description` | string | The report description |
> | `reports[].weight` | `TODO` | The weight of the report |
> | `reports[].was_reset` | boolean | Whether the report was cleared |
> | `reports[].time_string` | string | The date and time of the report |
> | `reports[].review_text` | string | The review text at the time of the report |

## Example
```
POST https://steamcommunity.com/userreviews/ajaxgetreports/236692607 { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
```json
{
    "success": 15
}
```
