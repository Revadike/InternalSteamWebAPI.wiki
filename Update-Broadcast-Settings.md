# GET /broadcast/updatebroadcastsettings

Updates the title and match of the current user's broadcast.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/broadcast/updatebroadcastsettings`
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `steamid` | string | Yes | The 64-bit SteamID of the broadcaster |
> | `title` | string | No | The broadcast title |
> | `matchid` | string | No | The match ID of the broadcast |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful (`1` = OK) |
>
> ### 403 Forbidden
> Returned when the `steamid` parameter is missing or the authenticated user is not the broadcaster.
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | `21` = access denied |

## Example
```
GET https://steamcommunity.com/broadcast/updatebroadcastsettings?sessionid=a0b1c2d3e4f5g6h7i8j9klmn
```
```json
{
    "success": 21
}
```
