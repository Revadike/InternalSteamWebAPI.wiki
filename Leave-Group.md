# POST /profiles/:steamid/home_process

Removes the logged-in user from a group.

## Rate limits
> *No known rate limit*

## Request
> **Authenticated**: Yes
>
> **Method**: `POST`
>
> **Host**: `steamcommunity.com`
>
> **Path**: `/profiles/:steamid/home_process`
>
> **Variables**:
> | **Name** | **Type**  | **Description** |
> |:---|:---|:---|
> | `:steamid` | number | The 64-bit SteamID of the logged-in user |
>
> **Headers**:
> | **Name** | **Required** | **Description** |
> |:---|:---|:---|
> | `Origin` | Yes | Use `https://steamcommunity.com` as value (mandatory) |
>
> **Form Data**:
>
> | **Name** | **Type** | **Required** | **Description** |
> |:---|:---|:---|:---|
> | `sessionID` | string | Yes | The value of the `sessionid` cookie |
> | `action` | string | Yes | Always `leaveGroup` |
> | `groupId` | string | Yes | The 64-bit SteamID of the group to leave |

## Response
> ### 302 Found
> Redirects to `https://steamcommunity.com/id/:vanity_url/groups` with an empty body.
>
> ### 200 OK
> Returns an HTML error page stating `Missing or invalid form session key` when `sessionID` is missing.
>
> ### 403 Forbidden
> The response body is empty when the `Origin` header is omitted.

## Example
```
POST https://steamcommunity.com/profiles/76561198786103331/home_process { sessionID: "a0b1c2d3e4f5g6h7i8j9klmn", action: "leaveGroup", groupId: "103582791461301431" }
```
`TODO`
