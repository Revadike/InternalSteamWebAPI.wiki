# POST /profiles/:steamid/followuser/

Follows a user, so their activity appears in your activity feed.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/profiles/:steamid/followuser/`
>
> **Variables**:
>
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:steamid` | string | The 64-bit SteamID |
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

## Example
```
POST https://steamcommunity.com/profiles/76561198042965266/followuser/ { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
```json
{
    "success": 1
}
```
