# POST /explore/followgame

Follows or unfollows a game (or DLC) for the current user.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `store.steampowered.com`
>
> **Path**: `/explore/followgame`
>
> **Form Data**:
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `appid` | number | Yes | The Steam [AppID](https://developer.valvesoftware.com/wiki/Steam_Application_IDs) |
> | `sessionid` | string | Yes | The value of the `sessionid` cookie |
> | `unfollow` | number | No | `0` to follow, `1` to unfollow. Omitted when following. |

## Response
> ### 200 OK
> | **Name** | **Type** | **Description** |
> |:---|:---|:---|
> | `success` | boolean | Whether the request was successful |
>
> ### 404 Not Found
> The response body is `null` when required fields are missing or the AppID is invalid.

## Example
```
POST https://store.steampowered.com/explore/followgame { appid: 0, sessionid: "a0b1c2d3e4f5g6h7i8j9klmn" }
```
```json
null
```
