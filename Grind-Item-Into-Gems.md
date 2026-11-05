# POST /profiles/:steamid/ajaxgrindintogoo/

Grinds an item into gems.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/profiles/:steamid/ajaxgrindintogoo/`
>
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:steamid` | number | The 64-bit SteamID of the logged-in user |
>
> **Form Data**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `appid` | number | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) of the item (`753` for Steam items) |
> | `contextid` | number | Yes | The inventory context ID of the item (`6` for Steam items) |
> | `assetid` | string | Yes | The asset ID of the item |
> | `goo_value_expected` | number | Yes | The gem value of the item, as returned by `ajaxgetgoovalue` |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `strHTML` | string | HTML of the success dialog |
>
> ### 400 Bad Request
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | The error code |
> | `message` | string | The error message |
>
> ### 403 Forbidden
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | The error code |

## Example
```
POST https://steamcommunity.com/profiles/76561198786103331/ajaxgrindintogoo/ { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", appid: 753, contextid: 6, assetid: "1234567890", goo_value_expected: 10 }
```
`TODO`
