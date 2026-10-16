# GET /forum/:owner/General/gettopicdestinations

Returns the list of destination forums that a topic can be moved to. Used by the move-topic dialog shown to forum moderators.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/forum/:owner/General/gettopicdestinations`
> 
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:owner` | number | The 32-bit account ID of the group or app that owns the forum. The client always sends `0` for this endpoint. |
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `destination_clanid` | number | No | The 32-bit account ID of the destination group (alternative to `destination_appid`) |
> | `destination_appid` | number | No | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) of the destination app (alternative to `destination_clanid`) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `rgForums` | array | Array of destination forums the topic can be moved to |
> | `rgForums[].gidforum` | number | The 64-bit ID of the forum |
> | `rgForums[].name` | string | The name of the forum |
> | `strName` | string | The name of the destination group or app |

## Example
```
GET https://steamcommunity.com/forum/0/General/gettopicdestinations/?sessionid=a0b1c2d3e4f5g6h7i8j9klmn&destination_appid=440
```
```json
{
    "rgForums": [],
    "strName": "Team Fortress 2"
}
```
