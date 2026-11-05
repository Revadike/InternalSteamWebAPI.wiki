# POST /profiles/:steamid/friends/blocked/

Stops ignoring a user's comments and messages.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/profiles/:steamid/friends/blocked/`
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
> | `action` | string | Yes | Always `unignore` |
> | `friends[:steamid]` | number | Yes | The 64-bit SteamID of the user to stop ignoring, as the key of this field, set to `1` |

## Response
> ### 200 OK
> Returns the blocked friends page as HTML.

## Example
```
POST https://steamcommunity.com/profiles/76561198786103331/friends/blocked/ { action: "unignore", "friends[76561198042965266]": 1 }
```
`TODO`
