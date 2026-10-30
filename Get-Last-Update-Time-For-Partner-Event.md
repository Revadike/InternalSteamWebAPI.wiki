# GET /gid/:groupid/ajaxgetlastupdatetimeforpartnerevent

Returns when one of the group's partner events was last updated.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/gid/:groupid/ajaxgetlastupdatetimeforpartnerevent`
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
> | `eventgid` | string | Yes | The 64-bit ID of the partner event |
> | `announcementgid` | string | No | The 64-bit ID of the announcement |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `last_update_rtime` | number | Unix timestamp when the event was last updated |
> | `persona_name` | string | The persona name of the user who last updated the event |

> ### 401 Unauthorized
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `msg` | string | The error message |

## Example
```
GET https://steamcommunity.com/gid/103582791474397691/ajaxgetlastupdatetimeforpartnerevent?eventgid=1
```
`TODO`
