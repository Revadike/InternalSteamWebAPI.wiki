# GET /gid/:groupid/ajaxlisteventsfordashboard/

Returns the IDs of the group's partner events listed on its event dashboard.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/gid/:groupid/ajaxlisteventsfordashboard/`
>
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:groupid` | number | The 64-bit SteamID of the group |
>
> **Headers**:
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `X-Requested-With` | Yes | Use `XMLHttpRequest` as value (mandatory) |
>
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `start` | number | No | The starting offset |
> | `count` | number | No | The number of events to return |
> | `l` | string | No | Language |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `clan_account_id` | number | The 32-bit account ID of the group |
> | `ogg_appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) of the group's OG game; `0` if the group has no OG game |
> | `announcement_gids[]` | array | Array of the 64-bit IDs of the group's partner events |
> | `hidden_announcement_gids[]` | array | Array of the 64-bit IDs of the group's partner events that are hidden from the dashboard |

> ### 400 Bad Request
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `msg` | string | The error message |

## Example
```
GET https://steamcommunity.com/gid/103582791474397691/ajaxlisteventsfordashboard/?start=0&count=20&l=english
```
```json
{
    "success": 1,
    "clan_account_id": 44876283,
    "ogg_appid": 0,
    "announcement_gids": [],
    "hidden_announcement_gids": []
}
```
