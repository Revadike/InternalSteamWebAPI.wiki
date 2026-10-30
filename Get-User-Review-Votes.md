# GET /userreviews/ajaxgetvotes/

Returns the current user's votes on the given reviews.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`, `store.steampowered.com`
> 
> **Path**: `/userreviews/ajaxgetvotes/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `recommendationids[]` | array | Yes | Array of review IDs |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `votes[]` | array | The votes |
> | `votes[].recommendationid` | string | The ID of the review |
> | `votes[].voted_up` | number | `1` if the user upvoted the review, otherwise `0` |
> | `votes[].voted_down` | number | `1` if the user downvoted the review, otherwise `0` |
> | `votes[].reported` | number | `1` if the user reported the review, otherwise `0` |
> | `votes[].voted_funny` | number | `1` if the user marked the review as funny, otherwise `0` |

## Example
```
GET https://steamcommunity.com/userreviews/ajaxgetvotes/?recommendationids[]=236692607&recommendationids[]=94916226
```
```json
{
    "success": 1,
    "votes": [
        {
            "recommendationid": "236692607",
            "voted_up": 0,
            "voted_down": 0,
            "reported": 0,
            "voted_funny": 0
        },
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