# POST /profiles/:steamid/ajaxclearaliashistory/

Clears the profile's history of previous aliases.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/profiles/:steamid/ajaxclearaliashistory/`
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

## Response
> ### 200 OK
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | Whether the request was successful |
>
> ### 401 Unauthorized
>
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | number | The error code |

## Example
```
POST https://steamcommunity.com/profiles/76561198786103331/ajaxclearaliashistory/ { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
```json
{
    "success": 1
}
```
