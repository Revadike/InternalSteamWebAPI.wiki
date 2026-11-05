# GET /invites/ajaxgetall

Returns the invite links of the logged-in user.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/invites/ajaxgetall`
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `tokens[]` | array | The invite links |
> | `tokens[].invite_token` | string | The invite token |
> | `tokens[].invite_limit` | string | The number of times the invite link can be used |
> | `tokens[].invite_duration` | string | The remaining lifetime of the invite link in seconds; `null` when it does not expire |
> | `tokens[].time_created` | number | Unix timestamp when the invite link was created |
> | `tokens[].valid` | number | Whether the invite link is currently valid |

## Example
```
GET https://steamcommunity.com/invites/ajaxgetall?sessionid=a0b1c2d3e4f5g6h7i8j9klmn
```
```json
{
    "success": 1,
    "tokens": [
        {
            "invite_token": "a0b1c2d3e4f5g6h7i8j9klmn",
            "invite_limit": "1",
            "invite_duration": "2591991",
            "time_created": 1793880866,
            "valid": 1
        },
        {
            "invite_token": "a0b1c2d3e4f5g6h7i8j9klmn",
            "invite_limit": "1",
            "invite_duration": null,
            "time_created": 1793880866,
            "valid": 1
        }
    ]
}
```
