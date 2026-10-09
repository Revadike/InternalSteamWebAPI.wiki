# GET /broadcast/getbroadcastinfo

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/broadcast/getbroadcastinfo/`
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | string | Yes | The 64-bit SteamID |
> | `broadcastid` | string | No | The broadcast ID |
> | `location` | string | No | `TODO` |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `appid` | string | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `app_title` | string | `TODO` |
> | `title` | string | The title |
> | `viewer_count` | number | The number of viewers |
> | `permission` | number | `TODO` |
> | `is_rtmp` | number | Whether the broadcast is RTMP |
> | `seconds_delay` | number | `TODO` |
> | `is_publisher` | number | `TODO` |
> | `thumbnail_url` | string | `TODO` |
> | `update_interval` | number | `TODO` |
> | `is_online` | boolean | `TODO` |
> | `is_replay` | number | Whether the broadcast is a replay |

## Example
```
GET https://steamcommunity.com/broadcast/getbroadcastinfo/?steamid=76561198822648080&broadcastid=841228275722152766&location=5
```
```json
{
    "success": 1,
    "appid": "427940",
    "app_title": "Industries of Titan",
    "title": "",
    "viewer_count": 137,
    "permission": 3,
    "is_rtmp": 1,
    "seconds_delay": 6,
    "is_publisher": 1,
    "thumbnail_url": "https://steambroadcast.akamaized.net/broadcast/76561198822648080/8033648425771853025/thumbnail/?broadcast_origin=repo-02-lax1.broadcast.steamcontent.com:443",
    "update_interval": 60,
    "is_online": true,
    "is_replay": 0
}
```