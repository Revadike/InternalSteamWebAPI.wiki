# POST /profiles/:steamid/tradeoffers/newtradeurl

Generates a new trade URL token for the profile.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/profiles/:steamid/tradeoffers/newtradeurl`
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
> The response body is the new 8-character token as a JSON string, which replaces the previous one.
>
> ### 403 Forbidden
> The response body is `null`.

## Example
```
POST https://steamcommunity.com/profiles/76561198786103331/tradeoffers/newtradeurl { sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
```json
"a0b1c2d3e4f5g6h7i8j9klmn"
```
