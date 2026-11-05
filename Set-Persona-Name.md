# POST /profiles/:steamid/ajaxsetpersonaname/

Changes the persona name of the logged-in user.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steam-chat.com`, `steamcommunity.com`
>
> **Path**: `/profiles/:steamid/ajaxsetpersonaname/`
>
> **Variables**:
>
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:steamid` | string | The 64-bit SteamID of the logged-in user |
>
> **Form Data**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `persona` | string | Yes | The new persona name |

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | string | The new persona name, or `false` when the request failed |
> | `message` | string | The error message (empty on success) |

## Example
```
POST https://steam-chat.com/profiles/76561198786103331/ajaxsetpersonaname/ { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn", persona: "ՏteamKey.Trade" }
```
```json
{
    "success": "ՏteamKey.Trade",
    "message": ""
}
```
