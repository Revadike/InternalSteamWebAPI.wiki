# POST /userreviews/report/:recommendationid

Reports a review for violating the Steam Terms of Service or Online Conduct Rules.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`, `store.steampowered.com`
>
> **Path**: `/userreviews/report/:recommendationid`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:recommendationid` | string | The ID of the review |
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `reportnote` | string | Yes | The reason the review is reported (maximum 1000 characters) |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful:<br><ul><li>`1` = success</li><li>`21` = not logged in</li><li>`24` = the account does not meet the feature requirements</li></ul> |

## Example
```
POST https://steamcommunity.com/userreviews/report/236692607 { reportnote: "Documentation probe", sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
```json
{
    "success": 24
}
```
