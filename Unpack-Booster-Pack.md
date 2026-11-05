# POST /profiles/:steamid/ajaxunpackbooster/

Unpacks a booster pack into trading cards.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/profiles/:steamid/ajaxunpackbooster/`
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
> | `appid` | number | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) of the game the booster pack belongs to |
> | `communityitemid` | string | Yes | The asset ID of the booster pack |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `rgItems` | array | The trading cards received from the booster pack |
> | `rgItems[].name` | string | The name of the card |
> | `rgItems[].image` | string | URL of the card image |
> | `rgItems[].series` | number | The booster series of the card |
> | `rgItems[].foil` | boolean | Whether the card is foil |
>
> ### 403 Forbidden
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | The error code |
>
> ### 500 Internal Server Error
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | The error code |

## Example
```
POST https://steamcommunity.com/profiles/76561198786103331/ajaxunpackbooster/ { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", appid: 440, communityitemid: "1234567890" }
```
`TODO`
