# GET /gid/:groupid/ajaxgeteventpublishaudit

Returns the publish audit records of the group's partner events.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/gid/:groupid/ajaxgeteventpublishaudit`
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
> | `count` | number | No | The maximum number of records to return |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `data[]` | array | Array of publish audit records |
> | `data[].clan_event_gid` | string | The 64-bit ID of the partner event |
> | `data[].tags[]` | array | Array of the publish audit tags applied to the event |

> ### 401 Unauthorized
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `msg` | string | The error message |

## Example
```
GET https://steamcommunity.com/gid/103582791474397691/ajaxgeteventpublishaudit?count=1000
```
```json
{
    "success": 1,
    "data": []
}
```
