# GET /gid/:gid/ajaxgetpartnereventpermissions/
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
> | :gid | `TODO` | `TODO` |
> 
> **Query Parameters**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | `TODO` |
> | `clanid` | number | `TODO` |
> | `can_edit` | boolean | `TODO` |
> | `appid` | number | `TODO` |
> | `owns_app` | boolean | `TODO` |
> | `follows_app` | boolean | `TODO` |
> | `event_ignored[]` | array | `TODO` |
> | `event_followed[]` | array | `TODO` |
> | `event_followed_flags[]` | array | `TODO` |
> | `support_user` | boolean | `TODO` |
> | `valve_admin` | boolean | `TODO` |
> | `limited_user` | boolean | `TODO` |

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