# POST /userreviews/cleardeveloperflag/:recommendationid

Clears the developer flag of a review.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/userreviews/cleardeveloperflag/:recommendationid`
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
> | `success` | number | Whether the request was successful:<br><ul><li>`1` = success</li><li>`15` = the account lacks the required privileges</li><li>`21` = not logged in</li><li>`24` = the account does not meet the requirements</li></ul> |

## Example
```
POST https://steamcommunity.com/userreviews/cleardeveloperflag/236692607 { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
```json
{
    "success": 24
}
```
