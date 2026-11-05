# POST /actions/RemoveFriendAjax

Removes a user from the friends list.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/actions/RemoveFriendAjax`
>
> **Form Data**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionID` | string | Yes | The value of the `sessionid` cookie |
> | `steamid` | string | Yes | The 64-bit SteamID of the user to remove |

## Response
> ### 200 OK
> The response body is `true`.
>
> ### 400 Bad Request
> The response body is `false`.

## Example
```
POST https://steamcommunity.com/actions/RemoveFriendAjax { sessionID: "a0b1c2d3e4f5g6h7i8j9klmn", steamid: "76561197960265729" }
```
```json
true
```
