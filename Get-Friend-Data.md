# GET /friends/frienddata

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/friends/frienddata`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `u` | number | No | Steam account ID |


## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:appid[]` | array | `TODO` |
> | `:appid[].steamid` | string | `TODO` |
> | `:appid[].minutes_played` | number | `TODO` |
> | `:appid[].type` | number | `TODO` |

## Example
```
GET https://store.steampowered.com/friends/frienddata
```
```json
{
    "50": [
        {
            "steamid": "76561198151696423",
            "minutes_played": 372,
            "type": 1
        }
    ],
    "130": [
        {
            "steamid": "76561198151696423",
            "minutes_played": 146,
            "type": 1
        }
    ],
}
```