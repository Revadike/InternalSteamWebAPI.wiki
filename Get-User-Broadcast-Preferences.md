# GET /broadcast/ajaxgetuserbroadcastpreferences

Returns the current user's broadcast preferences, including whether embedded broadcasts on store pages are hidden by default.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: No
> 
> **Method**: `GET`
> 
> **Host**: `store.steampowered.com`
> 
> **Path**: `/broadcast/ajaxgetuserbroadcastpreferences`

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
> | `bHideStoreBroadcast` | number | Whether the user has chosen to hide embedded broadcasts on store pages by default (`1` = hidden). Returned as `false` (boolean) for anonymous requests. |

## Example
```
GET https://store.steampowered.com/broadcast/ajaxgetuserbroadcastpreferences
```
```json
{
    "success": 1,
    "bHideStoreBroadcast": 0
}
```
