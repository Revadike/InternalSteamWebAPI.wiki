# GET /gid/:groupid/ajaxgeteventhistorydetails

Returns one saved version of one of the group's partner events, including the full event data.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/gid/:groupid/ajaxgeteventhistorydetails`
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
> | `event_gid` | string | Yes | The 64-bit ID of the partner event |
> | `versions` | number | Yes | The ID of the event version to return |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `versions[]` | array | Array containing the requested version of the event |
> | `versions[].version_id` | number | The ID of the version |
> | `versions[].jsondata` | string | The event data as a JSON string |

> ### 401 Unauthorized
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `msg` | string | The error message |

## Example
```
GET https://steamcommunity.com/gid/103582791474397691/ajaxgeteventhistorydetails?event_gid=1&versions=1
```
`TODO`
