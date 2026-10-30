# GET /gid/:gid/ajaxgetpartnereventpermissions/

Returns the authenticated user's permissions for the group's partner events.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
> 
> **Method**: `GET`
> 
> **Host**: `steamcommunity.com`
> 
> **Path**: `/gid/:gid/ajaxgetpartnereventpermissions/`
>
> **Variables**:
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `:gid` | number | The group ID |
>
> **Headers**:
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `X-Requested-With` | Yes | Use `XMLHttpRequest` as value (mandatory) |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `clanid` | number | The 32-bit account ID of the group |
> | `can_edit` | boolean | Whether the user can edit |
> | `appid` | number | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `owns_app` | boolean | Whether the user owns the app |
> | `follows_app` | boolean | Whether the user follows the app |
> | `event_ignored[]` | array | `TODO` |
> | `event_followed[]` | array | `TODO` |
> | `event_followed_flags[]` | array | `TODO` |
> | `support_user` | boolean | Whether the user is a support user |
> | `valve_admin` | boolean | Whether the user is a Valve admin |
> | `limited_user` | boolean | Whether the user is limited |

## Example
```
GET https://steamcommunity.com/gid/103582791434298690/ajaxgetpartnereventpermissions/
```
```json
{
    "success": 1,
    "clanid": 4777282,
    "can_edit": false,
    "appid": 0,
    "owns_app": false,
    "follows_app": false,
    "event_ignored": [],
    "event_followed": [],
    "event_followed_flags": [],
    "support_user": false,
    "valve_admin": false,
    "limited_user": false
}
```