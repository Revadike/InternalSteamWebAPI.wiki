# GET /userreviews/ajaxgetvotes

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/userreviews/ajaxgetvotes/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `recommendationids[0]` | string | No | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `votes[]` | array | `TODO` |
> | `votes[].recommendationid` | string | `TODO` |
> | `votes[].voted_up` | number | `TODO` |
> | `votes[].voted_down` | number | `TODO` |
> | `votes[].reported` | number | `TODO` |
> | `votes[].voted_funny` | number | `TODO` |

## Example
```
GET https://steamcommunity.com/userreviews/ajaxgetvotes/?recommendationids[0]=94916226
```
```json
{
    "success": 1,
    "votes": [
        {
            "recommendationid": "94916226",
            "voted_up": 0,
            "voted_down": 0,
            "reported": 0,
            "voted_funny": 0
        }
    ]
}
```