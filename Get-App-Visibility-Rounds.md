# GET /gid/:groupid/ajaxgetappvisibilityrounds

Returns the visibility rounds (launch and update) of an app, used by the community event editor to determine which visibility round an announcement belongs to, and requires Steamworks partner access to the app. Also accepts `/ogg/:appid/ajaxgetappvisibilityrounds` (the AppID form used by the event editor).

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/gid/:groupid/ajaxgetappvisibilityrounds`
> 
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:groupid` | number | The 32-bit account ID of the group |
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `type` | number | Yes | The visibility round type (update or launch; exact numeric values `TODO`) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `data[]` | array | Array of visibility rounds |
> | `data[].appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `data[].feature_type` | number | The visibility round type (matches the `type` query parameter) |
> | `data[].announcementid` | string | The 64-bit ID of the announcement |

> ### 400 Bad Request
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `msg` | string | The error message |

> ### 401 Unauthorized
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `msg` | string | The error message |

## Example
```
GET https://steamcommunity.com/gid/31780023/ajaxgetappvisibilityrounds?type=0
```
`TODO`
