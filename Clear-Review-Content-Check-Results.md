# POST /userreviews/clearcontentcheckresults/:recommendationid

Clears the automated content check results of a review.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/userreviews/clearcontentcheckresults/:recommendationid`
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
> | `success` | number | Whether the request was successful:<br><ul><li>`1` = success</li><li>`15` = the account lacks moderator privileges</li><li>`21` = not logged in</li><li>`24` = the account does not meet the requirements</li></ul> |
> | `msg` | string | The error message. Only when the request failed (e.g. `"Account does not have enough privileges for this operation"`) |

## Example
```
POST https://steamcommunity.com/userreviews/clearcontentcheckresults/236692607 { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
```json
{
    "success": 24,
    "msg": "Account does not have enough privileges for this operation"
}
```
