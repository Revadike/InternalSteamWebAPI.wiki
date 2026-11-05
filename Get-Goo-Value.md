# GET /profiles/:steamid/ajaxgetgoovalue/

Returns the number of gems an item can be ground into.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `GET`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/profiles/:steamid/ajaxgetgoovalue/`
>
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:steamid` | number | The 64-bit SteamID of the logged-in user |
>
> **Query Parameters**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `appid` | number | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) of the item (`753` for Steam items) |
> | `contextid` | number | Yes | The inventory context ID of the item (`6` for Steam items) |
> | `assetid` | string | Yes | The asset ID of the item |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `goo_value` | number | The number of gems the item is worth |
> | `strTitle` | string | The title of the confirmation dialog |
> | `strHTML` | string | HTML of the confirmation dialog |
>
> ### 400 Bad Request
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | The error code (`8` when a parameter is missing, `42` when the item cannot be found) |
> | `message` | string | The error message, present when the item cannot be found |
>
> ### 403 Forbidden
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | The error code |

## Example
```
GET https://steamcommunity.com/profiles/76561198786103331/ajaxgetgoovalue/?sessionid=a0b1c2d3e4f5g6h7i8j9klmn&appid=753&contextid=6&assetid=1234567890
```
`TODO`
